# Modpack layout

[![Nightly](https://github.com/AlternativeLua/modpack-layout/actions/workflows/nightly.yml/badge.svg?branch=nightly)](https://github.com/AlternativeLua/modpack-layout/actions/workflows/nightly.yml)

The repository layout for a Minecraft modpack that is still being built. It has the folders, licence, contributing guide and GitHub workflows. There are no mods or code in it yet.

## Where things go

| Path | Contents |
|---|---|
| `pack/mods/` | One small file per mod saying which version to download |
| `pack/config/` | Mod settings |
| `pack/resourcepacks/` | Resource packs we made |
| `pack/shaderpacks/` | Shader settings |
| `docs/` | [How a change reaches a release](docs/release-flow.md) |
| `.github/` | Issue forms, CI, the merge bot and the release workflows |

Mod jars stay out of the repository, and CI rejects them.

## Branches

| Branch | What it holds |
|---|---|
| `nightly` | The latest merged work. Pull requests go here. |
| `master` | The last `nightly` commit that passed CI. Release candidates are made from it. |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Team members work on a branch in this repository, and everyone else works from a fork.

## Licence

Our own work is under the [GNU LGPL, version 3](LICENSE). The LGPL builds on the [GNU GPL, version 3](LICENSES/GPL-3.0.txt). Every mod keeps its own licence, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

This is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
