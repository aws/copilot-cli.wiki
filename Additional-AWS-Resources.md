## What's an additional AWS resource?

Additional AWS resources, referred as "addons" in the CLI, are any additional AWS services that an [application manifest](https://github.com/aws/amazon-ecs-cli-v2/wiki/Manifests) does not integrate by default. For example, an addon can be a DynamoDB table or S3 bucket that your application needs to write to.

## How to create an addon?

Let's say you have an application named `webhook` in your workspace:
```bash
.
└── ecs-project
    └── webhook
        └── manifest.yml
```
And you want to add a DynamoDB table to `webhook`. Then under the `webhook/` directory, create a new `addons/` directory with the following files: `params.yaml`, `{resourceName}.yaml`, `policy.yaml`, and `outputs.yaml`.
```bash
.
└── ecs-project
    └── webhook
        ├── addons
        │   ├── mytable.yaml
        │   ├── outputs.yaml
        │   ├── params.yaml
        │   └── policy.yaml
        └── manifest.yaml
```
These files each represent an AWS CloudFormation (CFN) [template section](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html). 
When your application gets deployed, the CLI merges all these files into a single AWS CloudFormation template and creates a nested stack under your application stack.

#### `params.yaml`
This file corresponds to the [Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html) section of a CFN template. These are the "variables" that are passed down from the CLI to your nested stack so that you use these values while creating your addon.  
The `params.yaml` file always has to be:
```yaml
Project:
  Type: String
  Description: Your project name.
Env:
  Type: String
  Description: The environment name your application is being deployed to.
App:
  Type: String
  Description: The name of the application being deployed.
```

#### `{resourceName}.yaml`
These files will contain the AWS resources you want to create, and corresponds to entries under the [Resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resources-section-structure.html) section of a CFN template. For example, for a DynamoDB table you could write:
```yaml
MyTable:
  Type: AWS::DynamoDB::Table
  Properties: 
    TableName: !Sub ${Project}-${Env}-${App}-mytable
    AttributeDefinitions: 
      - AttributeName: Name
        AttributeType: S
    KeySchema: 
      - AttributeName: Name
        KeyType: HASH
    ProvisionedThroughput: 
      ReadCapacityUnits: 5
      WriteCapacityUnits: 5
```
You can have resources in a single file or split them to multiple files.

#### `policy.yaml`
This file holds a [AWS IAM Managed Policy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iam-managedpolicy.html) with the permissions needed to access the addon you are creating. For example, for the `MyTable` resource above you can write:
```yaml
AdditionalResourcesPolicy:
  Type: AWS::IAM::ManagedPolicy
  Properties:
    PolicyDocument:
      Version: 2012-10-17
      Statement:
      - Effect: Allow
        Action:
        - "dynamodb:BatchGet*"
        - "dynamodb:DescribeStream"
        - "dynamodb:DescribeTable"
        - "dynamodb:Get*"
        - "dynamodb:Query"
        - "dynamodb:Scan"
        - "dynamodb:BatchWrite*"
        - "dynamodb:CreateTable"
        - "dynamodb:Delete*"
        - "dynamodb:Update*"
        - "dynamodb:PutItem"
        Resource: !Sub
        - "arn:aws:dynamodb:*:*:table/${Table}"
        - { Table: !Ref MyTable }
```
As shown [below](https://github.com/aws/amazon-ecs-cli-v2/wiki/Additional-AWS-Resources#how-can-my-ecs-service-have-permissions-to-the-addon), your ECS tasks will have the permissions that you write here.

We recommend following [Amazon IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) while defining AWS Managed Policies for the additional resources, including:
* [Grant least privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege) to the policies defined in your addons/ directory.
* [Use policy conditions for extra security](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#use-policy-conditions) to restrict your policies to access only the resources defined in your `addons/` directory. 

#### `outputs.yaml`
Finally, you need to specify an `outputs.yaml` file to export any field from the addons stack to the parent application stack. This file corresponds to the [Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) section of a CFN template. For example:
```yaml
AdditionalResourcesPolicyArn:
  Description: ARN of the policy to access additional resources from.
  Value: !Ref AdditionalResourcesPolicy
MyTableName:
  Description: The name of the DynamoDB table for this application.
  Value: !Ref MyTable
```

## How can my ECS service make requests to the addon?
The output values in your `outputs.yaml` file are passed as environment variables to your ECS task! Following the example above, the value `MyTableName` becomes accessible in your application as the `MY_TABLE_NAME` environment variable.

You can find out all the environment variables for your application by running [`ecs-preview app show`](app-show-command).

If the output value refers to a AWS SecretsManager secret, then you need to output the secret's ARN and the decrypted value will also show up in your application as an environment variable.

## How can my ECS service have permissions to the addon?
In your `outputs.yaml` file any output value that references an AWS IAM Managed Policy gets injected into your ECS Task Role. This way your task gets augmented with the permissions that you defined in `policy.yaml`. 

Following the example above, the output `AdditionalResourcesPolicyArn` refers to the `AdditionalResourcesPolicy` IAM Managed Policy so the CLI knows that it needs to give permissions to your ECS Task Role with the `AdditionalResourcesPolicy`. 

## ❇️ We're going to make this easier!
As you can tell, there are a lot of steps right now to add an addon to your application 😅 but we're planning to add commands to generate all these files for you!
For example, you'll be able to run `ecs-preview storage init` to be able to generate the files for an S3 bucket, or DynamoDB table, or Aurora Serverless DB. Stay tuned 😄!