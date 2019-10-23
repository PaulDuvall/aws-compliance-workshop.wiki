# Lesson 5.2

*Objective: Run an AWS Config Rule auto remediation routine*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before launching the stack below.

# Autoremediate from the AWS Console

## Create a Config Rule for eip-attached
1. Go to the AWS [Config](https://console.aws.amazon.com/config/) console
2. Click the **Add Rule** button
3. Type `eip` in the textbox and select **eip-attached** from the managed Config Rules
4. In the **Remediation action** drop down, select `AWS-ReleaseElasticIP`
5. Choose **Yes** for **Auto remediation**


## Create unattached Elastic IP Addresses
1. Go to the [Elastic IPs](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Addresses:sort=PublicIp) within the EC2 console.
2. Click **Allocate new address** (and create a few of theses)
3. Choose from the **Amazon pool** and click **Allocate**

# View AWS Config Rules Dashboard