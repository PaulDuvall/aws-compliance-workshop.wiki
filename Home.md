![Mphasis Logo](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/mphasis-logo.png)

Welcome to the Continuous Compliance on AWS Workshop. 

<!-- TOC -->
- [**Course Introduction**](Course-Introduction)
- [**Setup Development Environment**](Course-Prerequisites)
- [**Lesson 1: Automating AWS Resources**](automate-intro)
    - [1.1 Describe core AWS CloudFormation components](automate-cloudformation-components)
    - [1.2 Describe benefits of CloudFormation](automate-cloudformation-benefits)
    - [1.3 EXERCISE: Access the CloudFormation documentation](automate-cloudformation-documentation)
    - [1.4 EXERCISE: Launch a simple Cloudformation stack and review console](automate-cloudformation-console)
    - [1.5 Describe core AWS CodePipeline components](automate-codepipeline-components)
    - [1.6 Describe benefits of of CodePipeline](automate-codepipeline-benefits)
    - [1.7 Use the CodePipeline Console](automate-codepipeline-console)
    - [1.8 EXERCISE: Launch a CloudFormation stack that deploys a simple deployment pipeline](automate-launch-pipeline-stack)
    - [Lesson 1 Quiz](Lesson-1-Quiz)
- [**Lesson 2: Preventive Controls**](prevent-intro)
    - [2.1 Describe cfn_nag](prevent-about-cfn-nag)
    - [2.2 EXERCISE: Run cfn_nag from the command line](prevent-cfn-nag-cli)
    - [2.3 EXERCISE: Configure cfn_nag to run from CodePipeline](prevent-cfn-nag-codepipeline)
    - [Lesson 2 Quiz](Lesson-2-Quiz)
- [**Lesson 3: Detective Controls**](detect-intro)
    - [*3.1 Describe AWS Config and Config Rules](detect-about-aws-config)
    - [3.2 EXERCISE: Setup AWS Config Rules via console](detect-about-managed-config-rules)
    - [3.3 EXERCISE: Run Managed Config Rules from the console](detect-exercise-run-managed-config-rules-console)
    - [3.4 EXERCISE: Run Managed Config Rules using CloudFormation](detect-exercise-run-managed-config-rules-cloudformation)
    - [Lesson 3 Quiz](Lesson-3-Quiz)
- [**Lesson 4: More Detective Controls**](detect-more-intro)
    - [4.1 Describe Custom Config Rules](detect-more-about-custom-config-rules)
    - [4.2 Describe CloudWatch Event Rules](detect-more-about-cloudwatch-event-rules)
    - [4.3 EXERCISE: Setup Custom Config Rules using the Rules Development Kit (RDK)](detect-more-exercise-custom-config-rules-rdk)
    - [Lesson 4 Quiz](Lesson-4-Quiz)
- [** **Lesson 5: Automated Remediation**](remediation-intro)
    - [*5.1 Describe built-in automatic remediations](remediation-description)
    - [**5.2 Chatbots for recommendations](remediation-chatbot)
    - [5.3 EXERCISE: Run an AWS Config Rule auto remediation routine](remediation-exercise-config-rule)
    - [Lesson 5 Quiz](Lesson-5-Quiz)
- [**Lesson 6: Continuous Compliance**](compliance-intro)
    - [6.1 Describe encryption detection and remediation workflow](compliance-description)
    - [6.2 EXERCISE: Create CloudFormation template for AWS Config Settings](compliance-exercise-cloudformation-config-rules)
    - [*6.3 EXERCISE: Create deployment pipeline for encryption detection and remediation workflow](compliance-exercise-cloudformation-pipeline)
    - [Lesson 6 Quiz](Lesson-6-Quiz)
- [**Course Summary**](Course-Summary)


<!-- /TOC -->

# Notes

* [CDK Python Reference](https://docs.aws.amazon.com/cdk/api/latest/python/index.html)
```taskcat -c /home/ec2-user/environment/taskcat/examples/sample-taskcat-project/ci/taskcat.yml```
* See [DevOps Essentials on AWS Quiz](https://docs.google.com/spreadsheets/d/1Tz0c2rBFLoAjSgsZu-sd5_DhWUBaNxhNqdAh6zYiw7w/) 
