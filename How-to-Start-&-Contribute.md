This guide gives you a pragmatic and short path to contributing to SFTI Common API repositories. It summarizes how to engage, where to make changes, how reviews and GitHub Actions work, and the quality standards SFTI sets.

> **Contribution How-To**
> 1. Read the repo's `CONTRIBUTING.md`
> 2. Open a dedicated issue describing the change request
> 3. Participate in the next stream meeting, present your issue and have the proposed change request approved by the community
> 4. Create new branch and implement changes only in `src/*.yaml` files
> 5. Create PR and provide a description summarizing the changes
> 6. Review changes in bundled spec (use diff view) and fix any failing checks
> 7. Review and approval of the PR by the community; merge by the SFTI maintainers / stream leads 

## Engage with the Community
- Start with the repo's `CONTRIBUTING.md`. Each API repo defines contribution expectations and the preferred channels for issues, enhancements, and discussions. Read also for first-time contribution.
- Open an issue for feature requests or comments. Use the repository's issue sections and the provided templates to request changes or new features. We kindly ask you to view existing (and closed) issues to avoid duplicates.
- Use the GitHub Wiki for API related information. The organization's shared wiki ([SFTI wiki](https://github.com/swissfintechinnovations/.github/wiki)) covers organizational topics like architecture principles, versioning, naming, release management, and more.

## Using the API Specifications
- Root-level YAML files (named `<stream>API.yaml`) are the working group's main results. They are the community-approved, bundled OpenAPI specifications meant for implementing party to consume. 
- The main branch reflects current development state. The implementing parties are encouraged to implement only official SFTI releases and not intermediate specifications from the current main branch. Use the repository's Releases tab (on the right handside of the repository) as your implementation baseline. 
- If you're interested in upcoming changes track main branch, review the issues and participate stream meetings. Refer to the `CONTRIBUTING.md`, if you want to join the stream meetings. 

## Implementing Features for an API Specification

> [!IMPORTANT]
> Changes may only be made in the `src/` folder; all other changes will be automatically overwritten.

- All changes are proposed via Pull Request (PR) and must be documented to a dedicated Issue that is discussed with the stream community before changes are implemented.
- Edit only the unbundled source files in the `src/` folder. The root YAML specification file is automatically generated from the split sources. All direct edits to these files will be dismissed by the bundling process. Keep all schema/paths/components changes in `src/*.yaml`. 
- Integrate changes on a dedicated branch.
- Changes may only be implemented directly in the SFTI repository via a dedicated branch that implements only a change as described in the issue (see [SFTI branching strategy](https://github.com/swissfintechinnovations/.github/wiki/SFTI-Branching-Strategy) for more info). To integrate changes to the main specification open a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). In your PR description, summarize all applied changes and the API impact.
- Pull requests from your personal or forked repositories cannot be accepted, as our automations cannot be rolled out there. If a contributor does not have the appropriate write permissions in a repository, we kindly refer you to `contributing.md`, where the process for obtaining the permissions is described.

## Reviews & Automated Compliance (GitHub Actions)
- Community reviews and automated checks enforce quality and consistency in all SFTI common API specifications. PRs are manually reviewed by designated maintainers and involved parties. The whole SFTI stream community approves changes before PRs are merged into the protected branches (main or release branches). 
- Organization-wide CI enforces [OpenAPI Specification](https://swagger.io/resources/open-api/) and SFTI compliance. All PRs run SFTI workflows automatically (see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions) for more info). GitHub Actions automatically bundles the API specification, once a Pull Request (or Pull Request Draft) is opened. After the bundling process, further syntactic and semantic tests will be executed, namely YAML linting, OpenAPI linting (Redocly), and Swagger validation. Only PRs that pass all checks can be merged into protected branches. 
- If any check fails, please consult the corresponding GitHub Action details to identify the issue. We highly encourage you to push fixes to your branch until all checks are passed. The required rules and checks are documented in the wiki (see [Naming Conventions](https://github.com/swissfintechinnovations/.github/wiki/Naming-Conventions) and [Style Guide](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs)). Further information about the SFTI GitHub action can be found [here](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).
> [!TIP]
> Github actions are not only triggered automatically by PR, but can also be started manually. To do this, go to the “Actions” section in the repo and select the appropriate workflow. Under “Run Workflow” select your branch (not the default `main` branch) and use the run workflow button to start the action. After a few moments, the run should appear, or refresh your browser. The following actions can be used manually:
> - `SFTI Bundle API specification`: bundles the API spec from the src/ folder into a final API spec
> - `SFTI Lint Specifications: OpenAPI Compliance`: checks the API specs for style guides and OAS requirements
> - `SFTI Lint Specifications: Yaml Compliance`: checks the API specs for compliance with th

## SFTI GitHub Infrastructure
- **Do not modify files in the `.github/` folder.** Reusable workflows and (linting) rules are centrally maintained in SFTI's [.github](https://github.com/swissfintechinnovations/.github/tree/main/.github) repository. Stream repos include GitHub Action wrappers and must not edited.


## Code of Conduct
The SFTI common API community is committed to professional collaboration. SFTI's Principles of Cooperation set expectations for respectful, outcome-oriented collaboration across working groups and contributors. [GitHub](https://github.com/swissfintechinnovations/.github/wiki/Principles-of-Cooperation)

> **Licensing.** API specifications are typically Apache-2.0 licensed, respect deviating licensing especially for our GitHub Wikis. Check the repo’s `LICENSE` file as well as [SFTI's license approach](https://github.com/swissfintechinnovations/.github/wiki/License). 


### Important Links
- [SFTI Wiki](https://github.com/swissfintechinnovations/.github/wiki)
- [Style Guide](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs)
- [Naming Conventions](https://github.com/swissfintechinnovations/.github/wiki/Naming-Conventions)
- [Principles of Cooperation](https://github.com/swissfintechinnovations/.github/wiki/Principles-of-Cooperation)
