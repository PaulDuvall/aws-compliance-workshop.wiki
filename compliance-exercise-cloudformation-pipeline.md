# Lesson 6.3

*Objective: Create a deployment pipeline for encryption detection and remediation workflow*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

# Elastic IP Auto Remediation Pipeline

1. Change directory: 

```
cd ~/environment/lesson6
```

2. Create a new file 

```
touch lesson6-eip-remediation.yml
```

3. Paste the contents of the CloudFormation template into `lesson6-eip-remediation.yml` and save the file 

```
AWSTemplateFormatVersion: '2010-09-09'
Description: ''
Resources:
  ConfigRule:
    Type: 'AWS::Config::ConfigRule'
    Properties:
      ConfigRuleName: eip-attached
      Description: >-
        Auto remediation configuration to release unattached Elastic IPs.
        Detection uses a managed AWS Config Rule and remediation is with SSM
        Automation.
      Scope:
        ComplianceResourceTypes:
          - 'AWS::EC2::EIP'
      Source:
        Owner: AWS
        SourceIdentifier: EIP_ATTACHED
  AuoRemediationEventRule:
    Type: 'AWS::Events::Rule'
    Properties:
      Name: auto-remediate-eip-attached
      Description: 'auto remediation rule for config rule: eip-attached'
      State: ENABLED
      EventPattern:
        detail-type:
          - Config Rules Compliance Change
        source:
          - aws.config
        detail:
          newEvaluationResult:
            complianceType:
              - NON_COMPLIANT
          configRuleARN:
            - 'Fn::GetAtt':
                - ConfigRule
                - Arn
      Targets:
        - Id: RemediationAction
          RoleArn:
            'Fn::GetAtt':
              - AutoRemediationIamRole
              - Arn
          Arn:
            'Fn::Sub': >-
              arn:aws:ssm:${AWS::Region}:${AWS::AccountId}:automation-definition/AWS-ReleaseElasticIP
          InputTransformer:
            InputPathsMap:
              eip_allocid: $.detail.resourceId
            InputTemplate:
              'Fn::Sub': >-
                {"AllocationId":[<eip_allocid>],"AutomationAssumeRole":["${AutoRemediationIamRole.Arn}"]}
  AutoRemediationIamRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - ec2.amazonaws.com
                - events.amazonaws.com
                - ssm.amazonaws.com
            Action:
              - 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/service-role/AmazonSSMAutomationRole'
      Policies:
        - PolicyName: ReleaseElasticIPPermissions
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Sid: ReleaseElasticIPPermissions
                Effect: Allow
                Action: 'ec2:ReleaseAddress'
                Resource: '*'
  AutomationPassRolePolicy:
    Type: 'AWS::IAM::Policy'
    Properties:
      PolicyName: passAutomationRole
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Action:
              - 'iam:PassRole'
            Resource:
              'Fn::GetAtt':
                - AutoRemediationIamRole
                - Arn
      Roles:
        - Ref: AutoRemediationIamRole
Parameters: {}
Metadata: {}
Conditions: {}
```

4. Create another file 

```
touch lesson6-eip-cfn-nag-pipeline.yml
```

5. Paste the contents of the CloudFormation template into `lesson6-eip-cfn-nag-pipeline.yml` and save the file 

```
---
AWSTemplateFormatVersion: '2010-09-09'
Description: CodePipeline with cfn_nag and EIP
Parameters:
  EmailAddress:
    Description: Email Address for sending SNS notifications for CodeCommit
    Type: String
  RepositoryBranch:
    Description: The name of the branch for the CodeCommit repo
    Type: String
    Default: master
    AllowedPattern: "[\\x20-\\x7E]*"
    ConstraintDescription: Can contain only ASCII characters.
  CodeCommitS3Bucket:
    Description: S3 bucket that holds zip of source code for CodeCommit Repo
    Type: String
    Default: paulduvall.io
  CodeCommitS3Key:
    Description: zipfile key located in CodeCommitS3Bucket 
    Type: String
    Default: ccoa-workshop/ccoa-lesson2-examples.zip
Resources:
  MyEIP:
    Type: AWS::EC2::EIP
  MySNSTopic:
    Type: AWS::SNS::Topic
    Properties:
      Subscription:
      - Endpoint:
          Ref: EmailAddress
        Protocol: email
  CodeCommitRepo:
    Type: AWS::CodeCommit::Repository
    Properties:
      RepositoryName:
        Ref: AWS::StackName
      RepositoryDescription: CodeCommit Repository for cfn_nag solution
      Code:
        S3:
          Bucket: !Ref CodeCommitS3Bucket
          Key: !Ref CodeCommitS3Key
      Triggers:
      - Name: MasterTrigger
        CustomData:
          Ref: AWS::StackName
        DestinationArn:
          Ref: MySNSTopic
        Events:
        - all
  CodeBuildRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Effect: Allow
          Principal:
            Service:
            - codebuild.amazonaws.com
          Action:
          - sts:AssumeRole
      Path: "/"
      Policies:
      - PolicyName: codebuild-service
        PolicyDocument:
          Statement:
          - Effect: Allow
            Action: "*"
            Resource: "*"
          Version: '2012-10-17'
  CodePipelineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Effect: Allow
          Principal:
            Service:
            - codepipeline.amazonaws.com
          Action:
          - sts:AssumeRole
      Path: "/"
      Policies:
      - PolicyName: codepipeline-service
        PolicyDocument:
          Statement:
          - Action:
            - s3:GetObject
            - s3:GetObjectVersion
            - s3:GetBucketVersioning
            Resource: "*"
            Effect: Allow
          - Action:
            - s3:PutObject
            Resource:
            - arn:aws:s3:::codepipeline*
            Effect: Allow
          - Action:
            - s3:GetObject
            - s3:GetObjectVersion
            - s3:GetBucketVersioning
            - s3:PutObject
            - iam:PassRole
            Resource: "*"
            Effect: Allow
          - Action:
            - codecommit:*
            - codebuild:*
            Resource: "*"
            Effect: Allow
          Version: '2012-10-17'
  CodeBuildWebsite:
    Type: AWS::CodeBuild::Project
    DependsOn: CodeBuildRole
    Properties:
      Name:
        Ref: AWS::StackName
      Description: Build application
      ServiceRole:
        Fn::GetAtt:
        - CodeBuildRole
        - Arn
      Artifacts:
        Type: no_artifacts
      Environment:
        Type: LINUX_CONTAINER
        ComputeType: BUILD_GENERAL1_SMALL
        Image: aws/codebuild/eb-ruby-2.3-amazonlinux-64:2.1.6
      Source:
        Location:
          Fn::Join:
          - ''
          - - https://git-codecommit.
            - Ref: AWS::Region
            - ".amazonaws.com/v1/repos/"
            - Ref: AWS::StackName
        Type: CODECOMMIT
      TimeoutInMinutes: 10
      Tags:
      - Key: Owner
        Value: MyCodeBuildProject  
  PipelineBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Delete
  Pipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      RoleArn: !GetAtt CodePipelineRole.Arn
    DependsOn: CodeBuildWebsite
    Properties:
      RoleArn:
        Fn::Join:
        - ''
        - - 'arn:aws:iam::'
          - Ref: AWS::AccountId
          - ":role/"
          - Ref: CodePipelineRole
      Stages:
      - Name: Source
        Actions:
        - InputArtifacts: []
          Name: Source
          ActionTypeId:
            Category: Source
            Owner: AWS
            Version: '1'
            Provider: CodeCommit
          OutputArtifacts:
          - Name: MyApp
          Configuration:
            BranchName:
              Ref: RepositoryBranch
            RepositoryName:
              Ref: AWS::StackName
          RunOrder: 1
      - Name: Build
        Actions:
        - InputArtifacts:
          - Name: MyApp
          Name: cfn_nag
          ActionTypeId:
            Category: Test
            Owner: AWS
            Version: '1'
            Provider: CodeBuild
          OutputArtifacts: []
          Configuration:
            ProjectName:
              Ref: CodeBuildWebsite
          RunOrder: 1
        - InputArtifacts:
          - Name: MyApp
          Name: Build
          ActionTypeId:
            Category: Build
            Owner: AWS
            Version: '1'
            Provider: CodeBuild
          OutputArtifacts:
          - Name: MyAppBuild
          Configuration:
            ProjectName:
              Ref: CodeBuildWebsite
          RunOrder: 1
      - Name: Deploy
        Actions:
        - Name: Deploy
          ActionTypeId:
            Category: Approval
            Owner: AWS
            Version: '1'
            Provider: Manual
          RunOrder: 2
      ArtifactStore:
        Type: S3
        Location: !Ref PipelineBucket
Outputs:
  PipelineUrl:
    Value: !Sub https://console.aws.amazon.com/codepipeline/home?region=${AWS::Region}#/view/${Pipeline}
    Description: CodePipeline URL
```

6. Run the CloudFormation stack that creates an Elastic IP Address and Pipeline (replacing `youremailaddress@example.com`):

```
aws cloudformation create-stack --stack-name lesson6-eip-cfn-nag-pipeline --template-body file:///home/ec2-user/environment/lesson6/lesson6-eip-cfn-nag-pipeline.yml --parameters ParameterKey=EmailAddress,ParameterValue=youremailaddress@example.com ParameterKey=CodeCommitS3Bucket,ParameterValue=paulduvall.io ParameterKey=CodeCommitS3Key,ParameterValue=ccoa-workshop/ccoa-lesson1-examples.zip --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

7. Go to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) within the EC2 console.
8. Click **Allocate new address**
9. Choose from the **Amazon pool** and click **Allocate**

12. Run the EIP Config Rule Remediation stack:

```
aws cloudformation create-stack --stack-name lesson6-eip-remediation --template-body file:///home/ec2-user/environment/lesson6/lesson6-eip-remediation.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

13. Go back to [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and choose the `eip-attached` rule and click the **Re-evaluate** button.
14. Go back to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) to verify that the EIPs have been removed.

# Additional Exercises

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


## Cleanup

Follow these instructions: [Cleanup](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#cleanup)

