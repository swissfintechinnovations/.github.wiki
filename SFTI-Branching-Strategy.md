This strategy describes the handling of branches in the SFTI GitHub repo and explains how branches should be merged. The aim is to keep a meaningful and readable history in the repos and to create a history that is as linear as possible in order to minimize merge conflicts.


## Stable Branch
All stable branches (i.e. the main branch and possibly other release branches) are protected in GitHub and changes cannot be integrated directly into the branch, but must be integrated into protected branches via pull requests (PR). Protected branches can be recognized in GitHub by the shield sign next to the branch name on the branch overview page.

## Feature Branch
In order to integrate changes into a stable branch, another branch must be opened on which the changes are first implemented. In most cases, the development process is not straightforward, as, for example, improvements are made in the review process, changes are incorporated, changes to the lint actions are required or other changes are made. As a result, branches are often subject to changes during the development phase and therefore the history grows with each change. In order to clean up these changes that are unimportant in the overall picture, these branches are squashed during merging and given a description that reflects the actual changes to the branch.

```mermaid
---
title: "Merge feature Branch: git squash"
---
%%{init: { 'theme': 'base' } }%%
gitGraph
    commit
    commit
    branch feature
    checkout main
    commit
    checkout feature
    commit id: "add feature"
    commit id: "typo"
    commit id: "fix lint issues"
    checkout main
    merge feature id: "squashed merge commit"
    commit
```
Note: The squashed merge commit contains all changes from the commits of _add feature_, _typo_ and _fix lint issues_.

## Release Branch
On the other hand, changes for the next major release are collected in release branches. This means that changes are integrated via feature branches that the release branch itself is protected. The release branch exists in parallel to the main branch until a major release in order to publish minor releases via the main branch while at the same time enabling work on a new major release. As the release branch already has a squashed history (through the feature branches), the release is integrated into the main branch with a rebase.

```mermaid
---
title: "Merge release Branch: git rebase"
---
%%{init: { 'theme': 'base' } }%%
gitGraph
    commit
    commit
    branch release-v1
    checkout main
    commit
    checkout release-v1
    commit id: "feature 1"
    commit id: "feature 2"
    commit id: "feature 3"
    checkout main
    merge release-v1 id: "feature 1'"
    commit id: "feature 2'"
    commit id: "feature 3'" tag: "v1.0.0"
    commit
```

---

Read more about github pull request merges at [GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) or the official git documentation for [merge](https://git-scm.com/docs/git-merge) and [rebase](https://git-scm.com/docs/git-rebase).