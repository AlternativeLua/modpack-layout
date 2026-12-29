# Release flow

```mermaid
flowchart TD
    issue[Issue or feature] --> branch[Team: branch]
    issue --> fork[Everyone else: fork]
    branch --> pr1[Pull request and CI]
    fork --> pr2[Pull request and CI]
    pr2 --> review[Review]
    pr1 --> nightly[nightly]
    review --> nightly
    nightly --> ci{CI on nightly}
    ci -- passes --> master[master]
    ci -- fails --> issue
    master --> rc[Release candidate]
    rc --> trials{Trials}
    trials -- pass --> release[GitHub release]
    trials -- fail --> issue
```

## Merge into nightly

The team works on branches in this repository. Everyone else works from a fork, as described in [CONTRIBUTING.md](../CONTRIBUTING.md).

Someone with write access comments `/merge` on the pull request. The merge bot waits for CI and merges when:

- the pull request targets `nightly` and isn't a draft
- CI passed on its latest commit
- nobody on the team is still asking for changes
- a team member approved the latest commit, if it comes from a fork

If someone pushes while the bot is waiting, it stops and needs a new `/merge`. It replies with the reason whenever it can't merge.

GitHub enforces the review too. `nightly` requires a `review` status, which stays pending on a pull request from a fork until the bot has checked the approval. The merge button can't skip it.

The bot leaves changes to `.github/workflows/` alone. A maintainer reviews those and merges them by hand. If the pull request comes from a fork, approve it and comment `/merge` first, so that the bot sets the `review` status.

## From nightly to master

Every merge into `nightly` starts the Nightly workflow. When its checks pass, it moves `master` forward to that commit. When they fail, `master` stays where it is. Fix `nightly` with a new pull request.

GitHub only accepts a commit on `master` if the Nightly checks passed on it.

## Make a release candidate

Run the workflow with the version you want to release:

```sh
gh workflow run rc.yml -f version=1.0.0
```

It takes the current `master`, zips `pack/` and publishes a pre-release named `v1.0.0-rc.1`. The next candidate for the same version is `v1.0.0-rc.2`. The workflow also opens a trial issue with a checklist.

## Run the trials

Play the release candidate and tick off the trial issue. Report each problem as its own issue and link it there.

- If the candidate is good, close the trial issue as completed.
- If it isn't, close it as not planned. Fix the problems through `nightly`, then make a new candidate.

## Publish the release

```sh
gh workflow run release.yml -f rc=v1.0.0-rc.1
```

The workflow stops unless that candidate's trial issue was closed as completed. It publishes `v1.0.0` from the same commit, with the same zip that was tried.

You can also start both workflows from the Actions tab.
