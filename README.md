# Amazon EC2 Image Builder Samples

Working samples for [Amazon EC2 Image Builder](https://aws.amazon.com/image-builder/): CloudFormation templates, CDK applications, Terraform modules, and AWSTOE components. Each sample is self-contained with its own README.

This repository is maintained by the EC2 Image Builder service team. Samples are provided as-is - we review issues and pull requests on a best-effort basis.

## Start here

New to Image Builder? Build your first image from the console using the [pipeline wizard tutorial](https://docs.aws.amazon.com/imagebuilder/latest/userguide/start-build-image-pipeline.html) - it's the fastest way to understand the pipeline / recipe / component model before picking up infrastructure-as-code.

From there:

1. [quick-start](quick-start/) - the smallest complete image pipeline, as one CloudFormation template and as a CDK app on the L2 constructs. Start with this one.
2. [CloudFormation/install-latest-ssm-agent](CloudFormation/install-latest-ssm-agent/) - a minimal one-shot AMI build (no pipeline), in Amazon Linux 2023, Ubuntu, and Windows Server flavors.
3. [CloudFormation/Windows/cascading-images-with-dotnet-web-application](CloudFormation/Windows/cascading-images-with-dotnet-web-application/) - the "golden image hierarchy" pattern: a baseline image pipeline feeding an application image pipeline.
4. [distribution/cross-account-amis](distribution/cross-account-amis/) - encrypted AMI copies delivered to other accounts, with the KMS key policy and target-account role done right.

## Sample index

### Use-case kits

| Sample | What it shows |
|---|---|
| [quick-start](quick-start/) | The smallest complete pipeline - CloudFormation and CDK (`@aws-cdk/aws-imagebuilder-alpha` L2) variants side by side, x-wildcard auto-versioning throughout, and an arm64 toggle |
| [distribution/cross-account-amis](distribution/cross-account-amis/) | Cross-account AMI distribution: a CMK with a least-privilege key policy, the target-account role, and per-account SSM parameters holding each account's AMI ID |
| [golden-ami-pipeline](golden-ami-pipeline/) | The golden-AMI loop end to end: monthly patching from an SSM-parameter base, launch template promotion, an instance refresh that automatically moves the running Auto Scaling group onto each new AMI, and build events turned into readable pass/fail notifications |
| [networking/private-vpc-builds](networking/private-vpc-builds/) | Builds in an isolated VPC with no internet - the endpoints a build needs, the S3 bucket allowlist, and a common-errors table mapping each failure to its missing endpoint (CloudFormation and CDK) |
| [lifecycle](lifecycle/) | Automatic cleanup of old images, AMIs, and snapshots: the retention model explained, a working count-based policy, and ready-to-use policy documents for progressive age-based and guarded deletion |
| [Terraform/cross-account-amis](Terraform/cross-account-amis/) | The cross-account distribution sample in Terraform - component documents via file(), content-hash versioning, and the two-account apply flow |
| [workflows/approval-gate](workflows/approval-gate/) | A build workflow that pauses for human approval before the image is created - WaitForAction, an SNS approval request, and the RESUME/STOP response flow |
| [workflows/step-functions-integration](workflows/step-functions-integration/) | A Step Functions state machine validates the output AMI from outside - no test instance - alongside an on-instance test workflow in the same parallel group |
| [workflows/gated-distribution](workflows/gated-distribution/) | A distribution workflow that holds the tested AMI for release approval - WaitForAction in the distribution stage, then a region copy, an optional launch-permission grant, and SSM parameters, chained through per-region step outputs |
| [workflows/packer-build](workflows/packer-build/) | An unchanged HashiCorp Packer template as the pipeline's build stage - a custom build workflow runs Packer on the build instance, hands the AMI back through the workflow's ImageId output, and the managed test stage, distribution, and lifecycle operate on the Packer-built AMI |
| [workflows/bottlerocket-build](workflows/bottlerocket-build/) | Bottlerocket AMIs built from source - a custom build workflow runs the Bottlerocket build on an Amazon Linux 2023 build instance, with an optional overlay for custom variants, hands the registered AMI back through the workflow's ImageId output, and a custom test workflow boots it with TOML user data and checks it through the Bottlerocket API |
| [workflows/chroot-build](workflows/chroot-build/) | AMIs built on a volume attached to a worker instance from an Auto Scaling group - a custom build workflow runs your components on the volume through chroot, registers the AMI from its snapshot, and the managed test stage boots it for the first time |
| [awstoe](awstoe/) | Component patterns that are hard to get right the first time - reboot-and-resume, build-time secrets, cleanup overrides - plus a script that validates and runs component documents locally in seconds |
| [debugging](debugging/) | A build that fails on purpose, and the walkthrough that diagnoses it - where each failure class leaves evidence, the workflow execution APIs, and a Session Manager shell on the kept build instance |
| [containers](containers/) | Container base images on a weekly pipeline - the build-host-vs-base-image distinction, Dockerfile template variables, ECR tagging strategy, multi-region replication, and a Windows Server 2025 Core variant (CloudFormation, plus a CDK app for the Linux pipeline) |
| [windows-golden-image](windows-golden-image/) | A monthly Windows Server 2025 golden image - reboot-safe patching through UpdateOS, what the service's sysprep already handles, which customization scopes survive into the AMI, verification on a fresh instance, and optional EC2 Fast Launch |
| [macos-golden-image](macos-golden-image/) | A customized macOS AMI built on an EC2 Mac Dedicated Host - the placement wiring, optional in-stack host allocation, the 24-hour-minimum cost model, and how one pinned host serves both the build and test phases |
| [parent-instance-asg](parent-instance-asg/) | Builds that skip the instance launch: a pool of ready instances in an Auto Scaling group, the infrastructure configuration's `ParentInstance` setting, the execution role scoped to the group, and how to size the pool and its capacity wait (CloudFormation and CDK) |

### CloudFormation - Linux AMIs

| Sample | What it shows |
|---|---|
| [amazon-linux-2023-attestable-image](CloudFormation/Linux/amazon-linux-2023-attestable-image/) | Attestable AL2023 AMIs with dm-verity and NitroTPM PCR measurements, built with custom image workflows |
| [install-latest-ssm-agent](CloudFormation/install-latest-ssm-agent/) | Updating the SSM Agent to the latest release during the build, using the Amazon-managed agent-update workflow - Amazon Linux 2023, Ubuntu 24.04, and Windows Server 2025 variants |

### CloudFormation - Windows AMIs

| Sample | What it shows |
|---|---|
| [cascading-images-with-dotnet-web-application](CloudFormation/Windows/cascading-images-with-dotnet-web-application/) | Golden image hierarchy - a baseline Windows image stack whose exported Image ARN feeds an application image stack; NSSM-managed Windows service |
| [install-latest-ssm-agent](CloudFormation/install-latest-ssm-agent/) | Updating the SSM Agent to the latest release during the build - the Windows Server 2025 variant of the multi-OS sample listed under Linux AMIs |
| [windows-server-with-vscode](CloudFormation/Windows/windows-server-with-vscode/) | A custom component with build, validate, and test phases that installs an application (VS Code) on Windows Server 2025 |

### CDK

| Sample | What it shows |
|---|---|
| [accelerated-build-asg](CDK/Linux/accelerated-build-asg/) | Pre-warmed instances in an Auto Scaling group with custom image workflows and `WaitForAction` steps - superseded by [parent-instance-asg](parent-instance-asg/), which uses Image Builder's built-in support |
| [hello-world](CDK/Linux/hello-world/) | Configuration-driven pipelines in CDK TypeScript: components loaded from local files or managed component ARNs, SNS build notifications, and the output AMI ID recorded in an SSM parameter |

### Components (AWSTOE)

For a local component test loop and more component patterns, see [awstoe](awstoe/).

| Sample | Platform | What it shows |
|---|---|---|
| [ansible-playbook-execution-linux](Components/Linux/ansible-playbook-execution-linux/) | Linux | Running an Ansible playbook from S3 inside a build component (Amazon Linux 2023) |
| [chef-recipe-execution-linux](Components/Linux/chef-recipe-execution-linux/) | Linux | Running Chef recipes in local mode, with install handled by the omnitruck script |
| [ram-share-image-component-linux](Components/Linux/ram-share-image-component-linux/) | Linux | Multi-account golden image distribution using AWS RAM and a versionless cross-account image ARN as the parent image |
| [configure-wsus-server](Components/Windows/configure-wsus-server/) | Windows | Pointing Windows Update at a WSUS server via the registry - useful for isolated-subnet builds |
| [create-local-user](Components/Windows/create-local-user/) | Windows | Creating a local Windows user with the password pulled from Secrets Manager at build time - no secrets in the component document |

### Moved samples

Renamed or consolidated - update your links:

- **amazon-linux-2-with-latest-ssm-agent**, **ubuntu-2004-with-latest-ssm-agent**, and **windows-server-with-latest-ssm-agent** are now one sample: [install-latest-ssm-agent](CloudFormation/install-latest-ssm-agent/).
- **ansible-playbook-execution-amazon-linux-2** is now [ansible-playbook-execution-linux](Components/Linux/ansible-playbook-execution-linux/), updated for Amazon Linux 2023.
- **windows-server-2016-with-vscode** is now [windows-server-with-vscode](CloudFormation/Windows/windows-server-with-vscode/), updated for Windows Server 2025.
- **amazon-linux-2-with-helloworld**, **ubuntu-dotnet-web-application**, and **windows-dotnet-web-application** (the container samples) are replaced by the [containers](containers/) kit, rebuilt on current base images.

## Which IAM role does what

IAM setup is the most common source of first-build failures. Image Builder uses several distinct roles - this table names each one and the AWS managed policy that belongs on it.

| Role | Attached policies | Used for |
|---|---|---|
| Build instance profile | `EC2InstanceProfileForImageBuilder` + `AmazonSSMManagedInstanceCore` (add `EC2InstanceProfileForImageBuilderECRContainerBuilds` for container builds - see [containers](containers/)) | The EC2 instance that builds and tests your image. Components run with these permissions - S3 downloads, SSM parameter reads, etc. all come from here |
| Service-linked role (`AWSServiceRoleForImageBuilder`) | Managed by the service | Created automatically the first time you use Image Builder. Don't pass it as an execution role |
| Execution role | `EC2ImageBuilderExecutionPolicy` | Custom workflows, SSM parameter output, and ISO imports. Create your own role with this policy rather than passing the service-linked role. Note that both this policy and the service-linked role scope `ssm:PutParameter` to the `/imagebuilder/*` parameter path - writing output parameters outside that path requires a custom execution role with an added inline statement, since the service-linked role can't be modified |
| Lifecycle execution role | `EC2ImageBuilderLifecycleExecutionPolicy` | Lifecycle policies that deprecate, disable, and delete old images |
| Cross-account distribution role (`EC2ImageBuilderDistributionCrossAccountRole`) | `Ec2ImageBuilderCrossAccountDistributionAccess` + documented inline policies | Created in *target* accounts so distribution can copy images, update launch templates, and write SSM parameters there |

## Additional learning resources

* [EC2 Image Builder User Guide](https://docs.aws.amazon.com/imagebuilder/latest/userguide/index.html)
* [EC2 Image Builder API Reference](https://docs.aws.amazon.com/imagebuilder/latest/APIReference/index.html)
* [EC2 Image Builder CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/imagebuilder/index.html)
* [EC2 Image Builder CloudFormation Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_ImageBuilder.html)
* [AWSTOE component manager](https://docs.aws.amazon.com/imagebuilder/latest/userguide/toe-component-manager.html) - develop and test components locally before using them in a pipeline
* [EC2 Image Builder document history](https://docs.aws.amazon.com/imagebuilder/latest/userguide/doc-history.html) - a dated list of feature launches, useful for catching capabilities added since you last looked

## Contributing

See [CONTRIBUTING](CONTRIBUTING.md) for how to report issues and submit pull requests.

## License

This library is licensed under the MIT-0 License. See the LICENSE file.
