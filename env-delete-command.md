```bash
$ ecs-preview env delete
```

### What does it do?
`ecs-preview env delete` deletes an environment from your project. If there are running applications in your environment, you first need to run [`ecs-preview app delete`](https://github.com/aws/amazon-ecs-cli-v2/wiki/app-delete-command).

After you answer the questions, you should see the AWS CloudFormation stack for your environment gone.

### What are the flags?
```
  -h, --help             help for delete
  -n, --name string      Name of the environment.
      --profile string   Name of the profile.
      --yes              Skips confirmation prompt.
```

### What does it look like?