# GitHub Workflows

All workflows are stored in `.github/workflows/`.

## Creation of a Release Branch

A release branch is any branch whose name matches the following regex:

```txt
[0-9]\.[0-9]\.[0-9]
```

When a branch with this naming convention is created, the
`update-version-files.yml` workflow is triggered. This workflow updates three
version references in three separate files to match the name of the new release
branch, then commits the changes to the new branch:

- `readme.md`
- `src/lib/version`
- `src/cli/setup.py`

Be sure to run `git pull` after this workflow completes to ensure your local
branch is in line with the remote branch.

## PR from Release Branch

When a PR is created from a release branch and targets `master`, the following
workflows are triggered:

- `lib-tests.yml`
- `cli-tests.yml`
- `test-release.yml`

The first two workflows automate the tests described in [testing
overview](https://github.com/jefflester/minitrino/wiki/CLI-and-Library-Tests).
The `test-release.yml` workflow creates a draft release and tag (`0.0.0`) with
the release branch as its target. This allows for the testing suite to have
access to an updated Minitrino library reflective of the current state of the
release branch.

## Merging a PR into `master`

Upon completion of the code tests and the merging of a feature branch PR into
`master`, the `release.yml` workflow is triggered. This workflow:

- Creates a release whose name matches the name of the PR branch (e.g. `3.0.0`)
- Publishes the release and marks it as `latest`
- Builds the CLI package and publishes it to PyPi
