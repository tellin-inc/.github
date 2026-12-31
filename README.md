<h1 align="center">Tellin - Community Health Files</h1>

This repository contains the shared policies, issue templates and required workflows for the
[`Tellin`](https://github.com/tellin-inc) organization.

## Required workflows

The organization's "Validate Master (Trunk)" ruleset runs two workflows from this repository on every pull request to
every repository's default branch:

- `pr-title-lint.yml` checks the title against Conventional Commits.
- `dependency-review.yml` fails a pull request that adds a dependency with a known vulnerability, moves one to a
  vulnerable version, or adds one under a license its `allow-licenses` does not list. To accept another license, or one
  package, change the workflow here.
