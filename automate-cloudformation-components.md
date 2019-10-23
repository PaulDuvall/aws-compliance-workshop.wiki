# Lesson 1.1

A CloudFormation template is a set of instructions for creating AWS resources, which includes practically everything that can be created in AWS. At its simplest, the service accepts a template (a YAML-based blueprint describing the resources you want to create or update) and creates a Stack (a set of resources created using a single template). The resulting Stacks represent groups of resources whose lifecycles are inherently linked.

# Use AWS CloudFormation

1. Review [Template Anatomy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)
1. Review the top-level objects of a CloudFormation template: **AWSTemplateFormatVersion**, **Description**, **Parameters**, **Resources**, **Mappings**, **Outputs** in the CloudFormation template. The **Resources** object is the only object that's required
1. **Resources** contain the definitions of the AWS resources you want to create with the template. Each resource is listed separately and specifies the properties necessary for creating that particular resource. The resource declaration begins with a String that specifies the logical name for the resource. The logical name can be used to refer to the resources within the template.
1. You use the **Parameters** to declare values that can be passed to the template when you create the Stack. A parameter is an effective way to specify anything you want users to customize or store in the template itself.
1. You use **Mappings** to declare conditional values that are evaluated in a similar manner as a switch statement. An example mapping might be to select the correct AMI for the Region and the Architecture Type for the instance type.
1. **Outputs** define custom values that are returned by the [describe-stacks](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/describe-stacks.html) command and in the AWS Management Console Outputs tab after the stack is created. You can use Output values to return information from the resources in the stacks such as the URL for a website created in the template.

# Template Anatomy

```
---
AWSTemplateFormatVersion: "version date"

Description:
  String

Metadata:
  template metadata

Parameters:
  set of parameters

Mappings:
  set of mappings

Conditions:
  set of conditions

Transform:
  set of transforms

Resources:
  set of resources

Outputs:
  set of outputs
```

## Examples

```
---
AWSTemplateFormatVersion: '2010-09-09'

Description: This template creates one or more Amazon resources.

Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: "GitHub Configuration"
        Parameters:
          - GitHubToken
          - GitHubUser
          - GitHubRepo
          - GitHubBranch
    ParameterLabels:
      GitHubToken:
        default: GitHub OAuth2 Token
      GitHubUser: 
        default: GitHub User/Org Name
      GitHubRepo: 
        default: GitHub Repository Name
      GitHubBranch: 
        default: GitHub Branch Name

Parameters: 
  DBPort: 
    Default: 3306
    Description: TCP/IP port for the database
    Type: Number
    MinValue: 1150
    MaxValue: 65535
  DBPwd: 
    NoEcho: true
    Description: The database admin account password
    Type: String
    MinLength: 1
    MaxLength: 41
    AllowedPattern: ^[a-zA-Z0-9]*$

Mappings: 
  RegionMap: 
    us-east-1: 
      "HVM64": "ami-0ff8a91507f77f867"
    us-west-1: 
      "HVM64": "ami-0bdb828fd58c52235"
    eu-west-1: 
      "HVM64": "ami-047bb4163c506cd98"
    ap-southeast-1: 
      "HVM64": "ami-08569b978cc4dfa10"
    ap-northeast-1: 
      "HVM64": "ami-06cd52961ce9f0d85"

Conditions: 
  CreateProdResources: !Equals [ !Ref EnvType, prod ]

Transform: AWS::Serverless-2016-10-31

Resources: 
  MyInstance: 
    Type: "AWS::EC2::Instance"
    Properties: 
      UserData: 
        "Fn::Base64":
          !Sub |
            Queue=${MyQueue}
      AvailabilityZone: "us-east-1a"
      ImageId: "ami-0ff8a91507f77f867"
  MyQueue: 
    Type: "AWS::SQS::Queue"
    Properties: {}
    
**Outputs**:
  StackVPC:
    Description: The ID of the VPC
    Value: !Ref MyVPC
    Export:
      Name: !Sub "${AWS::StackName}-VPCID"
```


# Simple CloudFormation Template

```
---
AWSTemplateFormatVersion: '2010-09-09'
Description: This template creates one or more Amazon resources. You will be billed for the AWS resources used if you create a stack from this template.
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
  MyAWSAccountId:
    Value:
      Ref: MyQueue
```

## Pseudo Parameters

* [Pseudo Parameters Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html)


# Launching a Stack from a Template

## CLI

Here's an example using the AWS CLI called from the Cloud9 terminal: 

```
aws cloudformation create-stack --stack-name simple-stack --template-url https://s3.amazonaws.com/cloudformation-templates-stelligent/labs/_example/example.yml --capabilities CAPABILITY_NAMED_IAM

aws cloudformation describe-stacks --stack-name simple-stack --query 'Stacks[0].Outputs[?OutputKey==`SourceQueueARN`].OutputValue' --output text
```

## AWS Console

1. Go to the [AWS CloudFormation Console](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/)
1. Click **Create stack**
1. In the **Amazon S3 URL** field, enter `https://s3.amazonaws.com/cloudformation-templates-stelligent/labs/_example/example.yml`
1. Click **Next**
1. Enter a **Stack name** (e.g. `ccoa-simple-stack`) and click **Next**
1. Click **Next**
1. Click **Create stack** and wait for the stack to launch.

![CloudFormation Stack](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/automate/automate-cfn-stack.png)


## SDK

Here's an example using the [Node.js SDK for AWS](https://aws.amazon.com/sdk-for-node-js/):

```
var AWS = require('aws-sdk');
AWS.config.update({region: 'us-east-1'});
const codepipeline = new AWS.CodePipeline();
const ssm = new AWS.SSM();
var iCodePipelineStack = "";

function getCodePipelineStack(callback) { 
    var params = {
        Name: 'CodePipelineStack', /* required */
        WithDecryption: false
    };
    ssm.getParameter(params, function(err, data) {
      if (err) console.log(err, err.stack); // an error occurred
      else iCodePipelineStack = data.Parameter['Value']; callback(); // successful response
    });
} 

exports.handler = function(event, context) {
  getCodePipelineStack(function() {
    console.log(iCodePipelineStack);
    var params = {
      name: iCodePipelineStack
    };
    codepipeline.startPipelineExecution(params, function(err, data) {
      if (err) console.log(err, err.stack); // an error occurred
      else     console.log(data);   // successful response
    });
  });
};
```

# CloudFormation Benefits

# Model it all
AWS CloudFormation allows you to model your entire infrastructure in a text file. This template becomes the single source of truth for your infrastructure. This helps you to standardize infrastructure components used across your organization, enabling configuration compliance and faster troubleshooting.

# Automate and deploy
AWS CloudFormation provisions your resources in a safe, repeatable manner, allowing you to build and rebuild your infrastructure and applications, without having to perform manual actions or write custom scripts. CloudFormation takes care of determining the right operations to perform when managing your stack, and rolls back changes automatically if errors are detected.

# It's just code
Codifying your infrastructure allows you to treat your infrastructure as just code. You can author it with any code editor, check it into a version control system, and review the files with team members before deploying into production.

[Source](https://aws.amazon.com/cloudformation/)

# CloudFormation Documentation

[AWS Documentation Hub](https://docs.aws.amazon.com/)

Here's the [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation).

There's a [user guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/), [API Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/), and [CLI](https://docs.aws.amazon.com/cli/latest/reference/cloudformation) documentation for CloudFormation. You can also visit [AWS Solutions](https://aws.amazon.com/solutions/) for production-ready solutions you can launch from CloudFormation.

## User Guide
Review the AWS CloudFormation [user guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/).

[AWS Resource and Property Types Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)


Go to **Template Reference** and then **Resource and Property Reference**

## API Reference
Review the AWS CloudFormation [API Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/APIReference/).

## CLI Reference
Review the [CLI](https://docs.aws.amazon.com/cli/latest/reference/cloudformation) documentation for CloudFormation.

## AWS Solutions
Review [AWS Solutions](https://aws.amazon.com/solutions/).

![AWS Solutions](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/automate/automate-aws-solutions.png)

## AWS CodeStar

[AWS CodeStar](https://console.aws.amazon.com/codestar) has many end-to-end continuous delivery examples that you can use to get started.

![AWS CodeStar](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/automate/automate-codestar.png)

