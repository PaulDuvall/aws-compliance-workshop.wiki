# Lesson 1.8

*Objective: Launch a CloudFormation stack that launches a simple deployment pipeline to deploy an application*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.


# Clone CodeCommit Repository

1. If you haven't done so already, [create a CodeCommit repo](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#create-aws-codecommit-repository)
2. Clone the CodeCommit repo: 
```
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/codecommit-demo
```
3. Change directory to your local CodeCommit repo: `cd codecommit-demo`
4. Download sample files zip:

```
cd codecommit-demo
wget https://s3.amazonaws.com/paulduvall.io/aws-compliance-workshop/ccoa-workshop/ccoa-lesson1-examples.zip
```

5. Unzip zip file and remove it
```
unzip ccoa-lesson1-examples.zip
sudo rm -rf ccoa-lesson1-examples.zip
```
6. Add and commit files to your CodeCommit repo
```
git add .
git commit -am "initial commit of sample files"
git push
```

# Launch CloudFormation Stack

1. Run the following from your AWS Cloud9 terminal (replacing `youremailaddress@example.com`): 
```
aws cloudformation create-stack --stack-name pipeline-example --template-body file:///home/ec2-user/environment/aws-compliance-workshop/lesson1-automation/pipeline-example.yml --parameters ParameterKey=EmailAddress,ParameterValue=youremailaddress@example.com ParameterKey=CodeCommitS3Bucket,ParameterValue=paulduvall.io ParameterKey=CodeCommitS3Key,ParameterValue=aws-compliance-workshop/ccoa-lesson1-examples.zip --capabilities CAPABILITY_NAMED_IAM --disable-rollback
```

# Launch the Deployment Pipeline

1. Once the CloudFormation stack is successful, select the checkbox next to the stack and click the **Outputs** tab. 
1. From **Outputs**, click on the **PipelineUrl** output. 

# Get pipeline metdata

```
aws codepipeline get-pipeline --name pipeline-example
```

# Cleanup

From your AWS Cloud9 terminal, type (replacing `mybucket` with the bucket generated in S3 by CodePipeline):

```
aws s3 ls
aws s3 rb s3://mybucket --force
aws cloudformation delete-stack --stack-name pipeline-example
```

# Resources

1. Download the [pipeline-example.yml](https://github.com/PaulDuvall/aws-compliance-workshop/blob/master/lesson1-automation/pipeline-example.yml) CloudFormation template.

# Notes

https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-s3deploy.html
