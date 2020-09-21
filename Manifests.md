The AWS Copilot CLI manifests describe a service’s architecture as infrastructure-as-code. 

It is a file generated from `copilot init` or `copilot svc init` that gets converted to a AWS CloudFormation template. Unlike raw CloudFormation templates, the manifest allows you to focus on the most common settings for the _architecture_ of your service and not the individual resources.

Manifest files are stored under the `copilot/<your service name>/` directory.

* [Specification](https://github.com/aws/copilot-cli/wiki/Load-Balanced-Web-Service-Manifest) for load balanced web services.
* [Specification](https://github.com/aws/copilot-cli/wiki/Backend-Service-Manifest) for backend services.
* [Specification](Pipeline-Manifest) for pipelines.