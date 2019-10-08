# Lesson 4.1

You can develop custom rules and add them to AWS Config. You associate each custom rule with an AWS Lambda function, which contains the logic that evaluates whether your AWS resources comply with the rule.

You associate this function with your rule, and the rule invokes the function either in response to configuration changes or periodically. The function then evaluates whether your resources comply with your rule, and sends its evaluation results to AWS Config. 

@TODO: Create a diagram for this approach

https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_develop-rules_getting-started.html