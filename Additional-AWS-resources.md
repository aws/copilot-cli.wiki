## What's an additional AWS resource?

Additional AWS resources, referred as "addons" in the CLI, is any additional AWS service that an [application manifest](https://github.com/aws/amazon-ecs-cli-v2/wiki/Manifests) does not integrate by default. For example, an addon can be a DynamoDB table or S3 bucket that your application needs to write to.

## How to create an addon?

Let's say you have an application named "webhook" in your workspace:
```bash
.
└── ecs-project
    └── webhook
        └── manifest.yml
```