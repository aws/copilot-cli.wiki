## What's an additional AWS resource?

Additional AWS resources, referred as "addons" in the CLI, is any additional AWS service that an [application manifest](https://github.com/aws/amazon-ecs-cli-v2/wiki/Manifests) does not integrate by default. For example, an addon can be a DynamoDB table or S3 bucket that your application needs to write to.

## How to create an addon?

Let's say you have an application named `webhook` in your workspace:
```bash
.
└── ecs-project
    └── webhook
        └── manifest.yml
```
And you want to add a DynamoDB table to `webhook`. Then under the `webhook/` directory, create a new `addons/` directory with the following files: `params.yml`, `{resourceName}.yml`, `policy.yml`, and `outputs.yml`.
```bash
.
└── ecs-project
    └── webhook
        ├── addons
        │   ├── mytable.yml
        │   ├── outputs.yml
        │   ├── params.yml
        │   └── policy.yml
        └── manifest.yml
```
These files each represent an AWS CloudFormation (CFN) [template section](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html). 
When your application gets deployed, the CLI merges all these files into a single AWS CloudFormation template and creates a nested stack under your application stack.

#### `params.yml`
This file corresponds to the [Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html) section of a CFN template. These are the "variables" that are passed down from the CLI to your nested stack so that you use these values while creating your addon.  
The `params.yml` file always has to be:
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

#### `{resourceName}.yml`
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

#### `policy.yml`
This file holds a [AWS IAM ManagedPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iam-managedpolicy.html) with the permissions needed to access the addon you are creating. For example, for the `MyTable` resource above you can write:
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

#### `outputs.yml`
Finally, you need to specify an `outputs.yml` file to export any field from the addons stack to the parent application stack. This file corresponds to the [Outputs](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) section of a CFN template. For example:
```yaml
AdditionalResourcesPolicyArn:
  Description: ARN of the policy to access additional resources from.
  Value: !Ref AdditionalResourcesPolicy
MyTableName:
  Description: The name of the DynamoDB table for this application.
  Value: !Ref MyTable
```

## How can my ECS service make requests to the addon?

## How can my ECS service have permissions to the addon?

## ❇️ We're going to make this easier!