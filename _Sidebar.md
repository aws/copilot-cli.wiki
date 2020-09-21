__Copilot CLI__
* [Installation](Installation)
* [Getting Started](Getting-Started)
* [Concepts](Concepts)
  * [Applications](Applications)
  * [Environments](Environments)
  * [Services](Services)
  * [Pipelines](Pipelines)
* [Credentials](Credentials)
* [Service Types](Service-Types)
* [Manifests](Manifests)
  * [Load Balanced Web Service](https://github.com/aws/copilot-cli/wiki/Load-Balanced-Web-Service-Manifest)
  * [Backend Service](https://github.com/aws/copilot-cli/wiki/Backend-Service-Manifest)

__Developing__
* [Environment Vars](https://github.com/aws/amazon-ecs-cli-v2/wiki/Developing-With-Environment-Variables)
* [Using Secrets](Developing-With-Secrets)
* [Service Discovery](Developing-With-Service-Discovery)
* [Additional AWS Resources](https://github.com/aws/amazon-ecs-cli-v2/wiki/Additional-AWS-Resources)
* [Sidecars](Sidecars)

__Commands__

* Getting Started 🌱
    * [`init`](init-command)
* Develop ✨
    * app
        * [`init`](app-init-command)
        * [`ls`](app-ls-command)
        * [`show`](app-show-command)
        * [`delete`](app-delete-command)
    * env
        * [`init`](env-init-command)
        * [`ls`](env-ls-command)
        * [`show`](env-show-command)
        * [`delete`](env-delete-command)
    * svc
        * [`init`](svc-init-command)
        * [`show`](svc-show-command)
        * [`ls`](svc-ls-command)
        * [`logs`](svc-logs-command)
        * [`status`](svc-status-command)
        * [`package`](svc-package-command)
        * [`deploy`](svc-deploy-command)
        * [`delete`](svc-delete-command)
    * task
        * [`run`](task-run-command)
* Release 🚀
    * pipeline
        * [`init`](pipeline-init-command)
        * [`update`](pipeline-update-command)
        * [`show`](pipeline-show-command)
        * [`status`](pipeline-status-command)
        * [`delete`](pipeline-delete-command)
    * [`deploy`](deploy-command)
* Addons 🧸
    * storage
        * [`init`](storage-init-command)
* Settings ⚙️
    * [`version`](version-command)
    * [`completion`](completion-command)