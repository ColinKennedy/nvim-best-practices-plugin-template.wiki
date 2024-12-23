Google has this nice release aggregation tool called [release please](https://github.com/googleapis/release-please). The jist is

1. You merge a PR to master
2. `release please` creates a pull request with all merges into `main`
3. once this pull request merges into `main`, a GitHub release is automatically created

`release please` handles generating a `CHANGELOG.md` file, picks a new major / minor / patch version based on your commit messages, and other niceties.


## Who This Workflow Is For
People who tend to merge to `main` often but do not necessarily always want a GitHub release


## Who This Workflow Is Not For
People who always create a release for each merge into `main` - since release-please is mostly an aggregator, you might still appreciate the automated `CHANGELOG.md` and other things but in this case `release please` does double all of your PRs and creates extra git merge commits that may not be worth the hastle.