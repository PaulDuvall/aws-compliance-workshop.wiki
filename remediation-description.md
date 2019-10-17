# Lesson 5.1 

*Objective: Describe ways to run automatic remediations on AWS*

You can configure AWS to run automatic remediations based on a schedule or based on events. For example, you can run Lambda to make an AWS resource compliant with the organizational or team directive based on the results of Amazon Inspector Security Findings. You can use Amazon CloudWatch Events to look for changes to certain resources (e.g. Amazon S3 permissions) and trigger Lambda to automatically modify the resource to maintain compliance.

The exercices you'll go through will be to run auto remediations based on AWS resource changes detected by AWS Config Rules which trigger AWS Systems Manager Automation documents to modify the resource so that it's compliant. 

## CloudWatch Event Rules Lambda Remediation Scenario

AWS Config Rules runs a custom Config Rule (written and maintained by customers) to detect and CloudWatch Event Rules detects AWS Config Compliance changes and runs a custom Lambda function to remediate

![CloudWatch Event Remediation](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-cwe-s3-remediation.png)

## CloudWatch Event Rules SSM Automation Remediation Scenario

AWS Config Rules runs a managed Config Rule (written and maintained by AWS in Lambda) to detect and an AWS SSM Automation to remediate the noncompliant resource (generally requires SSM agent)

![Remediation SSM Automation](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-ssm-automation.png)

## CloudWatch Event Rules Lambda Remediation Scenario

AWS Config Rules runs a managed Config Rule (written and maintained by AWS in Lambda) to detect and CloudWatch Event Rules detects AWS Config Compliance changes and runs a custom Lambda function to remediate

![Remediation Lambda](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-lambda.png)


## Other Auto Remediation Scenarios

CloudWatch Event Rules reviews results of a custom Lambda function that detects compliance and runs a custom Lambda function to remediate


# More Information

* [How to Remediate Amazon Inspector Security Findings Automatically](https://aws.amazon.com/blogs/security/how-to-remediate-amazon-inspector-security-findings-automatically/)
* [How to Detect and Automatically Remediate Unintended Permissions in Amazon S3 Object ACLs with CloudWatch Events](https://aws.amazon.com/blogs/security/how-to-detect-and-automatically-remediate-unintended-permissions-in-amazon-s3-object-acls-with-cloudwatch-events/)