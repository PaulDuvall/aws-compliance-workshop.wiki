# OLT

* Group Chat
* Q&A
* Lesson Quizzes
* Breaks

# Two Years?

![2 Years](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/course-intro/course-intro-integrate-button.jpg)


# "These go to eleven"
![11](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/course-intro/course-intro-11.jpg)


# Continuous Compliance on AWS course

This course is most useful if you're a software developer or a security & compliance professional who wants to integrate compliance into every facet of the software development and delivery process. It assumes you have a working knowledge of AWS and programming experience and want to make compliance ubiquitous across all your systems.

In this course, you'll learn how to automate compliance on AWS using [AWS Developer Tools](https://aws.amazon.com/products/developer-tools/) and [AWS Management & Governance](https://aws.amazon.com/products/management-tools/) services. The focus of the course is on how to apply continuous delivery to compliance and not on software architectures.

The Continuous Compliance on AWS course has a heavy focus on the *use* of AWS Developer Tools, AWS Management & Governance tools, and other services, most notably:
  * [AWS CloudFormation](https://aws.amazon.com/cloudformation/) - a tool you can use to create and manage resources with templates
  * [AWS CodePipeline](https://aws.amazon.com/codepipeline/) - a fully-managed service for releasing software using Continuous Delivery
  * [AWS CodeCommit](https://aws.amazon.com/codecommit/) -  a fully-managed service for storing code in private Git repositories
  * [AWS CodeBuild](https://aws.amazon.com/codebuild/) - a fully-managed service for building and testing code
  * [AWS Config](https://aws.amazon.com/config/) & Config Rules - a fully-managed service for tracking resource inventory and changes. AWS Config Rules checks whether changes violate any of the conditions in your rules.

# Examples

All of the examples in this course are automated via AWS CloudFormation. AWS CodePipeline is the service used for continuous delivery of compliance checks in this course. All of the examples are available from a GitHub repository that will be referenced throughout this course: https://github.com/PaulDuvall/aws-compliance-workshop/.

# Fees

If you launch all of the sample solutions and then terminate the resources after one day, you will spend less than $15 on AWS fees for the use of the AWS services. While the course predominantly uses AWS tools, there will be some third-party integrations and open-source tools incorporated into the examples. You can [fork](https://github.com/PaulDuvall/aws-compliance-workshop/fork) the GitHub repository to make your own changes.

# Lessons
In [Lesson 1](Automating-AWS-Resources), Automating AWS Resources, you will describe core AWS CloudFormation components and its benefits, access the CloudFormation Documentation, access the CloudFormation Console, describe key AWS CDK Features, describe core AWS CodePipeline components and its benefits, use the CodePipeline console, and launch a CloudFormation stack that deploys a simple deployment pipeline.

In [Lesson 2](Preventive-Controls), Preventive Controls, you will describe cfn_nag, describe SQL Injection and Cross-Site Scripting, run cfn_nag from the command line, and configure cfn_nag to run from CodePipeline

In [Lesson 3](Detective-Controls), Detective Controls, you will describe AWS Config and Config Rules, setup AWS Config Rules via Console, configure Managed Rules to run on your AWS account, run Managed Config Rules from the console, run managed Config Rules using CloudFormation

In [Lesson 4](More-Detective-Controls), More Detective Controls, you will describe Custom Config Rules, describe CloudWatch Event Rules, and setup custom Config Rules using the Rules Development Kit (RDK)

In [Lesson 5](Automated-Remediation), Automated Remediation, you will describe Built-in Automatic Remediations, describe Chatbots, write auto remediations, and run an AWS Config Rule auto remediation routine

In [Lesson 6](Continuous-Compliance), Continuous Compliance, you will describe detection and remediation problem statement, describe encryption detection and remediation workflow, create CloudFormation template for Automated AWS Config Rules, and create deployment pipeline for encryption detection and remediation workflow.

## The current state of compliance

![Typical Scenario](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/course-intro/course-intro-integrate-button.jpg)

How does compliance work in many organizations? From what I’ve seen, it might look something like this:

‘Internal compliance is conducting an audit in three weeks, we need to make sure we’re compliant with all of our internal policies’. What ensues is a heroic effort of people discovering or creating documents and other artifacts indicating what their policies are along with some checklists stipulating that they have indeed been executed against ‘the software system’ and this often includes signed approvals from bodies like Change Advisory Boards and such. If the scope is at the enterprise level, people might spend late nights and weekends just to prepare themselves for the audit or they might run through mock Q&As. After the audit, the team receives a report based on a snapshot in time and – viewing with a cynical lens – people try to determine who was most at fault for any arising issues. 

Most of the typical activities involved in “compliance” are nothing more than what Jez Humble refers to as Risk Management Theatre: a mere spectacle that has very little to do with assessing or reducing actual risk. It’s also very often focused on human failure versus systems failure (aka: “someone to blame” without fixing the root cause of the problem). Moreover, the activities are focused on a single point in time; a single event and not considering the reality that software is a dynamic system.

### Challenges

* **Inability to Scale** – Inability to adapt to speed of change at scale. In the cloud, large scale can be achieved instantly and manual compliance cannot adapt to this type of scale.
* **Inability to Properly Assess**  – Inability to quickly and accurately assess infrastructure state changes. Even before the cloud, infrastructure changes were regularly occurring that might violate an organization’s policies without the knowledge of those who managed this infrastructure. With the ability to make changes through APIs via the cloud, these changes are exponential making it extremely difficult to assess without a systematic and automated approach
* **Compliance “Events”** – Monumental efforts to comply with internal and external audits. Martin Fowler is fond of saying that Continuous Integration makes integration a “nonevent”. Without Continuous Compliance, audits and other reviews become an event that takes up a lot of time and resources.
* **Manual Efforts** – Repeatedly performing the same manual efforts to achieve “compliance” with organizational policies. Without continuous compliance, your organization is always “noncompliant” because of the state of change and the inability to assess compliance without a fully automated approach.
* **Less Effective Feedback Release Less Often** – Reduce product teams’ ability to increase the speed of change to their end users. Because compliance is either performed fully or partially manually, there’s often a separate event in the release lifecycle in which a person or team audits the software system. Since there’s minimal integrity in a manual process, the results are suspect and often do not reduce risk. What’s worse, because it takes so much time, teams will forego these checks exposing themselves to greater risk. This approach reduces effective feedback from end users and increases risk when software systems are noncompliant to the organization’s policies.


## Continuous Delivery

[![](https://pmd-polly-1728-polly-files.s3.amazonaws.com/cd-assembly.png)](https://youtu.be/cmv8AH6P7c8)


One way to visualize this is to imagine a factory assembly line where cross-functional engineers work on various parts of the software as is moves in its lifecycle. 

Now, in the past teams might only deliver software every few months or so - because of manual, error-prone processes. Often pieces of the delivery package go back and forth between teams separated by silos. This is a long, drawn-out and expensive exercise with the final package assembled at the 11th hour with teams vowing to never repeat it again. 

With this, software can be delivered several times a day, once a week or as often as you want - it’s always in a releasable state. 

When compared to traditional delivery methods, it offers two keys advantages. The first is that the software is always ready to release meaning you don’t stop and make a special effort to release the software. The second is that there aren’t any walls between the teams. Instead, there are autonomous teams that are made up of developers, testers, infrastructure, etc. all contributing to a single path to production. 

We’re not just talking about application developer changes here. No matter if it’s a change to the infrastructure, data or whatever, the entire package gets built, tested, analyzed and deployed. When it passes all these checks, it becomes a release candidate that could potentially released to users, if the business chooses to do so. 

Now, when a problem is discovered, quick feedback notifies team members that something’s wrong that needs to be fixed and the assembly line stops. This is when team members make it a priority to fix the error and commit it so that it moves along in the path to production. 

So, in summary, it’s concerned with all parts of the software system and how all team members work as part of this single path to production. This way, software gets to users quicker and in a more predictable manner.

