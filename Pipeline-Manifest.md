List of all available properties for a Copilot pipeline manifest.
```yaml
# This YAML file defines the relationship and deployment ordering of your environments.

# The name of the pipeline
name: pipeline-sample-app-frontend

# The version of the schema used in this template
version: 1

# This section defines the source artifacts.
source:
  # The name of the provider that is used to store the source artifacts.
  provider: GitHub
  # Additional properties that further specifies the exact location
  # the artifacts should be sourced from. For example, the GitHub provider
  # has the following properties: repository, branch.
  properties:
    access_token_secret: github-token-sample-app
    branch: master
    repository: https://github.com/<user>/sample-app-frontend

# The deployment section defines the order the pipeline will deploy
# to your environments.
stages:
    - # The name of the environment to deploy to.
      name: test
      # Use test commands to validate your stage's deployment.
      test_commands:
        - make test
        - echo "woo! Tests passed"
    - # The name of the environment to deploy to.
      name: prod
      # Require a manual approval step before deployment.
      # requires_approval: true
```
* `name`: The name of your pipeline.
* `version`: The schema version for the template. There is only one version `1` supported at the moment.
* `source`: Configuration for how your pipeline is triggered.
  * `provider`: The name of your provider. Currently, only "GitHub" is supported.
  * `properties.access_token_secret`: The AWS Secrets Manager secret that holds the GitHub access token to trigger the pipeline.
  * `properties.branch`: The branch from your repository that the pipeline will be triggered from.
  * `properties.repository`: The URL to your repository.
* `stages`: Ordered list of environments that your pipeline will deploy to.
  * `name`: The name of the environment to deploy your services to.
  * `requires_approval`: Boolean to indicate whether to add a manual approval step before the deployment.
  * `test_commands`: List of commands to run integration or end-to-end tests after deployment.