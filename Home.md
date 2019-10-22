![Mphasis Logo](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/mphasis-logo.png)

Welcome to the Continuous Compliance on AWS Workshop. 

<!-- TOC -->
- [**Course Introduction**](Course-Introduction) - **10 mins**
- [**Setup Development Environment**](Course-Prerequisites) - **10 mins**
- [**Lesson 1: Automating AWS Resources**](automate-intro) - **45 mins**
    - [Learning objectives](lesson-1-learning-objectives) - 1 min
    - [1.1 AWS CloudFormation](automate-cloudformation-components) - 8 mins
    - [1.2 EXERCISE: Access the CloudFormation console](automate-cloudformation-console) - 5 mins
    - [1.3 AWS CodePipeline](automate-codepipeline-components) - 10 mins
    - [1.4 EXERCISE: Use the CodePipeline Console](automate-codepipeline-console) - 10 mins
    - [1.5 EXERCISE: Launch a CloudFormation stack that deploys a simple deployment pipeline](automate-launch-pipeline-stack) - 10 mins
    - [Lesson 1 Quiz](Lesson-1-Quiz) - 2 mins
- [**Lesson 2: Preventive Controls**](prevent-intro) - **31 mins**
    - [Learning objectives](lesson-2-learning-objectives) - 1 min
    - [2.1 Describe cfn_nag](prevent-about-cfn-nag) - 10 mins
    - [2.2 EXERCISE: Run cfn_nag from the command line](prevent-cfn-nag-cli) - 8 mins
    - [2.3 EXERCISE: Configure cfn_nag to run from CodePipeline](prevent-cfn-nag-codepipeline) - 10 mins
    - [Lesson 2 Quiz](Lesson-2-Quiz) - 2 mins
- [**Lesson 3: Detective Controls**](detect-intro) - **37 mins**
    - [Learning objectives](lesson-3-learning-objectives) - 1 min
    - [3.1 Describe AWS Config and Config Rules](detect-about-aws-config) - 8 mins
    - [3.2 EXERCISE: Setup AWS Config Rules via console](detect-about-managed-config-rules) - 8 mins
    - [3.3 EXERCISE: Run Managed Config Rules from the console](detect-exercise-run-managed-config-rules-console) - 8 mins
    - [3.4 EXERCISE: Run Managed Config Rules using CloudFormation](detect-exercise-run-managed-config-rules-cloudformation) - 10 mins
    - [Lesson 3 Quiz](Lesson-3-Quiz) - 2 mins
- [**Lesson 4: More Detective Controls**](detect-more-intro) - **31 mins**
    - [Learning objectives](lesson-4-learning-objectives) - 1 min
    - [4.1 Describe Custom Config Rules](detect-more-about-custom-config-rules) - 8 mins
    - [4.2 Describe CloudWatch Event Rules](detect-more-about-cloudwatch-event-rules) - 8 mins
    - [4.3 EXERCISE: Setup Custom Config Rules using the Rules Development Kit (RDK)](detect-more-exercise-custom-config-rules-rdk) - 12 mins
    - [Lesson 4 Quiz](Lesson-4-Quiz) - 2 mins
- [**Lesson 5: Automated Remediation**](remediation-intro) - **36 mins**
    - [Learning objectives](lesson-5-learning-objectives) - 1 min
    - [5.1 Describe different ways to perform automatic remediations](remediation-description) - 6 mins
    - [5.2 EXERCISE: Run an AWS Config Rule auto remediation routine from the Console](remediation-exercise-config-rule-ssm) - 12 mins
    - [5.3 EXERCISE: Run an AWS Config Rule auto remediation routine from CloudFormation](remediation-exercise-config-rule-cfn-pipeline) - 15 mins
    - [Lesson 5 Quiz](Lesson-5-Quiz) - 2 mins
- [**Lesson 6: Continuous Compliance**](compliance-intro) - **36 mins**
    - [Learning objectives](lesson-6-learning-objectives) - 1 min
    - [6.1 Describe prevention, detection and remediation workflow](compliance-description) - 8 mins
    - [6.2 EXERCISE: Manually provision an automatic remediation solution using Config Rules, CloudWatch Event Rules, and Lambda](compliance-exercise-cloudformation-config-rules) - 10 mins
    - [6.3 EXERCISE: Create a continuous delivery solution for preventing, detecting, and remediating noncompliant resources using CloudFormation and CodePipeline](compliance-exercise-cloudformation-pipeline) - 15 mins
    - [Lesson 6 Quiz](Lesson-6-Quiz) - 2 mins
- [**Course Summary**](Course-Summary) - **3 mins**

<!-- /TOC -->