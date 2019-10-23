# Lesson 3.4

Exercise: Automate Managed Config Rules execution using AWS CloudFormation

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

# Create a new template

1. From AWS Cloud9, create a new file: `
```
sudo rm -rf ~/environment/ccoa
mkdir ~/environment/ccoa
cd ~/environment/ccoa
touch config-rules-s3.yml
```
1. Open the file and paste the template configuration below and save.

```
AWSTemplateFormatVersion: '2010-09-09'
Description: Deploy AWS Config Rules for S3
Resources:
  AWSConfigRuleForS3PublicRead:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: s3-bucket-public-read-prohibited
      Description: Checks that your S3 buckets do not allow public read access. If an S3 bucket policy or bucket ACL allows public read access, the bucket is noncompliant.
      Scope:
        ComplianceResourceTypes:
          - AWS::S3::Bucket
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_PUBLIC_READ_PROHIBITED
```
# Launch the CloudFormation stack from the CLI

```
aws cloudformation create-stack --stack-name config-rules-s3 --capabilities CAPABILITY_NAMED_IAM --disable-rollback --template-body file:///home/ec2-user/environment/ccoa/config-rules-s3.yml
```

**Check the status**

```aws cloudformation describe-stacks --stack-name config-rules-s3```

# View AWS Config Rules Dashboard

1. Go to [AWS Config Rules](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) Dashboard

![AWS Config Rules Dashboard](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect/detect-aws-config-rules-dashboard-2.png)
