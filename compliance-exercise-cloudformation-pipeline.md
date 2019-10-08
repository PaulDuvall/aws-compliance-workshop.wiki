# Lesson 6.3

*Objective: Create a deployment pipeline for encryption detection and remediation workflow*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

## Create CloudFormation stack for RDS Config Rule

1. Change directory: 

```
cd ~/environment/lesson6
```

2. Create a new file 

```
touch config-rules-rds.yml
```

3. Paste the contents of the CloudFormation template into `config-rules-rds.yml` and save the file 

```
AWSTemplateFormatVersion: '2010-09-09'
Description: Deploy AWS Config Rules
Resources:
  AWSConfigRuleForDDB:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: rds-storage-encrypted
      Description: Checks whether storage encryption is enabled for your RDS DB instances.
      Scope:
        ComplianceResourceTypes:
          - AWS::RDS::DBInstance
      Source:
        Owner: AWS
        SourceIdentifier: RDS_STORAGE_ENCRYPTED
```

## Launch the CloudFormation stack to enable the Config Rules

From your AWS Cloud9 environment, run the following command:

```
aws cloudformation create-stack --stack-name config-rules-rds-stack --template-body file:///home/ec2-user/environment/lesson6/config-rules-rds.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```


```
aws cloudformation describe-stacks --stack-name config-rules-rds-stack
```

## Create an RDS Database Instance

1. Change directory: 

```
cd ~/environment/lesson6
```

2. Create a new file 

```
touch rds.yml
```

3. Paste the contents of the CloudFormation template into `rds.yml` and save the file 


```
AWSTemplateFormatVersion: '2010-09-09'
Description: Provision RDS Database Instance
Resources: 
  MyDB: 
    Type: "AWS::RDS::DBInstance"
    Properties: 
      AllocatedStorage: "100"
      DBInstanceClass: db.t3.small
      Engine: MySQL
      EngineVersion: "5.7.22"
      Iops: "1000"
      MasterUserPassword: "JYXeXt*I&r#K"
      MasterUsername: "patrickhenry"
```

```
aws cloudformation create-stack --stack-name rds-stack --template-body file:///home/ec2-user/environment/lesson6/rds.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

### Check CloudFormation stack status

```
aws cloudformation describe-stacks --stack-name rds-stack
```

or, go to [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/)



## Create CloudFormation stack for CloudTrail Log File Validation Config Rule

1. Change directory: 

```
cd ~/environment/lesson6
```

2. Create a new file 

```
touch config-rules-cloudtrail.yml
```

3. Paste the contents of the CloudFormation template into `config-rules-cloudtrail.yml` and save the file 

```
---
Resources:
  AWSConfigRule:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName:
        Ref: ConfigRuleName
      Description: Checks whether AWS CloudTrail creates a signed digest file with
        logs. AWS recommends that the file validation must be enabled on all trails.
        The rule is noncompliant if the validation is not enabled.
      InputParameters: {}
      Scope: {}
      Source:
        Owner: AWS
        SourceIdentifier: CLOUD_TRAIL_LOG_FILE_VALIDATION_ENABLED
      MaximumExecutionFrequency:
        Ref: MaximumExecutionFrequency
Parameters:
  ConfigRuleName:
    Type: String
    Default: cloud-trail-log-file-validation-enabled
    Description: The name that you assign to the AWS Config rule.
    MinLength: '1'
    ConstraintDescription: This parameter is required.
  MaximumExecutionFrequency:
    Type: String
    Default: TwentyFour_Hours
    Description: The frequency that you want AWS Config to run evaluations for the
      rule.
    MinLength: '1'
    ConstraintDescription: This parameter is required.
    AllowedValues:
    - One_Hour
    - Three_Hours
    - Six_Hours
    - Twelve_Hours
    - TwentyFour_Hours
Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
    - Label:
        default: Required
      Parameters: []
    - Label:
        default: Optional
      Parameters: []
Conditions: {}

```

## Launch the CloudFormation stack to enable the Config Rules

From your AWS Cloud9 environment, run the following command:

```
aws cloudformation create-stack --stack-name config-rules-cloudtrail-stack --template-body file:///home/ec2-user/environment/lesson6/config-rules-cloudtrail.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

### Check CloudFormation stack status

```
aws cloudformation describe-stacks --stack-name config-rules-cloudtrail-stack
```

or, go to [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/)


## View AWS Config Rules

1. Launch [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view)

![Config Rules Dashboard](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/compliance/compliance-config-rds-results.png)

## Update CloudTrail Settings for a Trail

1. Go to [CloudTrail Settings](https://console.aws.amazon.com/cloudtrail/home?region=us-east-1#/configuration)
2. Select one of the *trails*
3. Scroll down to *Storage location* and click on the *Edit Pencil* icon
4. Select the **Yes** radio button for **Enable log file validation**
5. Click **Save**
6. Go back to the [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and refersh the rule


## Resources

* [config-rules-rds.yml](https://github.com/PaulDuvall/aws-compliance-workshop/blob/master/lesson6-continuous/config-rules-rds.yml)
* [rds.yml](https://github.com/PaulDuvall/aws-compliance-workshop/blob/master/lesson6-continuous/rds.yml)


# @TODO: Add pipeline and auto remediation of encryption

## Cleanup

Follow these instructions: [Cleanup](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#cleanup)

