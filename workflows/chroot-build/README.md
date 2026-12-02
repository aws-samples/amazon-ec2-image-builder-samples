# Build AMIs from attached volumes with Image Builder

Some teams build AMIs without booting them: a running instance attaches a volume made from the base image, changes its files through `chroot`, and registers a snapshot of the volume as the new AMI. Packer's `amazon-chroot` builder and Aminator work this way. Image Builder's default build boots an instance from the parent image and creates an image from it. This sample runs the chroot model as the pipeline's build stage. A custom build workflow runs your components on a target volume attached to a worker instance, so the image never boots during the build and picks up no first-boot state. The rest of the pipeline (testing, distribution, lifecycle) treats the output like any other image. Everything lives in one CloudFormation template ([chroot-build.yml](chroot-build.yml)).

The `chroot-build` workflow and the `run-components-on-volume` component plug into other pipelines with a Linux parent image, within the [limitations](#limitations). This sample takes the worker from a pool of pre-warmed instances in an Auto Scaling group, as in [parent-instance-asg](../../parent-instance-asg/), but the workflow also works without one.

## How the workflow works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chroot-build-workflow-dark.svg">
  <img alt="The chroot build workflow: a worker instance from an Auto Scaling group attaches a target volume made from the parent image, runs your components on it through chroot, snapshots it, and registers the snapshot as the output AMI." src="chroot-build-workflow-light.svg">
</picture>

Image Builder takes the AMI a build workflow produces from the workflow's `ImageId` output. The managed `build-image` workflow fills it from its `CreateImage` step; this workflow fills it from a `RegisterImage` step:

| Step (action) | What it does |
|---|---|
| `LaunchWorker` (`LaunchInstance`) | Takes a running worker instance from the Auto Scaling group. |
| `AttachTargetVolume` (`RunCommand`) | Checks the parent AMI's architecture, boot mode, and root device against the workflow's parameters, then creates a volume from the AMI's root snapshot and attaches it to the worker. |
| `PrepareChroot` (`RunCommand`) | Mounts the target volume and its other partitions, bind-mounts `/dev`, `/proc`, and `/sys` into it, copies in the worker's DNS settings, and downloads AWSTOE into it after checking its signature. |
| `ApplyComponents` (`ExecuteComponents`) | Runs the recipe's `run-components-on-volume` component, which runs your components on the target volume through `chroot`. |
| `SealTarget` (`RunCommand`) | Removes the SSH host keys, restores the parent image's own `machine-id` and DNS settings, then unmounts and detaches the volume. |
| `SnapshotTarget` (`RunCommand`) | Snapshots the volume and prints the snapshot ID. |
| `DeleteTargetVolume` (`RunCommand`) | Deletes the target volume. |
| `BakeImage` (`RegisterImage`) | Registers the AMI from the snapshot, IMDSv2 only and ENA enabled. Its `imageId` is the workflow's `ImageId` output. |
| `TerminateWorker` (`TerminateInstance`) | Terminates the worker, unless the infrastructure configuration keeps it. |

The managed `test-image` workflow then boots the AMI for the first time and runs the recipe's test component. That boot is the first time the image's own kernel and systemd run, so the test checks what a chroot can't: the image boots, nginx starts, and the instance generated its own SSH host keys.

## Roles and permissions

Each build uses two instances: the worker, taken from the pool, and the test instance, launched from the output AMI. Image Builder runs the workflow itself with an execution role.

- The **worker role**, in the pool's launch template, is what the workflow's `RunCommand` steps run under. On top of the two managed instance policies, it can create a target volume from any snapshot the account can read, tagged with the worker's own ARN. It can then attach, snapshot, detach, and delete only the target volumes it created, and only on instances running with the worker's instance profile.
- The **execution role** is what Image Builder uses to run the workflow. On top of `EC2ImageBuilderExecutionPolicy`, it can take instances from the pool, as in [parent-instance-asg](../../parent-instance-asg/). The managed policy also covers the [`RegisterImage` step](https://docs.aws.amazon.com/imagebuilder/latest/userguide/security-iam.html#security-iam-custom-workflows), because the output snapshot carries the `CreatedBy: EC2 Image Builder` tag and the step's `includeSnapshotTags` copies it into the request. Keep `includeSnapshotTags` on, or add the [`RegisterImage` permissions](https://docs.aws.amazon.com/imagebuilder/latest/userguide/security-iam.html#security-iam-custom-workflows) to the role.
- With `KmsKeyArn` set, the worker and execution roles can also use that key, only through EC2: the worker to create the target volume, and the execution role to launch the test instance from the encrypted AMI.
- The **test instance profile**, on the infrastructure configuration, has only the two managed instance policies. The test instance makes no EBS calls.

The output snapshot carries the `CreatedBy: EC2 Image Builder` tag and the AMI inherits it, so distribution and lifecycle policies work on the output.

Because the worker writes the image, the pool is part of your image supply chain. Your components and anything your parent image runs at build time execute as root on the worker, with the worker role's credentials. Use parent images and components you trust, and limit who can run commands on pool instances, edit the launch template, or tag volumes with `chroot-build` to the people who own the pipeline.

## Adding your components

Your components go in the `run-components-on-volume` component's `components` parameter, as a comma-separated list of component ARNs or S3 URIs. They run with their parameters' defaults, and an S3 URI needs `s3:GetObject` on the worker role for that bucket. Don't add them to the recipe directly: a build component in the recipe runs on the worker, not on the target volume. The template passes an Amazon-managed component that installs Amazon Corretto 21, and the demo component that installs nginx:

```text
Components:
  - ComponentArn: !GetAtt RunComponentsOnVolumeComponent.LatestVersion.Arn
    Parameters:
      - Name: components
        Value:
          - !Join
            - ','
            - - !Sub 'arn:${AWS::Partition}:imagebuilder:${AWS::Region}:aws:component/amazon-corretto-21-headless/x.x.x'
              - !Ref SampleAppComponent
  - ComponentArn: !GetAtt VerifyImageComponent.LatestVersion.Arn
```

The `x.x.x` version picks up the latest release of the component. To use another Amazon-managed component, swap in its name; `aws imagebuilder list-components --owner Amazon` lists them. Test components go in the recipe as usual, because the test stage runs them on the booted image. For what can't run on a target volume, see [Limitations](#limitations).

## Cost

- Pool instances run around the clock. Each t3.medium (or t4g.medium) worker and its 30 GiB gp3 volume bill whether or not a build is running, so keep `PoolSize` at the number of builds you run at the same time.
- During a build, the worker and its replacement in the pool both run, and the test instance runs for the test stage. A worker kept with `TerminateInstanceOnCompletion` set to false bills until you terminate it.
- The pipeline has no schedule; builds run only when you start them.
- Each output AMI's EBS snapshot bills monthly until you deregister the AMI and delete the snapshot.

## Prerequisites

- An AWS account and the AWS CLI configured with permissions to create IAM roles, launch templates, Auto Scaling groups, CloudWatch log groups, and Image Builder resources.
- A default VPC in the target Region, with default subnets in its first two Availability Zones. Workers and test instances use the VPC's default security group, which by default allows all outbound traffic; if yours has been changed, set your own security group as described in [parent-instance-asg](../../parent-instance-asg/). Workers and test instances get public IPs to reach Systems Manager, the EC2 API, and the AWSTOE bucket in Amazon S3. In private subnets, they need a route or VPC endpoints for all three: the endpoints in [networking/private-vpc-builds](../../networking/private-vpc-builds/), plus the `ec2` interface endpoint for the worker's EBS calls.
- The commands below run from this directory (`workflows/chroot-build/`). The stack's resource names are fixed, so deploy one stack per Region.

## Deploy

```shell
aws cloudformation deploy \
  --template-file chroot-build.yml \
  --stack-name chroot-build \
  --capabilities CAPABILITY_IAM
```

The stack takes these parameters:

| Parameter | Default | Description |
|---|---|---|
| `Architecture` | `x86_64` | `x86_64` (t3.medium) or `arm64` (t4g.medium). Switches the pool AMI, instance types, parent image, and registered boot mode together. |
| `PoolSize` | `1` | Workers kept ready in the pool, 1 to 4. |
| `CapacityWaitTimeoutSeconds` | `600` | How long a build waits for a ready worker, 0 to 3600. |
| `TargetVolumeSizeGiB` | `0` | Root volume size of the output AMI. `0` keeps the parent snapshot's size; a larger value grows the root partition and filesystem before your components run. |
| `EncryptTargetVolume` | `true` | Encrypts the target volume, and so the output AMI, with the account's default EBS key, or with `KmsKeyArn` if set. With the AWS managed key, other accounts can't launch the AMI. |
| `KmsKeyArn` | empty | ARN of a customer managed KMS key for the target volume and the output AMI. The stack grants the worker and execution roles use of the key through EC2; the key policy must let IAM policies grant access, as the default key policy does. To stop using the key, deploy again with `--parameter-overrides KmsKeyArn=`. To share the AMI with other accounts, see the key setup in [distribution/cross-account-amis](../../distribution/cross-account-amis/). |

### Use the workflow in your own pipeline

Attach the `BuildWorkflowArn` output to your pipeline, followed by the managed `test-image` workflow, and add the `RunComponentsOnVolumeComponentArn` output to your recipe with your components in its `components` parameter. Give the pipeline an execution role like this sample's, and point its infrastructure configuration's `ParentInstance` at a pool whose instances carry the worker role. Without a pool, Image Builder launches the worker itself from the parent image: set the infrastructure configuration's instance profile to the worker role instead. The test instance then runs with the worker role too, and the parent image needs the tools the workflow uses (see [Limitations](#limitations)). The stack sets the workflow's parameters for you; in your own pipeline, set them to match your parent AMI:

| Workflow parameter | Default | Description |
|---|---|---|
| `architecture` | `x86_64` | Architecture to register the AMI with. Must match the parent AMI. |
| `bootMode` | `uefi-preferred` | Boot mode to register the AMI with. Must match the parent AMI; the Amazon Linux 2023 arm64 AMI is `uefi`. |
| `rootDeviceName` | `/dev/xvda` | Root device of the parent AMI and the output AMI. |
| `volumeSizeGiB` | `0` | Target volume size. `0` keeps the parent snapshot's size. |
| `encrypted` | `true` | Encrypt the target volume, with the account's default EBS key unless `kmsKeyId` is set. |
| `kmsKeyId` | empty | KMS key for the target volume when `encrypted` is `true`. The worker and execution roles need permission to use it through EC2. |

## Testing

1. Start a build:

   ```shell
   PIPELINE=$(aws cloudformation describe-stacks --stack-name chroot-build \
     --query "Stacks[0].Outputs[?OutputKey=='ImagePipelineArn'].OutputValue" --output text)
   IMAGE_ARN=$(aws imagebuilder start-image-pipeline-execution --image-pipeline-arn "$PIPELINE" \
     --query imageBuildVersionArn --output text)
   ```

2. After a minute or so, once the build workflow has started, watch its steps. Your components run in the `ApplyComponents` step. The `/aws/imagebuilder/chroot-build` log group gets that step's AWSTOE log, with a summary of your components' run; their per-step output stays on the target volume and is removed with the build tooling in `SealTarget`:

   ```shell
   BUILD_EXECUTION=$(aws imagebuilder list-workflow-executions --image-build-version-arn "$IMAGE_ARN" \
     --query "workflowExecutions[?type=='BUILD'].workflowExecutionId | [0]" --output text)
   aws imagebuilder list-workflow-step-executions --workflow-execution-id "$BUILD_EXECUTION" \
     --query 'steps[].[name,status]' --output table
   ```

3. When the image reaches `AVAILABLE` (about 10 minutes with the defaults), confirm the AMI was registered from the target volume's snapshot:

   ```shell
   aws imagebuilder get-image --image-build-version-arn "$IMAGE_ARN" --query 'image.state.status' --output text
   AMI_ID=$(aws imagebuilder get-image --image-build-version-arn "$IMAGE_ARN" \
     --query 'image.outputResources.amis[0].image' --output text)
   aws ec2 describe-images --image-ids "$AMI_ID" \
     --query 'Images[0].{description:Description,snapshot:BlockDeviceMappings[0].Ebs.SnapshotId,tags:Tags}'
   ```

   The description reads `Built on an attached volume for <image ARN>`, and the AMI carries the snapshot's tags (`CreatedBy`, `chroot-build: output`, and `BuiltWith: chroot`) through the `RegisterImage` step's `includeSnapshotTags`.

4. Check the test stage. `COMPLETED` means a test instance booted the AMI, nginx was active, Java ran, and the instance generated its own SSH host keys on first boot:

   ```shell
   aws imagebuilder list-workflow-executions --image-build-version-arn "$IMAGE_ARN" \
     --query "workflowExecutions[?type=='TEST'].status" --output text
   ```

## Limitations

A chroot runs your components against the image's files, but on the worker's kernel. That rules some things out:

- Nothing in the image is running. `systemctl enable` works because it only creates symlinks; `systemctl start` and anything that talks to a live daemon don't. AWSTOE's `Reboot` action restarts the worker, not the image, and its [`UpdateOS`](https://docs.aws.amazon.com/imagebuilder/latest/userguide/toe-action-modules.html) action doesn't support Amazon Linux 2023, so components built on them, such as `update-linux` and `reboot-linux`, aren't suited to a target volume.
- `uname -r` reports the worker's kernel. Build kernel modules against the image's kernel version explicitly.
- The worker's architecture must match the image's. The `Architecture` parameter switches both together.
- The pool needs Nitro instance types, because the workflow finds the target volume by its NVMe serial number.
- Linux only, and only for distributions whose AMIs carry no billing product codes. The workflow doesn't check the registered AMI's `PlatformDetails`.
- A kernel update installs against the worker's running kernel. The test stage, which boots the image, is where you see whether the new kernel boots.
- The parent image's root snapshot must be one you can create a volume from: public, or shared with your account. Its root filesystem must be XFS or ext4 on a plain partition, so LVM and Btrfs roots aren't supported.
- Only the root volume carries over to the output AMI, and the AMI is registered without the parent's `TpmSupport` and `UefiData` settings.
- Without a pool, the worker is launched from the parent image, which then needs AWS CLI v2, `gpg`, `growpart`, and bash 4.4 or later.
- A chroot isn't a security boundary. Run only components you trust.

## Common errors

| Error | Cause | Fix |
|---|---|---|
| `Parent AMI <ami-id> is <arch>/<boot mode>/<root device>, but the workflow registers <arch>/<boot mode>/<root device>. Fix the workflow parameters.` | The recipe's parent image doesn't match the attributes the workflow would register the AMI with. Registering anyway would produce an AMI that doesn't boot. | Set the workflow's `architecture`, `bootMode`, and `rootDeviceName` parameters to the values `describe-images` reports for the parent AMI. |

## Cleanup

Deleting the stack doesn't remove what builds produced. Wait for running builds to finish, then:

1. Delete each image build version, its AMI, and the AMI's snapshot:

   ```shell
   PIPELINE=$(aws cloudformation describe-stacks --stack-name chroot-build \
     --query "Stacks[0].Outputs[?OutputKey=='ImagePipelineArn'].OutputValue" --output text)
   for IMAGE_ARN in $(aws imagebuilder list-image-pipeline-images --image-pipeline-arn "$PIPELINE" \
     --query 'imageSummaryList[].arn' --output text); do
     AMI_ID=$(aws imagebuilder get-image --image-build-version-arn "$IMAGE_ARN" \
       --query 'image.outputResources.amis[0].image' --output text)
     aws imagebuilder delete-image --image-build-version-arn "$IMAGE_ARN"
     aws ec2 deregister-image --image-id "$AMI_ID" --delete-associated-snapshots
   done
   ```

   `--delete-associated-snapshots` needs a recent AWS CLI v2; with an older one, delete the snapshots separately (`aws ec2 delete-snapshot`). A failed build has no AMI, so its `deregister-image` call fails harmlessly.

2. A build that failed after `SnapshotTarget` can leave a snapshot with no AMI, and one interrupted before `DeleteTargetVolume` can leave a target volume. Delete any leftovers. These commands match every `chroot-build` snapshot and volume in the Region, including those of other pipelines that use this workflow, so run them when no build is running:

   ```shell
   for SNAPSHOT_ID in $(aws ec2 describe-snapshots --owner-ids self \
     --filters "Name=tag:chroot-build,Values=output" --query 'Snapshots[].SnapshotId' --output text); do
     aws ec2 delete-snapshot --snapshot-id "$SNAPSHOT_ID"
   done
   for VOLUME_ID in $(aws ec2 describe-volumes --filters "Name=tag:chroot-build,Values=target" \
     --query 'Volumes[].VolumeId' --output text); do
     aws ec2 delete-volume --volume-id "$VOLUME_ID"
   done
   ```

3. If you set `TerminateInstanceOnCompletion` to false, terminate the kept workers. Image Builder detached them from the group, so deleting the stack doesn't remove them.

4. Delete the stack. The workers still in the pool terminate with the group:

   ```shell
   aws cloudformation delete-stack --stack-name chroot-build
   aws cloudformation wait stack-delete-complete --stack-name chroot-build
   ```

5. If a build ran recently, late log deliveries can recreate the log groups after the stack is deleted. Delete them before you deploy again, or the deploy fails on the name conflict:

   ```shell
   aws logs delete-log-group --log-group-name /aws/imagebuilder/chroot-build
   aws logs delete-log-group --log-group-name /aws/imagebuilder/pipeline/chroot-build
   ```

   A log group that doesn't exist returns `ResourceNotFoundException`, which you can ignore.
