# liken-sh/.github

This repository contains the [organization profile](profile/README.md)
and the Terraform configuration for active repositories in `liken-sh`.
It excludes forks and archived repositories.

[`repositories.yaml`](repositories.yaml) lists the repositories and
their exceptions to the following defaults.

- Pull requests merge by squash, titled and described by the pull request,
  or by rebase, and never with a merge commit.  A merged branch is deleted.
- A workflow's `GITHUB_TOKEN` only reads unless the workflow asks for
  more, and no workflow approves a pull request.  A pull request from a
  fork by someone who has never contributed waits for approval before its
  workflows run.
- main keeps a linear history that no one force-pushes or deletes.  A
  repository in the `pr` tier also takes changes only through a pull
  request whose `All checks passed` job succeeded.
- Only the repository's admins create, move, or delete a tag.
- One of the organization's code security configurations covers each
  repository: "GitHub recommended", or "Github recommended with custom
  code scanning" for a repository that runs CodeQL from a workflow of its
  own.  The configurations themselves are edited in the organization's
  settings.

Each repository has rulesets of its own, which follow its `tier` and
`extra_checks`.  A private repository's rulesets and auto-merge need
GitHub's Team plan, and an apply fails without it.

## Set by hand

GitHub has no API for the organization's personal access token policy,
so Terraform cannot hold it and the daily plan cannot report a change to
it.  Under Settings, Personal access tokens, Fine-grained tokens, the
maximum lifetime is 90 days.  GitHub refuses a member's token that lasts
longer, and a token with no expiration, when it reaches the
organization.  No workflow here uses a personal access token (see CI),
so the policy only limits a token that someone makes later.

## Applying

The state is in a Linode Object Storage bucket (see `backend.tf`).

```
export AWS_ACCESS_KEY_ID=…      # the bucket's access key ID
export AWS_SECRET_ACCESS_KEY=…  # and its secret
export GITHUB_TOKEN=…           # a token with the App's access (see CI)
terraform plan
terraform apply
GH_TOKEN=$GITHUB_TOKEN ./code-security.sh          # report each repository with no configuration
GH_TOKEN=$GITHUB_TOKEN ./code-security.sh --apply  # and attach one
GH_TOKEN=$GITHUB_TOKEN ./actions.sh                # report where forks' pull requests run without approval
GH_TOKEN=$GITHUB_TOKEN ./actions.sh --apply        # and require it
```

A new entry in `repositories.yaml` creates its repository.  An entry for
a repository that already exists adopts it by import, and the plan fails
when GitHub has a repository that the file does not list.  Terraform
archives rather than deletes a repository dropped from the list.

## CI

On a pull request, CI runs `terraform plan` and posts the plan as a
comment on the pull request, which each run updates, so reviewers can
see which settings would change. On a push to `main`, CI applies the
plan, assigns missing security configurations, and enables approval
for pull requests from forks where necessary.

The daily check fails if Terraform or either script finds a change
to make. This catches manual changes and unlisted repositories.
The run also fails if the GitHub App can no longer authenticate.

The organization owns the `liken-sh-settings` GitHub App and has
installed it on every repository. The app has read and write access
to Administration for the organization and its repositories, plus
read access to repository Contents.

Each workflow run requests a one-hour token using the client ID in
`SETTINGS_APP_CLIENT_ID` and the private key in the
`SETTINGS_APP_PRIVATE_KEY` secret. The key doesn't expire. To rotate
it, generate another key on the app's page, update the secret, then
delete the original key. The `STATE_ACCESS_KEY_ID` and
`STATE_SECRET_ACCESS_KEY` secrets provide access to the state bucket.
