# Lesson 1.4

*Objective: Learn how to use the AWS CodePipeline Console*

Review and ensure you've setup your [development environment](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites) before going through the steps below.

## Create a new S3 bucket

1. Create a new Amazon S3 bucket by following these [instructions](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#aws-resource-naming)

## Clone CodeCommit Repository

1. If you haven't done so already, [create a CodeCommit repo](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#create-aws-codecommit-repository)
2. Clone the CodeCommit repo: 
```
cd ~/environment
git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/codecommit-demo
```
3. Change directory to your local CodeCommit repo: `cd codecommit-demo`
4. Download sample files zip:

```
cd codecommit-demo
wget https://s3.amazonaws.com/paulduvall.io/ccoa-workshop/ccoa-lesson1-examples.zip
```

5. Unzip zip file and remove it
```
unzip ccoa-lesson1-examples.zip
sudo rm -rf ccoa-lesson1-examples.zip .DS_Store 
```
6. Add and commit files to your CodeCommit repo
```
git add .
git commit -am "initial commit of lesson1 files"
git push
```

## Create a deployment pipeline using AWS CodePipeline

1. Go to the [CodePipeline console](https://us-east-1.console.aws.amazon.com/codesuite/codepipeline/pipelines?region=us-east-1)
1. Click **Create pipeline**
1. Enter a **Pipeline name** 
1. Keep the *Allow AWS CodePipeline to create a service role so it can be used with this new pipeline* checkbox selected
1. Click **Next**
1. Choose **CodeCommit** as the *Source provider*
1. Choose **codecommit-demo** as the *Repository name* (based on [Create AWS CodeCommit repository
](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/Course-Prerequisites#create-aws-codecommit-repository))
1. Choose **master** as the *Branch name*
1. Under *Change detection options*, leave **Amazon CloudWatch Events (recommended)** selected 
1. Click **Next**
1. Click **Skip build stage**
1. Choose **Amazon S3**
1. Enter a *BucketName* based on the S3 bucket you created previously in this lesson (e.g. `ccoa-random-4char-string`)
1. Choose an *ObjectKey* (e.g. `my-deployment.zip`)

![CodePipeline Console](https://github.com/PaulDuvall/aws-compliance-workshop/wiki/img/automate/automate-codepipeline-console.png)

## Modify the Pipeline
1. *Select* the pipeline you just created
2. *Edit* the pipeline
3. **Edit** a *Stage*
4. **Add** a new *Stage*
5. *Add* a new **Action**
6. **Edit** an *Action*
6. *Disable* a **Transition**
7. *Enable* a **Transition**
8. *View* a **Revision**
9. *View* **History**
10. **Release Change**

# Edit a pipeline

To edit a pipeline, follow the instructions below.

From the AWS CodePipeline console, select the pipeline you previously created:

* Select **Edit**
* Add a new **Stage**
* Add an **Action**
* **Delete** an **Action**
* **Edit** an **Action**

# Delete a Pipeline

To delete a pipeline, follow the instructions below.

From the AWS CodePipeline console, select the pipeline you previously created:

* Select **Edit**
* Select **Delete**
* Type in the _name of the pipeline_ to confirm deletion and select **Delete**


## Resources

* [Tutorial: Create a Pipeline That Uses Amazon S3 as a Deployment Provider
](https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-s3deploy.html)