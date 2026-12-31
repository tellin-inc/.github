<h1 align="center">Tellin - Community Health Files</h1>

This repository contains the default [community health files][health-files] for the
[`Tellin`](https://github.com/tellin-inc) organization.

[health-files]: https://help.github.com/en/github/building-a-strong-community/creating-a-default-community-health-file

## Required workflows

The organization's "Validate Master (Trunk)" ruleset runs two workflows from this repository on every pull request to
every repository's default branch:

- `pr-title-lint.yml` checks the title against Conventional Commits.
- `dependency-review.yml` fails a pull request that adds a dependency with a known vulnerability, moves one to a
  vulnerable version, or adds one under a license its `allow-licenses` does not list. To accept another license, or one
  package, change the workflow here.
