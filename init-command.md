```bash
$ ecs-preview init
```

## What does it do? 
`ecs-preview init` is your starting point if you want to deploy your container app on ECS. Run it within a directory with your Dockerfile, and `init` will ask you questions about your application so we can get it up and running quickly. 

After you answer all the questions, `ecs-preview init` will set up an ECR repository for you and ask you if you'd like to deploy. If you opt to deploy, it'll create a new `test` environment (complete with a networking stack and roles), build your Dockerfile, push it to Amazon ECR, and deploy your app. 

If you have an existing project, and want to add another application to that project, you can run `ecs-preview init` - and you'll be prompted to select an existing project to add your app to. 

## What are the flags?

Like all commands in the ECS CLI v2, if you don't provide required flags, we'll prompt you for all the information we need to get you going. You can skip the prompts by providing information via flags:

```sh
  -a, --app string          Name of the application.
  -t, --app-type string     Type of application to create.
      --deploy              Deploy your application to a "test" environment.
  -d, --dockerfile string   Path to the Dockerfile.
  -h, --help                help for init
      --port uint16         Optional. The port on which your Dockerfile listens.
      --profile string      Name of the AWS profile to use for deploying. (default is "default")
  -p, --project string      Name of the project.
      --tag string          Optional. The application's image tag.
```

## What does it look like?
![Running ecs-cli init](https://raw.githubusercontent.com/kohidave/ecs-cliv2-demos/master/ecs-init.svg?sanitize=true)