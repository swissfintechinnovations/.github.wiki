In Apr '23 we invented the use of GitHub Actions to increase the quality of the SFTI repos.  

The follow tasks are implemented so far. GitHub Actions are triggered when a Pull Request is created or in addition it can be started manually. To do so, switch to the desired Repo and click on the Actions button on the menu at the top. On the left menu select the pipeline that should be started. If the pipeline is configured to run manually, a _Run workflow_ button appears, select target branch and adjust parameters and start the workflow with _Run workflow_. Detailed results can be inspected in the specific workflow run. 

To ensure maintainability and consistency, SFTI repos make use of reusable workflows. All reusable workflows are stored in the [.github repo](https://github.com/swissfintechinnovations/.github/tree/main/.github/workflows) and implement the main features of the workflows. All stream repos contain a wrapper workflow that internally calls the reusable workflow. Stream repos should not implement workflows unless the functionality is specific to a stream. 


## Yaml Lint
> [!NOTE]
> If you encounter any issues with the yaml lint action or yamllint tool regarding errors found in the API Spec, you can find a description of the rules with further information and examples in the [official documentation](https://yamllint.readthedocs.io/en/stable/rules.html). If this does not resolve the issue, please contact the stream lead of the repository.

We use `yamllint` as a linter for all yaml files in the Common API repos. The linter enforces to follow the [SFTI's Style Guides](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs). Please check the provided feedback from yamllint and fix all _Errors_ found.
 
All SFTI repos are using the same yamllint configuration to ensure uniform style of all APIs. The configuration file is stored at [`.github/.yamllint`](https://github.com/swissfintechinnovations/.github/blob/main/.github/.yamllint).

The yamllint workflow uses the [yamllint v1.31.0](https://github.com/adrienverge/yamllint) open source tool.


## OpenAPI Lint
> [!NOTE]
> If you encounter any issues with the openapi lint action or redocly regarding errors found in the API Spec, you can find a description of the rules with further information and examples in the [official documentation](https://redocly.com/docs/cli/rules/built-in-rules). If this does not resolve the issue, please contact the stream lead of the repository.

We use `redocly` as a linter for all openapi specification files in the Common API repos. The linter enforces to follow the [SFTI's Naming convertions](https://github.com/swissfintechinnovations/.github/wiki/Naming-Conventions). Please check the provided feedback from openAPI lint workflow and fix all _Errors_ found.
 
All SFTI repos are using the same redocly configuration to ensure uniform style of all APIs. The configuration file is stored at [`.github/redocly.yaml`](https://github.com/swissfintechinnovations/.github/blob/main/.github/redocly.yaml).


## Bundle API Spec
This GitHub workflow automates the bundling of SFTI OpenAPI specification files using `redocly` ([Redocly CLI](https://redocly.com/docs/cli/commands/bundle)). It preprocesses API schema files by resolving nested $ref references before generating a single bundled API specification. This workflow can not run on protected branches (master) due to potential unexpected effects.

The definition of the workflow and the specification of the rules are controlled centrally via the .github repo. In the `.github/workflows/redocly.yaml` config file, which is located in each repo, you can individually control how and which API specs should be bundled (due to different requirements across the various streams).

The workflow is divided into to main steps: preprocessing, bundling and auto-formatting. During preprocessing, the workflow resolves nested $ref references in YAML files to inline schema definitions. It scans for references pointing to the common schema folder (i.e. `./generic/`) and replaces them with their actual contents. The preprocessed files (the file containing the $ref and the references file) are merged during the process. Duplicate keys will be overwritten, while keys of the file, which contains the $ref, will be preserved.

```yaml
# src/components/schemas/CardId.yaml
title: Card id
description: |
  Technical reference to a card (unique, constant in the lifecycle of a card
  even in case of replacements or renewals).
$ref: ./generic/Id.yaml

# src/components/schemas/generic/Id.yaml
title: Shared id
description: Unique identifier to referenece resources.
type: string
format: uuid
maxLength: 50
examples:
  - eb404f8d-656b-4e51-8872-88c42fa55536

# the merged file after preprocessing 
title: Card id
description: |
  Technical reference to a card (unique, constant in the lifecycle of a card
  even in case of replacements or renewals).
type: string
format: uuid
maxLength: 50
examples:
  - eb404f8d-656b-4e51-8872-88c42fa55536
```

Once preprocessing is complete, the workflow proceeds with bundling the OpenAPI specification. The redocly bundle command processes each specified YAML file and saves the bundled output in the repository root as defined in the redocly config file. 

Due to inconsistencies in the redocly tool, the generated files are auto-formatted after merging the API specs files. The API specs are sorted according to the [style guide](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs) and [naming conventions](https://github.com/swissfintechinnovations/.github/wiki/Naming-Conventions). This sorting is done using scripts from the `.github/autoformat/` folder of the .github repository:

`autoformat_spec.py`:  
- Sorting the root level elements of the OpenAPI spec according to naming conventions
- Sorting the component section according to naming conventions

`autoformat_parameter.py`:  
- Sorting parameter objects according to style guide

`autoformat_schema.py`:  
- Sorting the schema objects according to style guide
- Sorting the required list in schemas alphabetically
- Sorting properties required before optional objects  (alphabetically)

After the bundling process, only the bundled OpenAPI spec files (`*.yaml`) are committed to the repository, while changes in `src/` remain untouched to avoid unintended modifications.

It is important to ensure that all referenced YAML files exist before triggering the workflow. The workflow does not modify the original source files but processes and bundles them for consistency. If debugging is needed, logs can be checked for any warnings about missing references.


## PR workflow
The PR workflow is a combination of different workflows that are only triggered on pull requests. The workflow includes the following steps: 
- check bundle exit status and time to ensure properly bundled API specs
- run yaml-lint on `src/**` API files 
- run yaml-lint on bundled API files
- run openapi-lint on bundled API files  


## Release Pipeline
To simplify the release process, releases are created with this pipeline. The operational description of the release process is the responsibility of each CA repo and is documented on a corresponding wiki page. The workflow file is stored under the path `{{repo}}/.github/workflows/release.yaml` and can be started manually with the appropriate parameter selection. A description of the parameters is provided.  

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
