# Lesson 6.1 

*Objective: Describe detection and remediation workflow*

Figure 1 illustrates a workflow for detecting when Elastic IP Addresses are not allocated which adds extra cost for unused resources.

![Continuous Compliance Workflow](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/compliance/compliance-workflow-2.png)

Here are the high-level steps in the workflow:

1. Step 1 – An engineer creates AWS resources within an automated provisioning tool like AWS CloudFormation. They commit their changes to a Git source code repository.
1. Step 2 – An AWS CodePipeline pipeline (which is automated through a bootstrapping process in CloudFormation as well) starts and runs preventive checks against all CloudFormation templates in the Git repository using the open source cfn_nag framework which notifies engineers on security vulnerabilities. Most notably, cfn_nag provides rules for detecting whether encryption has been defined as part of provisioning certain AWS resources
1. Step 3 – CodePipeline calls CloudFormation to configure the AWS resources within the AWS account
1. Step 4 – AWS Config Rules monitor changes to AWS services. Running one of the AWS Managed Config Rules, it detects changes and flags a resource as non-compliant because the EIPs are not allocated to EC2 instances.
1. Step 5 – CloudWatch Events gets triggered once the Config Rule is run and runs an SSM Automation.
1. Step 6 – The SSM Automation automatically removes EIPs that are not allocated to IP Addresses.

This scenario provides an automated incident response workflow for data protection across an AWS account. Similar solutions can be deployed across multiple AWS accounts using a combination of services such as Amazon CloudWatch Events, Amazon GuardDuty, Amazon Macie, Amazon Inspector, AWS CloudFormation StackSets, AWS Organizations, and so on.

