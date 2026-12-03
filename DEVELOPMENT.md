<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Development

The single entry point for working on passmcp-action: toolchain, how to
reproduce every CI gate locally, and how a release is cut.

## Requirements

What the action needs where it runs, and what CI proves:

| Requirement | Enforced by |
|---|---|
| A Linux runner with Docker | CI's smoke job runs the action on `ubuntu-latest` |
| `jq` on the runner | the same smoke job; `ubuntu-latest` has it |
| Network from the runner to ghcr.io and the server | the smoke job pulls the pinned image |

There is no version floor to state: the action pins no Docker, bash or
`jq` version, and is not tested on anything but GitHub's `ubuntu-latest`
and the image's `linux/amd64` and `linux/arm64` builds. macOS and Windows
hosted runners cannot run Linux containers, so they are unsupported.

## Toolchain

| Tool | Why |
|---|---|
| `actionlint` (`go run github.com/rhysd/actionlint/cmd/actionlint@v1.7.7` works) | `make lint`: action.yml and every workflow, shellcheck included |
| `shellcheck` | `make lint`: the scripts and the test suite |
| `bats` | `make unit`: the test suite |
| Ruby 3.3 and Bundler, with `tests/Gemfile.lock` | `make coverage`: bashcov and SimpleCov |
| `jq`, `perl`, `git` | `make coverage` reads the total; the tests edit and index fixture trees |
| `docker` | `make smoke`: runs the pinned image |
| `curl`, `python3` | `make digest`, `make lockstep`, `make family` |
| `markdownlint-cli2`, `codespell`, `lychee` | the Docs Lint workflow and `pre-commit` |

## Reproducing every CI gate

| CI job | Local command |
|---|---|
| Lint | `make lint spdx-check name-guard versions` |
| Unit tests and coverage | `make coverage` (or `make unit` without bashcov) |
| The pinned image runs | `make smoke` |
| Repository Checks | `make digest family lockstep` |
| Markdown & Spelling | `make readme-check`, `markdownlint-cli2 '**/*.md'` and `codespell` |
| Link Check | `lychee --offline --include-fragments '**/*.md'` |
| Manual | `mkdocs build --strict` with `docs/requirements.txt` |
| OpenSSF Scorecard | none: it reads the repository's settings on GitHub |
| DCO check | `git log --format=%B origin/main.. \| grep Signed-off-by` |

`make all` runs every local gate in one go.

The smoke job in CI additionally runs the action against itself
(`uses: ./`) with `command: version`, and a `check` with no endpoint that
must be refused. Both need a runner; locally, `make smoke` is the first.

## Coverage

The code this repository owns is the shell in `scripts/`. `tests/` holds a
bats suite with a file per script: each test copies the files a script
reads into its own temporary directory, runs the real script against it
through `PASSMCP_ACTION_ROOT`, and puts `tests/bin/curl` and
`tests/bin/gh`, stubs, first on `PATH`, so no test touches the network.

```bash
BUNDLE_GEMFILE=tests/Gemfile bundle install
BUNDLE_GEMFILE=tests/Gemfile make coverage BASHCOV="bundle exec bashcov"
```

`make coverage` runs the suite under bashcov (tracing only the scripts;
see [ADR 0004](docs/adr/0004-coverage-traces-the-scripts-not-bats.md)),
prints the line total, writes `coverage/badge.json` and fails below 85%,
the family's floor (`COVERAGE_MIN` overrides it). The number is line
coverage of `scripts/*.sh`; it is not branch coverage, and the shell
inside `action.yml` is covered by CI's smoke job instead.

The manual workflow runs the same target and publishes the file as
<https://sebastienrousseau.com/passmcp-action/coverage.json>, the
shields.io endpoint the README's coverage badge reads.

## How the pieces fit

| File | What it is |
|---|---|
| `action.yml` | The composite action: inputs, outputs, the `docker run` |
| `templates/passmcp.gitlab-ci.yml` | The GitLab job, pinning the same image |
| `scripts/pinned-image.sh` | Reads the one digest from `action.yml`; everything else asks it |
| `scripts/verify-digest.sh` | That digest is the image ghcr.io tags for `CHANGELOG.md`'s version, in both places |
| `scripts/lockstep.sh` | `CHANGELOG.md`'s version is passmcp's latest release |
| `scripts/family.sh` | This repository's row in passmcp's `ecosystem.json` is true |
| `scripts/verify-release-versions.sh` | Every version-bearing place names the CHANGELOG version |
| `scripts/coverage-badge.sh` | Writes the coverage endpoint file and enforces the floor |
| `scripts/release-page.sh` | Composes the release page in the family layout, and publishes it on a tag |
| `tests/` | The bats suite, the curl and gh stubs, and `traced.sh` for coverage |
| `.github/workflows/manual.yml` | Builds the manual and `coverage.json`, deploys both to Pages |
| `.github/workflows/scorecard.yml` | OpenSSF Scorecard, weekly and on push to `main` |
| `.github/workflows/sync.yml` | On passmcp's release dispatch: pin the new digest and date the changelog section, on the release branch when it exists |
| `.github/workflows/release.yml` | On a tag: publish the notes, move the `v0` tag |
| `.github/demo.tape` | The README demo's recipe; `make demo` renders `.github/demo.gif` from it |

`make demo` runs the action's own "Run passmcp" step, taken from
`action.yml` with `yq`, the way a runner would: the pinned image against
passmcp's example server (installed with Go at the lockstep release),
reached through `host.docker.internal`. It needs `vhs`, `ttyd`, `ffmpeg`,
`yq`, Go, and a Docker that resolves that name (Docker Desktop, colima).
`DEMO_WORK`, the step's workspace, must be a directory Docker shares with
its VM; colima shares only your home directory by default, so a clone
outside it needs `make demo DEMO_WORK=$HOME/some/dir`. Regenerate the GIF
when the step or passmcp's output changes, and leave 90 seconds between
renders: the example server a render starts stops itself then.

## Release model

The version is passmcp's. A release here follows a passmcp release:

1. passmcp's release workflow fires `repository_dispatch` (`passmcp-release`)
   with the version and the image digest, and the sync workflow pins it.
   When the `feat/vX.Y.Z` release branch exists, the sync commits the pins
   onto it through the API and opens nothing: the release stays one pull
   request. Otherwise it opens a pull request against `main`. (Or run the
   sync by hand: `gh workflow run sync.yml -f version=vX.Y.Z`.) A pull
   request the sync opens with `GITHUB_TOKEN` triggers no workflows; with a
   `SYNC_TOKEN` secret, a fine-grained token with `pull-requests: write` on
   this repository, its checks start on their own, and without one, close
   and reopen it to start them.
2. Add `docs/releases/vX.Y.Z.md`, the hand-written highlights, to that
   pull request; until it exists `make versions` keeps the pull request
   red. The sync workflow has already moved the snippets, the README's
   ecosystem sentence and `CITATION.cff`.
3. Review and merge the pull request. CI's `make digest`,
   `make lockstep` and `make versions` are the review.
4. Push a signed annotated tag `vX.Y.Z` with the message
   `passmcp-action vX.Y.Z`. The release workflow publishes the release
   page and moves `v0` to it.
5. Read the tag, the release page and the `v0` tag back before calling it
   done.

The release page is composed, never edited by hand.
`scripts/release-page.sh` titles it `passmcp-action X.Y.Z` and writes the
highlights, GitHub's generated `## What's Changed` (and
`## New Contributors` when there are any), a `## Checksums` section that
says no files are attached and names the image digest `action.yml` pins,
and the `**Full Changelog**` link, then reads the page back and fails
unless GitHub shows what it composed. `v0` gets no page: it is a pointer,
not a version. Running the Release workflow by hand (`workflow_dispatch`)
is the dry run: it verifies the newest CHANGELOG release and prints its
page, publishing nothing and leaving `v0` alone. Locally (`gh` needs a
token with contents access for GitHub's generated notes):

```bash
scripts/release-page.sh --note "The action runs \`$(scripts/pinned-image.sh)\`." vX.Y.Z
```

## Conventions

- Every input maps to a flag `passmcp check` already has.
- Shell in `action.yml` runs under `set -euo pipefail` and is linted by
  actionlint's shellcheck pass.
