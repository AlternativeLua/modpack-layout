# Contributing

Bug reports, ideas and pull requests are welcome. Every change starts with an issue and is merged into `nightly`.

## Start with an issue

Look for an open issue first. If there isn't one, open a bug report or a feature request. Comment on the issue before you start, so that two people don't do the same work.

## If you're on the team

1. Create a branch from `nightly`. Name it after the issue, such as `feat/12-new-menu` or `fix/34-missing-recipe`.
2. Do the work and test it in the game.
3. Open a pull request into `nightly` and put `Fixes #12` in the description.
4. Comment `/merge`. The merge bot waits for CI and then merges.

## If you're not on the team

1. Fork the repository and create a branch from `nightly`.
2. Do the work and test it in the game.
3. Open a pull request into `nightly` and put `Fixes #12` in the description. Tick "Allow edits by maintainers" so we can fix small things for you.
4. A team member reviews it. If they ask for changes, push them to the same branch.
5. After approving it, a team member comments `/merge`.

If this is your first pull request here, CI may wait until a team member allows it to run.

## Pull requests

- Keep each pull request to one change. Small fixes of the same kind can go together.
- Say what you changed, why, and how you tested it.
- Add before and after screenshots if players can see the difference.
- If you change a mod's version, link its changelog.

## Adding a mod

Check that the mod's licence or its author allows use in modpacks. Then add its file to `pack/mods/` and a row to [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Don't commit mod jars, Minecraft's own files or decompiled code.

## The merge bot

Only people with write access can use `/merge`. The bot merges a pull request when:

- it targets `nightly` and isn't a draft
- CI passed on its latest commit
- nobody on the team is still asking for changes
- a team member approved the latest commit, if it comes from a fork

If you push after commenting, the bot stops and you need to comment again. It replies with the reason whenever it can't merge.

The bot leaves changes to `.github/workflows/` alone. A maintainer reviews those and merges them by hand.

## After the merge

CI runs again on `nightly`. If it passes, the same commit goes to `master`. Release candidates come from `master` and are tried by players before a release. See [the release flow](docs/release-flow.md).

## Licence

Your contributions are under the [GNU LGPL, version 3](LICENSE), like the rest of our work. Only submit work you made yourself or are allowed to share under that licence.
