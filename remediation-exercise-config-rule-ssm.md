# Lesson 5.2

**@todo: FIX THIS**

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

# Autoremediate from the AWS Console

## Create a Config Rule for eip-attached
1. Go to the AWS [Config](https://console.aws.amazon.com/config/) console
2. Click the **Add Rule** button
3. Type `eip` in the textbox and select **eip-attached** from the managed Config Rules
4. Click **Save**
5. Once saved, click the role and copy the **Config rule ARN** for later

## Create unattached Elastic IP Addresses
1. Go to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) within the EC2 console.
2. Click **Allocate new address** (and create a few of theses)
3. Choose from the **Amazon pool** and click **Allocate**

# View AWS Config Rules Dashboard

# Create an IAM Role with SSM Permissions
1. Go to [AWS IAM](https://console.aws.amazon.com/iam/)
2. Click on **Roles**
3. Click **Create role**
4. Select **EC2** and click **Next: Permissions**
5. Type `SSM` and choose the checkbox next to **AmazonSSMAutomationRole** and click **Next: Tags**
6. Click **Next: Review**
7. Type `ccoa-ssm-role` for the **Role name** and click **Create role**
8. Select the role and copy the **Role ARN** to use later

## Event Pattern

# Create a CloudWatch Event Rule

1. Go to [Amazon CloudWatch](https://console.aws.amazon.com/cloudwatch/)
2. Click on **Rules**
3. Click on **Add Rule**

## Event Pattern
```
{
  "detail-type": [
    "Config Rules Compliance Change"
  ],
  "source": [
    "aws.config"
  ],
  "detail": {
    "configRuleARN": [
      "arn:aws:config:us-east-1:ACCOUNTID:config-rule/config-rule-abcdef"
    ],
    "newEvaluationResult": {
      "complianceType": [
        "NON_COMPLIANT"
      ]
    }
  }
}
```

## Targets

1. SSM Automation
2. AWS-ReleaseElasticIP
3. Input Transformer 
```
{"eip_allocid":"$.detail.resourceId"}
```
```
{"AllocationId":[<eip_allocid>],"AutomationAssumeRole":["arn:aws:iam::ACCOUNTID:role/ccoa-lesson5-eip-AutoRemediationIamRole-WRZRIJ26LL1O"]}
```
4. Use existing role (and use the role you created)