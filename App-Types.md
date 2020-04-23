The CLI provides various well-architected application architectures for you to quickly go live!

## Load Balanced Web App
An internet-facing application that's behind a load balancer, orchestrated by Amazon ECS on AWS Fargate.

#### Why
* **Public**. Any application that needs to accept traffic from the public internet to perform an operation.

#### Common use-cases
* **Website**. Rendering a server-side website.
* **Public API**. A "front-end" API app that fans-out to other backend applications.

#### Architecture
![lb-web-app](https://user-images.githubusercontent.com/879348/69385723-20d8af80-0c75-11ea-9521-ddd361a0cf64.png)

## Backend App

An application that's not reachable from the internet, but can be reached with [service discovery](https://github.com/aws/amazon-ecs-cli-v2/wiki/Developing-With-Service-Discovery) from your other applications.

#### Why
* **Privacy**. If your applications are always accessible publicly, then you need to duplicate your authentication and authorization mechanisms across apps. 
  You can remove this duplication by keeping your apps private and moving the auth mechanisms into a single “frontend” load balanced web app that forwards requests to your backend apps.
* **Encapsulation**. If you need to migrate an application to a new major version, then a backend application will allow you to seamless migrate traffic traffic from your "frontend" app to the new version.

#### Common use-cases
* **APIs**. Any internal API service.

#### Architecture
![Screen Shot 2020-04-06 at 4 44 19 PM](https://user-images.githubusercontent.com/879348/78615432-5f3ac980-7826-11ea-9c03-ff0e6866152c.png)