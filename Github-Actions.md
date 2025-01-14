In Apr '23 we invented the use of GitHub Actions to increase the quality of the SFTI repos.  

The follow tasks are implemented so far. GitHub Actions are triggered when a Pull Request is created or in addition it can be started manually. To do so, switch to the desired Repo and click on the Actions button on the menu at the top. On the left menu select the pipeline that should be started. If the pipeline is configured to run manually, a _Run workflow_ button appears, select target branch and adjust parameters and start the workflow with _Run workflow_. Detailed results can be inspected in the specific workflow run. 

## Yaml Lint
We use `yamllint` as a linter for all yaml files in the Common API repos. The linter enforces to follow the [SFTI's Style Guides](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs). Please check the provided feedback from yamllint and fix all _Errors_ found.
 
All SFTI repos are using the same yamllint configuration to ensure uniform style of all APIs. The configuration file is stored at [`.github/.yamllint`](https://github.com/swissfintechinnovations/.github/blob/main/.github/.yamllint).


## OpenApi Lint
We use `redocly` as a linter for all openapi specification files in the Common API repos. The linter enforces to follow the [SFTI's Naming convertions](https://github.com/swissfintechinnovations/.github/wiki/Naming-Conventions). Please check the provided feedback from openAPI lint workflow and fix all _Errors_ found.
 
All SFTI repos are using the same redocly configuration to ensure uniform style of all APIs. The configuration file is stored at [`.github/redocly.yaml`](https://github.com/swissfintechinnovations/.github/blob/main/.github/redocly.yaml).

## Release Pipeline

To simplify the release process, releases are created with this pipeline. The operational description of the release process is the responsibility of each CA repo and is documented on a corresponding wiki page. The workflow file is stored under the path {{repo}}/.github/workflows/release.yaml and can be started manually with the appropriate parameter selection. A description of the parameters is provided.  

The pipeline and the content of the release body is preceded by a documentation of the planned release in the wiki of the corresponding repo. The structure of this documentation is defined in the [.github wiki](https://github.com/swissfintechinnovations/.github/wiki/Release-Roadmap-Template) and must be followed for the successful execution of the pipeline.

Note: only selected users can start this action successfully.

The release workflow is structured as in the following schema. 

![release-workflow](https://github.com/swissfintechinnovations/.github/assets/116151702/7a3b966c-78e9-4feb-bcf6-c9c97e4a0f20)
(Outdated, but action follows still similar workflow, see release.yaml file for further information.)

## Update License
There is a workflow to update the year in the license file every year. The workflow is triggered on the 1st of January by a cron job. 

## Overview
```
swissfintechinnovations/.github (6):
    - reusable-release-workflow.yaml: Release workflow
    - reusable-license-update-workflow.yaml: Update license workflow
    - reusable-lint-openapi-workflow.yaml: OpenAPI lint workflow
    - reusable-lint-yaml-workflow.yaml: Yaml lint workflow
    - reusable-swagger-validate-workflow.yaml: Swagger Validator
    - reusable-bundle-workflow.yaml: Bundle workflow
swissfintechinnovations/ca-payment (5):
    - license-update.yaml: SFTI Update License
    - lint-openapi.yaml: SFTI Lint Specifications: OpenAPI Compliance
    - lint-yaml.yaml: SFTI Lint Specifications: Yaml Compliance
    - release.yaml: SFTI Release
    - swagger-validator.yaml: SFTI Validate Swagger
swissfintechinnovations/ca-mortgage (5):
    - license-update.yaml: SFTI Update License
    - lint-openapi.yaml: SFTI Lint Specifications: OpenAPI Compliance
    - lint-yaml.yaml: SFTI Lint Specifications: Yaml Compliance
    - release.yaml: SFTI Release
    - swagger-validator.yaml: SFTI Validate Swagger
swissfintechinnovations/ca-card (6):
    - bundle-spec.yaml: SFTI Bundle API specification
    - license-update.yaml: SFTI Update License
    - lint-openapi.yaml: SFTI Lint Specifications: OpenAPI Compliance
    - lint-yaml.yaml: SFTI Lint Specifications: Yaml Compliance
    - pr.yaml: SFTI Lint PRs
    - release.yaml: SFTI Release
swissfintechinnovations/ca-wealth (5):
    - license-update.yaml: SFTI Update License
    - lint-openapi.yaml: SFTI Lint Specifications: OpenAPI Compliance
    - lint-yaml.yaml: SFTI Lint Specifications: Yaml Compliance
    - release.yaml: SFTI Release
    - swagger-validator.yaml: SFTI Validate Swagger
swissfintechinnovations/ca-pension (4):
    - license-update.yaml: SFTI Update License
    - lint-openapi.yaml: SFTI Lint Specifications: OpenAPI Compliance
    - lint-yaml.yaml: SFTI Lint Specifications: Yaml Compliance
    - release.yaml: SFTI Release
swissfintechinnovations/ca-shared (4):
    - license-update.yaml: SFTI Update License
    - lint-openapi.yaml: SFTI Lint Specifications: OpenAPI Compliance
    - lint-yaml.yaml: SFTI Lint Specifications: Yaml Compliance
    - release.yaml: SFTI Release
swissfintechinnovations/ca-security (1):
    - license-update.yaml: SFTI Update License
```
