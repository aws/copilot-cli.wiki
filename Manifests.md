The ECS CLI manifest describes the application’s infrastructure as code. It is a file generated from `ecs-preview init` or `ecs-preview app init` that AWS CloudFormation can understand. Unlike raw CloudFormation templates, the manifest describes the _architecture_ of the application and not the individual resources in its infrastructure.

Manifest files are stored under the `ecs-project/{app name}` directory.

## Load Balanced Web App
List of all available properties for a `'Load Balanced Web App'` manifest.
```yaml
# Your application name will be used in naming your resources like log groups, services, etc.
name: api
# The "architecture" of the application you're running.
type: Load Balanced Web App

image:
  # Path to your application's Dockerfile.
  build: api/Dockerfile
  # Port exposed through your container to route traffic to it.
  port: 80

http:
  # Requests to this path will be forwarded to your service. lb-url.com/api/* will be forwarded
  # to your service.
  path: 'api'
  # The path the LoadBalancer will call to make sure your app is healthy. The default is "/"
  # healthcheck: "/"

# Number of CPU units for the task.
cpu: 256
# Amount of memory in MiB used by the task.
memory: 512
# Number of tasks that should be running in your service.
count: 1

variables:                    # Optional. Pass environment variables as key value pairs.
  LOG_LEVEL: info

secrets:                      # Optional. Pass secrets from AWS Systems Manager (SSM) Parameter Store.
  GITHUB_TOKEN: GITHUB_TOKEN  # The key is the name of the environment variable, the value is the name of the SSM parameter.


# Optional. You can override any of the values defined above by environment.
environments:
  test:
    count: 2               # Number of tasks to run for the "test" environment.
```
