The CLI provides various well-architected application architectures for you to quickly go live!

### Load Balanced Web App
An internet-facing application that's behind a load balancer, orchestrated by Amazon ECS on AWS Fargate.

#### Why

#### Common use-cases

#### Architecture
![lb-web-app](https://user-images.githubusercontent.com/879348/69385723-20d8af80-0c75-11ea-9521-ddd361a0cf64.png)

### Backend App

An application that's not reachable from the internet, but can be reached with [service discovery](https://github.com/aws/amazon-ecs-cli-v2/wiki/Developing-With-Service-Discovery) from your other applications.

#### Why

#### Common use-cases

#### Architecture