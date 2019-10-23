In order to run all of the examples, you will need to need to run through the following steps:

# Create or access an AWS Account and grant IAM privileges

1. Go to the [Amazon Web Services](https://aws.amazon.com/) page.
1. Select **Create a Free Account**.
1. If you don’t have any account with AWS, choose **I'm a New User**; Otherwise, select enter your credentials.
1. Enter your login information, contact and billing information and read/accept AWS terms. During the account creation process, you will need to enter a code into your phone for verification purposes.
1. Once you've completed the registration process, you will be sent an email with further instructions. You can access the console at anytime by clicking the [link here](https://console.aws.amazon.com/).
1. Setup a new user and permissions using the [IAM Console](https://console.aws.amazon.com/iam/). For this course, ideally you'll want to have Administrators access. See [Creating Your First IAM Admin User and Group ](https://docs.aws.amazon.com/en_pv/IAM/latest/UserGuide/getting-started_create-admin-group.html) for more information. 

## AWS Permissions

While you'll ideally have Administrator access to your AWS account, if you do not, you'll need permissions to the following AWS Services and Actions:

* Amazon CloudWatch
* Amazon SNS
* Amazon SQS
* Amazon S3
* AWS Cloud9
* AWS CloudFormation
* AWS CodeBuild
* AWS CodePipeline
* AWS Config
* AWS IAM
* AWS Secrets Manager

For more information on setting IAM permissions, see [Actions, Resources, and Condition Keys for AWS Services](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_actions-resources-contextkeys.html)


# Setup AWS Cloud9

1. Go to the [Amazon Cloud9 console](https://us-east-1.console.aws.amazon.com/cloud9/) and select **Create environment**
1. Enter a **Name** and **Description**
1. Select **Next step**
1. Select **Create a new instance for environment (EC2)**
1. Select **t2.micro**
1. Leave the Cost-saving setting at the *After 30-minute (default)*
1. Select **Next step**
1. Review best practices and select **Create environment**
1. Once your Cloud environment has been launched, open a new terminal in Cloud9.

# Fork the aws-compliance-workshop GitHub repository (OPTIONAL)

1. If you don't have a GitHub account, create a free one by going to [GitHub Signup](https://github.com/signup/). Make a note of the userid you created (will refer to as `YOURGITHUBUSERID`)
1. [Login](https://github.com/login) to your GitHub account.
1. Go to the [aws-compliance-workshop](https://github.com/paulduvall/aws-compliance-workshop) GitHub repository.
1. Click the **Fork** button. A message will display "Where do you want to fork this to?".
1. Click on the button that displays Fork to `YOURGITHUBUSERID`.
1. The command for cloning the aws-compliance-workshop GitHub repository will look something like this -
`git clone https://github.com/YOURGITHUBUSERID/aws-compliance-workshop.git`
1. After cloning the repo locally, you can change your directory: `cd aws-compliance-workshop`

# Create an OAuth token in GitHub (OPTIONAL)

To integrate with GitHub, AWS CodePipeline uses OAuth tokens. Go to [GitHub's Token Settings](https://github.com/settings/tokens) to generate your token and ensure you enable the following two scopes:.

* **admin:repo_hook**, which is used to detect when you have committed and pushed changes to the repository
* **repo**, which is used to read and pull artifacts from public and private repositories into a pipeline


# Save username and password of git credentials locally

To save your Git username and password (i.e. your [token](#create-an-oauth-token-in-github)) in Cloud9, run the following commands:

```
git config credential.helper store
git push https://github.com/YOURGITHUBUSERID/aws-compliance-workshop.git
Username: <type your username>
Password: <type your password>
```

# Install and Configure Python on Cloud9

```
sudo yum -y update
python --version
sudo yum install python36
python3 --version
curl -O https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py --user
cd ~/environment
vim .bash_profile
export PATH=~/.local/bin:$PATH
source ~/environment/.bash_profile
```

For more information, see 
[Install Python, pip on Cloud9](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-linux.html) and [sample Python install](https://docs.aws.amazon.com/cloud9/latest/user-guide/sample-python.html#sample-python-install)

# Create AWS CodeCommit repository

1. Create a new [CodeCommit](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repository/create?region=us-east-1) repository called `codecommit-demo`
2. Type the following from your AWS Cloud9 terminal:
```
git config --global credential.helper '!aws codecommit credential-helper $@'
git config --global credential.UseHttpPath true
git config --global user.name "Your Name"
git config --global user.email you@example.com
```

## Generate HTTPS Git credentials for AWS CodeCommit

1. Go to the [IAM Console](https://console.aws.amazon.com/iam/home?region=us-east-1#/users)
2. Select the *username* for your IAM user
3. Click on the **Security credentials** tab and scroll down to **HTTPS Git credentials for AWS CodeCommit** and click the **Generate** button.
4. Download the credentials and store them in a secure location

### Git clone test

```
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/codecommit-demo
```

If you are prompted to enter your username and password, use the ones you downloaded when generating your HTTPS Git credentials.


# AWS Resource Naming

From your AWS Cloud9 terminal, enter the following command:
```
aws secretsmanager get-random-password --exclude-uppercase --exclude-punctuation --exclude-numbers --password-length 4 --output text
```

1. We'll refer to these 4 lowercase alphanumeric characters as the **random-4char-string** in this exercise.
1. For this course, when naming S3 buckets and other unique AWS resources, use the following pattern:
`ccoa-random-4char-string` with the 4 characters you generated in the above command (where `ccoa` stands for "Continuous Compliance on AWS").

For example: `ccoa-n8hc`

## Create an S3 Bucket

Create a globally-unique S3 bucket based on [AWS Resource Naming](#aws-resource-naming)

```
aws s3 mb s3://ccoa-$(aws sts get-caller-identity --output text --query 'Account') --region $(aws configure get region --output text)
```

Take note of this bucket name as you'll be using it throughout the course. We'll refer to this bucket as `mybucket` elsewhere. 

## Create a working area in Cloud9

For the examples in this course, you'll create a working folder by typing these commands in Cloud9:
```
sudo rm -rf ~/environment/ccoa
mkdir ~/environment/ccoa
```

All of the lessons assume that you've created this directory.


# Cleanup

Throughout the lessons, you may be instructed to or wish to terminate AWS resources that are no longer in use. This section provides examples of deleting, terminating, and cleaning up these resources. 

From your AWS Cloud9 terminal, type (replacing [mybucket](#create-an-s3-bucket) with the bucket generated in S3 by CodePipeline):

```
aws s3 ls
aws configure get region --output text
aws configservice describe-configuration-recorders --region REGIONCODE
aws configservice delete-configuration-recorder --configuration-recorder-name CONFIGRECORDERNAME --region REGIONCODE
aws configservice describe-delivery-channels --region REGIONCODE
aws configservice delete-delivery-channel --delivery-channel-name DELIVERYCHANNELNAME --region REGIONCODE
aws s3 rb s3://ccoa-cloudtrail-$(aws sts get-caller-identity --output text --query 'Account') --force --region REGIONCODE
aws s3 rb s3://ccoa-awsconfig-ccoa-config-cloudtrail-$(aws sts get-caller-identity --output text --query 'Account') --force --region REGIONCODE
aws cloudformation delete-stack --stack-name ccoa-config-cloudtrail --region us-east-2 --region REGIONCODE
aws s3 rb s3://ccoa-s3-write-violation-$(aws sts get-caller-identity --output text --query 'Account') --region REGIONCODE
aws iam delete-policy --policy-arn arn:aws:iam::$(aws sts get-caller-identity --output text --query 'Account'):policy/ccoa-s3-write-policy --region REGIONCODE
aws lambda delete-function --function-name "ccoa-s3-write-remediation" --region REGIONCODE
aws configservice delete-config-rule --config-rule-name ccoa-s3-write-rule --region REGIONCODE
aws events list-targets-by-rule --rule "ccoa-s3-write-cwe" --region REGIONCODE
aws events remove-targets --rule "ccoa-s3-write-cwe" --ids "TARGETIDSFROMABOVE" --region REGIONCODE
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE --region REGIONCODE
aws cloudformation delete-stack --stack-name cfn-example --region REGIONCODE
aws cloudformation delete-stack --stack-name config-recorder-stack --region REGIONCODE
```

# NOTE
The examples assume you're using `us-east-1` in order to provide examples with links. You can adapt the examples and the links as they'll work in most regions where the AWS services are available. 
