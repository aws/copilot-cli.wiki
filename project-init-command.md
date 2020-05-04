```bash
$ ecs-preview project init [name]
```

## What does it do?
`ecs-preview project init` creates a new [CLI project](https://github.com/aws/amazon-ecs-cli-v2/wiki/Infrastructure#project) within the directory that will contain your application(s).

After you answer the questions, the CLI creates AWS Identity and Access Management roles to manage the [release infrastructure](https://github.com/aws/amazon-ecs-cli-v2/wiki/Infrastructure#release-infrastructure) for your applications. You'll also see a new sub-directory created under your working directory: `ecs-project/`. The `ecs-project` directory will hold the manifest files and additional infrastructure for your applications.

Typically, you don't need to run `project init` (`init` does all the same work) unless you want to use a custom domain name. 
## What are the flags?
Like all commands in the ECS CLI v2, if you don't provide required flags, we'll prompt you for all the information we need to get you going. You can skip the prompts by providing information via flags:
```bash
      --domain string                  Optional. Your existing custom domain name.
  -h, --help                           help for init
      --resource-tags stringToString   Optional. Labels with a key and value separated with commas.
                                       Allows you to categorize resources. (default [])
```
The `--domain` flag allows you to specify a domain name registered with Amazon Route 53 in your project's account. This will allow all the application's in your project to share the same domain name. You'll be able to access your applications at: [https://{appName}.{envName}.{projectName}.{domain}](https://{appName}.{envName}.{projectName}.{domain})

The `--resource-tags` flags allows you to add your custom [tags](https://docs.aws.amazon.com/general/latest/gr/aws_tagging.html) to all the resources in your project.
For example: `$ ecs-preview project init --resource-tags department=MyDept,team=MyTeam`
## What does it look like?

![ecs-preview project init](https://raw.githubusercontent.com/kohidave/ecs-cliv2-demos/master/project-init.svg?sanitize=true)