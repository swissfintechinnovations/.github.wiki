In Apr '23 we invented the use of GitHub Actions to increase the quality of the SFTI repos. The follow tasks are implemented so far. (For now GitHub Actions are only triggered when a Pull Request is created)

## Yaml Lint
We use `yamllint` as a linter for all yaml files in the Common API repos. The linter enforces to follow the [SFTI's Style Guides](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs). Please check the provided feedback from yamllint and fix all _Errors_ found.
 
All SFTI repos are using the same yamllint configuration to ensure uniform style of all APIs. The configuration file is stored at `.github/workflows/.yamllint`.