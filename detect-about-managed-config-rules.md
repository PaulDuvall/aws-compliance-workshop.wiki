# 3.2 Setup AWS Config Rules via console

AWS Config uses Amazon Simple Notification Service (SNS) to stream configuration changes and notifications. Config uses Amazon Simple Storage Service (S3) to store configuration items; they are delivered in a configuration stream. Permissions to the AWS Config service is managed through AWS IAM. All AWS Config API calls are logged via CloudTrail.

When setting up AWS Config, you can configure settings such as turning on/off Config recording, which AWS resources are recorded, data retention, S3 bucket, SNS Topic, and IAM Role. These settings from the AWS console are shown below.

# Enable AWS Config Recording

1. Go to the [Config](https://console.aws.amazon.com/config) console.
2. Click on **Settings**

![Config Rules Settings](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect/detect-aws-config-settings.png)