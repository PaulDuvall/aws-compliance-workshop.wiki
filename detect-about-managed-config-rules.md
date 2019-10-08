# Lesson 3.2

_Objective: Configure Managed Rules to run on your AWS account._

AWS Config uses Amazon Simple Notification Service (SNS) to stream configuration changes and notifications. Config uses Amazon Simple Storage Service (S3) to store configuration items; they are delivered in a configuration stream. Permissions to the AWS Config service is managed through AWS IAM. All AWS Config API calls are logged via CloudTrail.

When setting up AWS Config, you can configure settings such as turning on/off Config recording, which AWS resources are recorded, data retention, S3 bucket, SNS Topic, and IAM Role. These settings from the AWS console are shown below.

![Config Rules Settings](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect/detect-aws-config-settings.png)