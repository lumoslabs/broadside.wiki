# Getting Started
Initial setup requires some background knowledge of how ECS operates. Refer to the [AWS documentation](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_GetStarted.html) if you are new to ECS.

## Terminology
- __task definition__: An ECS construct defining a single application's container configurations. See more information [here](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_defintions.html)
- __service__: An ECS construct that defines a group of running instances of a configured task definition. See more information [here](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html)
- __target__ or __deploy target__: An application can define multiple deploy targets which may specify different commands to run, a different scale, and different environment variables. Commonly, applications may have `staging` and `production` environments, as well as running a web server, background jobs, and other various tasks. For instance, if an application defines a `staging`/`production` environment along with a web server and background worker, the deploy targets will be:

  ```
  staging_web
  staging_worker
  production_web
  production_worker
  ```

- __family__: The application name plus the deploy target, i.e. `MYAPPNAME_MYDEPLOYTARGET`. When deploying a given target for your application, the family name is used to look up the corresponding task definition and service on ECS.

## Application Setup
1. Within your application directory, Create a `config/broadside.conf.rb` file.
1. Copy in the sample configuration listed here:

  ```ruby
  Broadside.configure do |config|
    config.application = 'your_application_name'
    config.docker_image = 'your_image'
    config.deploy.type = 'ecs'
    config.ecs.cluster = 'your_cluster'
    config.targets = {}
  end
  ```

1. Configure your deploy targets. We recommend using a name like RAILSENV\_APPLICATIONROLE, e.g. `staging_web`. Each target should follow the format listed [here](Configuration#deploytargets)
1. See more [configuration options](Configuration)

## ECS Setup

### **Broadside can now setup your `task_definition` and `service` via the `bootstrap` command**, provided you configured the `task_definition_config` and `service_config` in your target. 

You may alternatively choose to handle the setup steps using [terraform](https://www.terraform.io) or [aws cli](http://docs.aws.amazon.com/cli/latest/reference/ecs/index.html).  

But if you refuse to `bootstrap` (we really recommend it), here are the steps for the AWS GUI setup:

1. In the ECS console, create a task definition for your application. The name of that task definition must match the _family_, e.g. APPNAME\_DEPLOYTARGET
1. In the task definition, set up your containers:
  - The first container of the task definition must have the same name as the family, and must run the primary application.
  - Subsequent containers will be ignored by broadside.
  - Volumes, links, and compute resources will be ignored by broadside.
1. If running a web application, optionally create an elastic load balancer.
1. Create a service named after the family, within the cluster that you specified in the `broadside.conf.rb`. Set the initial scale to 0.
1. Note that your cluster needs to have enough compute resources to handle your application, otherwise you will be unable to deploy it.

## Deploy your application
1. Broadside uses the AWS API and thus requires permissions to perform deployments. Here is a suitable IAM policy:

  ```
  {
      "Version": "2012-10-17",
      "Statement": [
          {
              "Sid": "Stmt1466038215000",
              "Effect": "Allow",
              "Action": [
                  "ec2:DescribeInstances"
              ],
              "Resource": [
                  "*"
              ]
          },
          {
              "Sid": "Stmt1466039077000",
              "Effect": "Allow",
              "Action": [
                  "ecs:DeregisterTaskDefinition",
                  "ecs:DescribeClusters",
                  "ecs:DescribeContainerInstances",
                  "ecs:DescribeServices",
                  "ecs:DescribeTaskDefinition",
                  "ecs:DescribeTasks",
                  "ecs:ListClusters",
                  "ecs:ListContainerInstances",
                  "ecs:ListServices",
                  "ecs:ListTaskDefinitionFamilies",
                  "ecs:ListTaskDefinitions",
                  "ecs:ListTasks",
                  "ecs:Poll",
                  "ecs:RegisterTaskDefinition",
                  "ecs:RunTask",
                  "ecs:StartTask",
                  "ecs:StopTask",
                  "ecs:SubmitContainerStateChange",
                  "ecs:SubmitTaskStateChange"
              ],
              "Resource": [
                  "*"
              ]
          }
      ]
  }
  ```

1. Broadside expects AWS credentials to exist in dotfiles as expected for [aws cli](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html). Essentially, you will need the following file:

  __~/.aws/credentials__
  ```
  [default]
  aws_access_key_id=YOUR_ACCESS_KEY_ID
  aws_secret_access_key=YOUR_SECRET_ACCESS_KEY
  ```

1. You can now deploy your application:

  ```
  broadside deploy short -t $YOUR_TARGET --tag $YOUR_TAG
  ```

1. See more in the [command-line reference](CLI-reference).