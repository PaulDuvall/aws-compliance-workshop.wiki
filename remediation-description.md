# 5.1 Describe different ways to perform automatic remediations


You can configure AWS to run automatic remediations based on a schedule or based on events. For example, you can run Lambda to make an AWS resource compliant with the organizational or team directive based on the results of Amazon Inspector Security Findings. You can use Amazon CloudWatch Events to look for changes to certain resources (e.g. Amazon S3 permissions) and trigger Lambda to automatically modify the resource to maintain compliance.

The exercises shown here will run auto remediations based on AWS resource changes detected by AWS Config Rules that trigger AWS Systems Manager Automation documents to modify the resource so that it is compliant.

# Remediation Scenarios

There are many ways to detect and then remediate noncompliant resources on AWS but most of the actual detection is performed either in a custom or a managed Lambda function. The difference appears in which combination of services are used to trigger the detection and remediation solutions and this can be a combination of AWS Config Rules, CloudWatch Event Rules, and several other services covered later. 


## Detect with CloudWatch Event Rules that calls a Lambda Remediation

CloudWatch Event Rules detects resource changes and runs a custom Lambda function to remediate the noncompliant resources. 

![CloudWatch Event Remediation](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-cwe-s3-remediation.png)

## Detect with Config Rules and Remediate with CloudWatch Event Rules that calls an SSM Automation Remediation

AWS Config Rules runs a managed Config Rule (written and maintained by AWS in Lambda) to detect and an AWS SSM Automation to remediate the noncompliant resource (generally requires SSM agent)

![Remediation SSM Automation](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-ssm-automation.png)

## Detect with Managed (or Custom) Config Rules and Remediate with CloudWatch Event Rules that calls a Custom Lambda Remediation

AWS Config Rules runs a managed Config Rule (written and maintained by AWS in Lambda) to detect and CloudWatch Event Rules detects AWS Config Compliance changes and runs a custom Lambda function to remediate

![Remediation Lambda](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-lambda.png)


## Other Auto Remediation Scenarios

CloudWatch Event Rules reviews results of a custom Lambda function that detects compliance and runs a custom Lambda function to remediate


# Additional Resources

* [How to Remediate Amazon Inspector Security Findings Automatically](https://aws.amazon.com/blogs/security/how-to-remediate-amazon-inspector-security-findings-automatically/)
* [How to Detect and Automatically Remediate Unintended Permissions in Amazon S3 Object ACLs with CloudWatch Events](https://aws.amazon.com/blogs/security/how-to-detect-and-automatically-remediate-unintended-permissions-in-amazon-s3-object-acls-with-cloudwatch-events/)