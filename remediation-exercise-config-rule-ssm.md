# Lesson 5.2

*Objective: Run an AWS Config Rule auto remediation routine*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

## Get a list of SSM Documents

```
aws ssm list-documents --filters Key=DocumentType,Values=Automation
```

## Manual Auto Remediation (Example)

```

aws ssm start-automation-execution --document-name AWS-EnableCloudTrail --parameters TrailName=my-trail,S3BucketName=s3bucketname,AutomationAssumeRole=arn:aws:iam::123456789012:role/AutomationRole

```

## Create CloudFormation stack for Elastic IP Address Config Rule

1. Create `lesson5` directory from your AWS Cloud9 environment: 

```
mkdir ~/environment/lesson5
```

2. Change directory:

```
cd ~/environment/lesson5
```

3. Create a new file 

```
touch ec2-eip-remediation.yml
```

3. Paste the contents of the CloudFormation template into `ec2-eip-remediation.yml` and save the file 

## CloudFormation Template to run Auto Remediation Routine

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

## Launch the CloudFormation stack to enable the Auto Remediation

From your AWS Cloud9 environment, run the following command:

```
aws cloudformation create-stack --stack-name ec2-eip-remediation --template-body file:///home/ec2-user/environment/lesson5/ec2-eip-remediation.yml --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

### Check CloudFormation stack status

```
aws cloudformation describe-stacks --stack-name ec2-eip-remediation
```

or, go to [CloudFormation console](https://console.aws.amazon.com/cloudformation/designer/home?region=us-east-1)

![Remediation CloudFormation](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/remediation/remediation-cfn.png)

## Elastic IP Addresses Exercise

1. Launch [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view)
2. Go to the [CloudWatch Event Rules Console](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:) and select `auto-remediate-eip-attached` and view the rule
3. Go to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) within the EC2 console.
4. Click **Allocate new address**
5. Choose from the **Amazon pool** and click **Allocate**
6. Go back to [AWS Config Rules console](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and choose the `eip-attached` rule and click the **Re-evaluate** button.
7. Go back to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) to verify that the EIPs have been removed.

 
### Example CloudWatch Event Rule

![CloudWatch Event Rules](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect-more/detect-more-cwe-rules.png)

## Resources

* [ec2-eip-remediation.yml](https://github.com/PaulDuvall/aws-compliance-workshop/tree/master/lesson5-remediation/ec2-eip-remediation.yml)
* [AWS::Config::ConfigRule properties](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-config-configrule.html#aws-resource-config-configrule-properties)
* [Start Automation Execution Examples](https://docs.aws.amazon.com/cli/latest/reference/ssm/start-automation-execution.html#examples)
* [AWS-ReleaseElasticIP](https://docs.aws.amazon.com/systems-manager/latest/userguide/automation-aws-releaseelasticip.html) SSM Automation
