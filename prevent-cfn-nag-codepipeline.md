# Lesson 2.3

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

## Review Files

* **[buildspec.yml](../tree/master/lesson2-preventive/buildspec.yml)** - Build specification for that runs from an AWS CodeBuild action in AWS CodePipeline
* **[cfn-nag-pipeline.yml](../tree/master/lesson2-preventive/cfn-nag-pipeline.yml)** - CloudFormation template that provisions AWS CodePipeline and associated resources to run the cfn_nag security static analysis tool as part of the deployment pipeline
* **[volume-encrypted.yml](../tree/master/lesson2-preventive/volume-encrypted.yml)** - CloudFormation template that provisions an _encrypted_ EBS Volume
* **[volume.yml](../tree/master/lesson2-preventive/volume.yml)** - CloudFormation template that provisions an _unencrypted_ EBS Volume

# Launch CloudFormation Stack

From your Cloud9 terminal, type the following (replacing `youremailaddress@example.com`):

```
aws cloudformation create-stack --stack-name cfn-nag-pipeline --template-body file:///home/ec2-user/environment/aws-compliance-workshop/lesson2-preventive/cfn-nag-pipeline.yml --parameters ParameterKey=EmailAddress,ParameterValue=youremailaddress@example.com --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

## Launch Pipeline

1. Go to the [CloudFormation console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks) to see the stack being launched.
1. Once the CloudFormation stack is successful, select the checkbox next to the stack and click the **Outputs** tab. 
1. From **Outputs**, click on the **PipelineUrl** output to open the pipeline in AWS CodePipeline


# Additional Resources

* [lesson2-preventive](https://github.com/PaulDuvall/aws-compliance-workshop/tree/master/lesson2-preventive)
* https://github.com/stelligent/cfn_nag_examples