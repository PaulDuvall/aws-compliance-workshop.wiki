# 5.3

*Objective: Run an AWS Config Rule auto remediation routine from CodePipeline and CloudFormation*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

# Elastic IP Auto Remediation in CloudFormation

1. Change directory: 

```
cd ~/environment/ccoa
```

2. Create a new file 

```
touch ccoa-lesson5-eip.yml
```

3. Paste the contents of the CloudFormation template into `ccoa-lesson5-eip.yml` and save the file 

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

4. Once the CloudFormation stack has completed sucessfully, go to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) within the EC2 console.
5. Click **Allocate new address** (and create a few of theses)
6. Choose from the **Amazon pool** and click **Allocate**
7. Run the EIP Config Rule Remediation stack:

```
aws cloudformation create-stack --stack-name ccoa-lesson5-eip --template-body file:///home/ec2-user/environment/ccoa/ccoa-lesson5-eip.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

8. Once the [CloudFormation](https://console.aws.amazon.com/cloudformation/) stack has completed successfully, go back to [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and choose the `eip-attached` rule and click the **Re-evaluate** button.
![Config Rules Dashboard](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-config-eip-results.png)
9. Go back to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) to verify that the EIPs have been removed.

# Additional Exercises

## Get a list of SSM Documents

```
aws ssm list-documents --filters Key=DocumentType,Values=Automation
```

## Manual Auto Remediation (Example)

```

aws ssm start-automation-execution --document-name AWS-EnableCloudTrail --parameters TrailName=my-trail,S3BucketName=mybucket,AutomationAssumeRole=arn:aws:iam::123456789012:role/AutomationRole
```

## Create CloudFormation stack for CloudTrail Log File Validation Config Rule

1. Change directory: 

```
cd ~/environment/ccoa
```

2. Create a new file 

```
touch ccoa-lesson5-cloudtrail.yml
```

3. Paste the contents of the CloudFormation template into **ccoa-lesson5-cloudtrail.yml** and save the file 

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
aws cloudformation create-stack --stack-name ccoa-lesson5-cloudtrail --template-body file:///home/ec2-user/environment/ccoa/ccoa-lesson5-cloudtrail.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

### Check CloudFormation stack status

```
aws cloudformation describe-stacks --stack-name ccoa-lesson5-cloudtrail
```

or, go to [CloudFormation console](https://console.aws.amazon.com/cloudformation/)


## View AWS Config Rules

1. Launch [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view)

## Update CloudTrail Settings for a Trail

1. Go to [CloudTrail Settings](https://console.aws.amazon.com/cloudtrail/home?region=us-east-1#/configuration)
2. Select one of the *trails*
3. Scroll down to *Storage location* and click on the *Edit Pencil* icon
4. Select the **Yes** radio button for **Enable log file validation**
5. Click **Save**
6. Go back to the [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and refresh the rule


## Resources

* [ec2-eip-remediation.yml](https://github.com/PaulDuvall/aws-compliance-workshop/tree/master/lesson5-remediation/ec2-eip-remediation.yml)
* [AWS::Config::ConfigRule properties](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-config-configrule.html#aws-resource-config-configrule-properties)
* [Start Automation Execution Examples](https://docs.aws.amazon.com/cli/latest/reference/ssm/start-automation-execution.html#examples)
* [AWS-ReleaseElasticIP](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-aws-releaseelasticip.html) SSM Automation


## Cleanup

Follow these instructions: [Cleanup](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#cleanup)