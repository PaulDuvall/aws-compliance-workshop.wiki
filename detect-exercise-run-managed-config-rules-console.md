# Lesson 3.4

*Exercise: Run Managed Config Rules from the console*

![Managed Config Rules](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect/detect-managed-rules.png)

"AWS Config provides AWS managed rules, which are predefined, customizable rules that AWS Config uses to evaluate whether your AWS resources comply with common best practices. ... For example, you can define the rule's scope to constrain which resources trigger an evaluation for the rule, such as EC2 instances or volumes." [Source](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_use-managed-rules.html)

# Launch a Managed Config Rule

1. Launch the [AWS Config Console](https://console.aws.amazon.com/config)
2. Click **Rules**
3. Click **Add Rule**
4. Type **encrypted**
5. Select **encrypted-volumes**
6. Click **Save**
7. Go to the [AWS Config Dashboard](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and refresh the results


![Config Rules Encrypted Volumes](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect/detect-aws-config-rules-encrypt-volumes.png)

# Resources

* [List of AWS Config Managed Rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)

 
