# Lesson 2.3

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

## Review Files

* **[buildspec.yml](../tree/master/lesson2-preventive/buildspec.yml)** - Build specification for that runs from an AWS CodeBuild action in AWS CodePipeline
* **[cfn-nag-pipeline.yml](../tree/master/lesson2-preventive/cfn-nag-pipeline.yml)** - CloudFormation template that provisions AWS CodePipeline and associated resources to run the cfn_nag security static analysis tool as part of the deployment pipeline
* **[volume-encrypted.yml](../tree/master/lesson2-preventive/volume-encrypted.yml)** - CloudFormation template that provisions an _encrypted_ EBS Volume
* **[volume.yml](../tree/master/lesson2-preventive/volume.yml)** - CloudFormation template that provisions an _unencrypted_ EBS Volume

# Create a new template

1. Create a new S3 bucket using these [instructions](https://github.com/paulduvall/aws-compliance-workshop/wiki/Course-Prerequisites#create-an-s3-bucket). Name the bucket `ccoa-random-4char-string-lesson2` (while yours will need to be globally unique, an example is ccoa-n8hc-lesson2)

2. Download sample files zip:

```
cd ~/environment
mkdir lesson2
cd lesson2
wget https://s3.amazonaws.com/paulduvall.io/ccoa-workshop/ccoa-lesson2-examples.zip
```

3. Sync files to S3

Run the command below (replacing `random-4char-string`)
```
aws s3 sync /home/ec2-user/environment/lesson2 s3://ccoa-random-4char-string-lesson2
```

4. From AWS Cloud9, create a new file: `touch cfn-nag-pipeline.yml`
5. Open the file and paste the template configuration below and save.

```
---
AWSTemplateFormatVersion: '2010-09-09'
Description: Run cfn_nag as part of AWS CodeBuild in CodePipeline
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
    Default: ccoa-wrong
  CodeCommitS3Key:
    Description: zipfile key located in CodeCommitS3Bucket 
    Type: String
    Default: ccoa-lesson2-examples.zip
Resources:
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
# Launch the CloudFormation stack from the CLI

From your Cloud9 terminal, type the following (replacing `youremailaddress@example.com` and `ccoa-random-4char-string-lesson2`):

```
aws cloudformation create-stack --stack-name cfn-nag-pipeline --template-body file:///home/ec2-user/environment/lesson2/cfn-nag-pipeline.yml --parameters ParameterKey=EmailAddress,ParameterValue=youremailaddress@example.com ParameterKey=CodeCommitS3Bucket,ParameterValue=ccoa-random-4char-string-lesson2 --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

**Check the status**

```aws cloudformation describe-stacks --stack-name cfn-nag-pipeline```

View the [CodeCommit repo](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/cfn-nag-pipeline/browse?region=us-east-1)

## Launch Pipeline

1. Go to the [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks) to see the stack being launched.
1. Once the CloudFormation stack is successful, select the checkbox next to the stack and click the **Outputs** tab. 
1. From **Outputs**, click on the **PipelineUrl** output to open the pipeline in AWS CodePipeline

# Fix the build 

1. Go to the [CodeCommit repo](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories/cfn-nag-pipeline/browse?region=us-east-1)
2. Open `buildspec.yml` and change from `volume.yml` to `volume-encrypted.yml` and commit the changes
3. Go back to the [pipeline](https://console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-1) you created and watch the change.



# Additional Resources

* [lesson2-preventive](https://github.com/PaulDuvall/aws-compliance-workshop/tree/master/lesson2-preventive)
* https://github.com/stelligent/cfn_nag_examples