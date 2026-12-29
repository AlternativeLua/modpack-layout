# Contributing

This is a pure optimisation pack. We're looking for changes that make the game run faster, use less memory or load sooner, and for fixes to bugs in the pack. We aren't adding mods.

## How to contribute

1. Find an [open issue](https://github.com/AlternativeLua/modpack-layout/issues) labelled `help wanted` or `good first issue`. Comment on it so that nobody else starts the same work.
2. Fork the repository and create a branch from `nightly`.
3. Make your change and test it in the game.
4. Push to your fork and open a pull request into `nightly`, not `master`. Put `Fixes #12` in the description, with your issue's number.
5. Wait for a review. Every pull request from a fork needs a team member's approval before it can be merged. If we ask for changes, push them to the same branch. New commits need a new approval.

Found a bug or have an idea that isn't listed? [Open an issue](https://github.com/AlternativeLua/modpack-layout/issues/new/choose) first.

If this is your first pull request here, CI may wait until we allow it to run.

## Pull requests

- Keep each pull request to one change. Small fixes of the same kind can go together.
- Say what you changed, why, and how you tested it.
- For an optimisation, give the numbers before and after, such as FPS, memory or loading time. Include your hardware and settings.
- Add before and after screenshots if players can see the difference.
- Tick "Allow edits by maintainers" so we can fix small things for you.
- Don't commit mod jars, Minecraft's own files or decompiled code.

## After the merge

Your change is tested again on `nightly` and then moves to `master`. It reaches players in the next release. See [the release flow](docs/release-flow.md).

## Licence

Your contributions are under the [GNU LGPL, version 3](LICENSE), like the rest of our work. Only submit work you made yourself or are allowed to share under that licence.
