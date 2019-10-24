# 1.2 Access the CloudFormation console

Review and ensure that you have setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

# Create a new CloudFormation template

From your AWS Cloud9 terminal, create a new directory and then a new file.

```
mkdir /home/ec2-user/environment/lesson1
cd /home/ec2-user/environment/lesson1
touch cfn-example.yml
```

Open the **cfn-example.yml** file and paste the contents below and save the file:

```
---
AWSTemplateFormatVersion: '2010-09-09'
Description: This template creates one or more Amazon resources. 
  You will be billed for AWS resources used if you create a stack
Resources:
  MyQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName:
        Fn::Join:
        - ''
        - - SampleQueue-
          - Ref: AWS::StackName
Outputs:
  SourceQueueARN: 
    Description: "ARN of source queue"
    Value: 
      Fn::GetAtt: 
        - "MyQueue"
        - "Arn"
```

# Launch CloudFormation Stack from Console

From your Cloud9 terminal environment, type the following (replace `mybucket` with the bucket name you created when [creating an S3 bucket](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#create-an-s3-bucket))

```
aws s3 sync /home/ec2-user/environment/lesson1 s3://mybucket
```

1. Go to the [CloudFormation Console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/)
2. Click **Create stack**
3. Enter `https://mybucket.s3.amazonaws.com/cfn-example.yml` in the **Amazon S3 URL** field (replacing `mybucket` with your unique name)
4. Click **Next**
5. Enter `simple-sqs-stack` for the **Stack name** and click **Next** on the *Specify stack details* page
6. Select **Disabled** radio button for *Rollback on failure* under *Stack creation options*
7. Click **Next**
8. Click **Create stack**

![CloudFormation Console](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/automate/automate-cloudformation-console.png)


# View the Outputs

1. Go to the [CloudFormation console](https://console.aws.amazon.com/cloudformation/) and select the stack once it is **CREATE_COMPLETE**, select the **Outputs** tab and select the checkbox next to the stack and click the **Outputs** tab. 
1. From **Outputs**, view the **SourceQueueARN** output. 


# Resources

* Download the [cfn-example.yml](https://github.com/PaulDuvall/aws-compliance-workshop/blob/master/lesson1-automation/cfn-example.yml) CloudFormation template.

# Cleanup

* To cleanup resources, follow the [Cleanup](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#cleanup) instructions.