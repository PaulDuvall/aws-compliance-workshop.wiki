# Lesson 6.2

*Objective: Create CloudFormation template that provisions the AWS Config service*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before running the examples in this lesson.

## Cleanup

1. Delete the S3 bucket used by AWS Config

```
aws s3 rb s3://$(aws sts get-caller-identity --output text --query 'Account')-config-recorder-stack-awsconfig --force
```

2. List any AWS Config Recorders


```
aws configservice describe-configuration-recorders
```

3. Run the command below replacing `CONFIG-RECORDER-NAME` with the output from the above command

```
aws configservice delete-configuration-recorder --configuration-recorder-name CONFIG-RECORDER-NAME 
```

4. List any AWS Config Delivery Channels

```
aws configservice describe-delivery-channels
```

5. Run the command below replacing `DELIVERY-CHANNEL-NAME` with the output from the above command (the name is probably `default`):


```
aws configservice delete-delivery-channel --delivery-channel-name DELIVERY-CHANNEL-NAME
```


## Create CloudFormation Template to enable ConfigRecorder

![Compliance CloudFormation](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/compliance/compliance-cfn-pipeline.png)

1. Create `lesson6` directory from your AWS Cloud9 environment: 

```
mkdir ~/environment/lesson6
```

2. Change directory: 

```
cd ~/environment/lesson6
```

3. Create a new file 

```
touch config-recorder.yml
```

4. Paste the contents of the CloudFormation template into `config-recorder.yml` and save the file 

```AWSTemplateFormatVersion: '2010-09-09'
Description: Setup AWS Config Service
Resources:
  ConfigBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain
    Properties:
      AccessControl: BucketOwnerFullControl
      BucketName: !Sub '${AWS::AccountId}-${AWS::StackName}-awsconfig'
  ConfigTopic:
    Type: AWS::SNS::Topic
  DeliveryChannel: 
    Type: AWS::Config::DeliveryChannel
    Properties: 
      ConfigSnapshotDeliveryProperties: 
        DeliveryFrequency: "Six_Hours"
      S3BucketName: 
        Ref: ConfigBucket
      SnsTopicARN: 
        Ref: ConfigTopic
  ConfigBucketPolicy:
    Type: AWS::S3::BucketPolicy
    Properties:
      Bucket: !Ref 'ConfigBucket'
      PolicyDocument:
        Version: '2012-10-17'
        Id: PutObjPolicy
        Statement:
          - Sid: DenyUnEncryptedObjects
            Effect: Deny
            Principal: '*'
            Action: s3:PutObject
            Resource: !Join
              - ''
              - - 'arn:aws:s3:::'
                - !Ref 'ConfigBucket'
                - /*
            Condition:
              StringNotEquals:
                s3:x-amz-server-side-encryption: AES256
  ConfigTopic:
    Type: AWS::SNS::Topic
    Properties:
      DisplayName: config-sns-topic
      TopicName: config-sns-topic
  ConfigRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
          - Action:
              - sts:AssumeRole
            Effect: Allow
            Principal:
              Service:
                - config.amazonaws.com
        Version: '2012-10-17'
      Path: /
      Policies:
        - PolicyDocument:
            Statement:
              - Effect: Allow
                Action: sns:Publish
                Resource: !Ref 'ConfigTopic'
              - Effect: Allow
                Action:
                  - s3:PutObject
                Resource:
                  - !Join
                    - ''
                    - - 'arn:aws:s3:::'
                      - !Ref 'ConfigBucket'
                      - /AWSLogs/
                      - !Ref 'AWS::AccountId'
                      - /*
                Condition:
                  StringLike:
                    s3:x-amz-acl: bucket-owner-full-control
              - Effect: Allow
                Action:
                  - s3:GetBucketAcl
                Resource: !Join
                  - ''
                  - - 'arn:aws:s3:::'
                    - !Ref 'ConfigBucket'
          PolicyName: root
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSConfigRole
  ConfigRecorder:
    Type: AWS::Config::ConfigurationRecorder
    Properties:
      Name: aws-config-recorder
      RecordingGroup:
        AllSupported: true
        IncludeGlobalResourceTypes: true
      RoleARN: !GetAtt 'ConfigRole.Arn'
Outputs:
  StackName:
    Value: !Ref 'AWS::StackName'
```


## Launch the CloudFormation stack to enable the ConfigRecorder

From your AWS Cloud9 environment, run the following command:

```
aws cloudformation create-stack --stack-name config-recorder-stack --template-body file:///home/ec2-user/environment/lesson6/config-recorder.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

### Check CloudFormation stack status

```
aws cloudformation describe-stacks --stack-name config-recorder-stack
```

or, go to [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/)

## View Config Rules Dashboard

[Config Rules Dashboard](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view)

## Cleanup

Go to [Cleanup](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#cleanup)