# 4.1 Describe Custom Config Rules

You can develop custom rules and add them to AWS Config. You associate each custom rule with an AWS Lambda function that contains the logic that evaluates whether your AWS resources comply with the rule.

You associate this function with your rule, and the rule invokes the function either in response to configuration changes or periodically. The function then evaluates whether your resources comply with your rule and sends its evaluation results to AWS Config. 

# Custom Config Rule Workflow

![About Custom Config Rules](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/detect-more/detect-more-about-custom-rules.png)

# Launch a Custom Config Rule

1. Launch the [AWS Config Console](https://console.aws.amazon.com/config).
2. Click **Rules**.
3. Click **Add rule**.
4. Click **Add custom rule**.
5. Give the Config Rule name: `ccoa-custom-configrule`.
6. Click on **Create AWS Lambda function**.
7. Choose the `config-rule-change-triggered` blueprint.
8. Enter a function name: `ccoa-config-rule-function`.
9. Click **Create function**.
10. Copy the Lambda ARN and paste into **AWS Lambda function ARN*** in the Custom Config Rule.
11. Choose the **Periodic** trigger.
12. Click **Save**.
13. Go to the [AWS Config Dashboard](https://console.aws.amazon.com/config/home?region=us-east-1#/rules/view) and refresh the results to see the `ccoa-custom-configrule` rule.

# Resources
[Getting Started with Custom Rules for AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_develop-rules_getting-started.html)