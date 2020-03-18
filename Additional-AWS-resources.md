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
When you run application gets deployed, the CLI merges all these files into a single AWS CloudFormation template and creates a nested stack under your application stack.

#### `params.yml`
This file corresponds to the [Parameters](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html) section of a CFN template. These are the "variables" that are passed down from the CLI to your nested stack so that you can write use these values while creating your addon.  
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