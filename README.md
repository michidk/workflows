# Workflows

This repository is the central [Orcastrate](https://github.com/michidk/orcastrate)
template repository for GitHub Actions workflows and Renovate configuration
used by michidk repositories.

[Updates](#how-updates-reach-repositories) · [Onboarding](#onboard-a-repository) ·
[Runners](#runner-selection) · [Renovate](#renovate) · [Rust releases](#rust-releases) ·
[Web releases](#web-application-releases) · [Container images](#container-images)

## How updates reach repositories

1. Change a template in `templates/` and merge the change into `main`.
2. The push to `main` starts the sync. You can also run it manually from
   GitHub Actions.
3. Orcastrate renders each managed workflow and opens or updates a pull request
   when the target repository differs from the template.
4. Merge the generated pull request to apply the workflow change.

Template changes do not modify target repositories directly.

## Repository layout

- `orchestrator.toml` holds the Orcastrate settings. The managed repositories are not listed
  in this public repository; see [Repository lists](#repository-lists).
- `templates/` contains the canonical Tera workflow templates, the Renovate preset,
  and the git-cliff configuration.
- `.github/workflows/sync.yml` runs Orcastrate.
- `.github/workflows/actionlint.yml` validates this repository.

The templates are grouped by workflow family:

```text
templates/
  common/   # workflows shared by any repository
  docker/   # OCI image build and publication
  node/     # Node.js and Bun checks
  npm/      # npm package publication
  python/   # Python projects using uv
  rust/     # Rust CI, release, publishing, and version bump workflows
  presets/  # reusable configuration files, such as Renovate and git-cliff
```

## Repository lists

This repository and its Actions logs are public, while some managed repositories
are private, so repository names are kept out of the code. There is no list to
maintain: the managed repositories are the ones each App is installed on.

- `sync.yml` runs once per owner (`michidk`, `frndbook-dev`). It asks the
  Orcastrate App installation for its repositories, skips archived ones, and
  appends a `[[repos]]` table for each to `orchestrator.toml` at run time.
  Repositories without Orcastrate frontmatter are left unchanged, and ones with
  their own `orchestrator.toml` are skipped because they run Orcastrate themselves.
- `sync-secrets.yml` targets the selected owner’s repositories that the Secret Sync
  App can access and whose workflows mention `RELEASER_APP_`. Its optional
  `orcastrate_repository` input instead copies the stored Orcastrate key to that
  repository. Keep `dry_run` enabled to verify destination permissions first.

`scripts/installation-repos.sh` writes an installation's repositories to a file and masks
every name in the logs. Onboarding another owner means installing the Apps there
and adding the owner to the `sync.yml` matrix.

Do not list repository names in this repository's files, commit messages, or
pull requests. Templates and fixtures are generic and use placeholder names; see
[What belongs here](#what-belongs-here).

## What belongs here

Only generic, reusable templates belong in this repository: workflows that
several repositories run unchanged apart from a few parameters, such as Rust
releases, crate publishing, or PR title checks. A project's own CI, with its
build commands, services, test suites, and deployment, is an ordinary GitHub
Actions workflow in that project's repository, without Orcastrate frontmatter.
Do not move project configuration here, either as a project template or as
project-specific parameters on a generic one. Extract a template only when the
same workflow is genuinely shared.

## Onboard a repository

1. Open the `michidk-orcastrate` GitHub App installation and add the new
   repository. Grant the App read and write access to **Contents**, **Pull
   requests**, and **Workflows**.
2. If the repository releases with the Releaser App, add it to the Secret Sync
   App installation as well (see [Repository lists](#repository-lists)).

3. Add the initial managed workflow under `.github/workflows/` in the target
   repository. Copy an existing workflow that uses the required template and
   keep its Orcastrate frontmatter:

   ```yaml
   # @orcastrate
   # template: rust/publish-crate
   # @end-orcastrate

   # The rendered workflow starts here and must be valid GitHub Actions YAML.
   ```

4. Merge the initial workflow into the target repository's default branch.
   Orcastrate discovers existing workflow files but does not create the first
   file.
5. Run **Sync workflows** manually in this repository. Orcastrate opens a pull
   request if the initial workflow differs from its template.

Orcastrate preserves the frontmatter and manages the complete file below it.
To change template parameters, edit the `params` map in the frontmatter.

GitHub expressions in templates must escape Tera expressions. For example:

```yaml
TAG_NAME: ${{ "{{ github.ref_name }}" }}
```

## Runner selection

Every workflow template defaults to GitHub-hosted runners. To override every
job in a managed workflow, set `custom_runner` in its Orcastrate frontmatter:

```yaml
# @orcastrate
# template: common/actionlint
# params:
#   custom_runner: ubicloud-standard-2
# @end-orcastrate
```

The parameter accepts a runner label, a label list such as
`[self-hosted, linux, x64]`, or a GitHub Actions expression. Orcastrate preserves
this frontmatter during sync, so subsequent template updates keep the override.
Omit `custom_runner` to keep each job's default selection. Existing `runner_os`,
`test_os`, and release `targets[].os` parameters still work when it is omitted.

`custom_runner` takes precedence over all of those settings, including matrix
jobs. The runner must support each job's commands, operating system, and CPU
architecture. For native multi-architecture builds, use an expression to select
matching runners, for example for jobs with a `matrix.platform` entry:

```yaml
#   custom_runner: "${{ contains(toJSON(matrix), 'linux/amd64') && 'ubicloud-standard-2' || 'ubicloud-standard-2-arm' }}"
```

That expression also selects ARM for jobs without `matrix.platform`, such as
the checks and manifest merge jobs. For mixed Windows, macOS, and
Linux workflows, preserve platform-specific selection or provide an expression
that maps each matrix entry to a compatible runner.

When using custom labels, list them under `self-hosted-runner.labels` in the
consumer's `.github/actionlint.yaml` so actionlint recognizes them:

```yaml
self-hosted-runner:
  labels: [ubicloud-standard-2, ubicloud-standard-2-arm]
```

## Authentication

The sync workflow authenticates with the `michidk-orcastrate` GitHub App. Its
App ID is the repository variable `ORCASTRATE_APP_ID`. The token action
discovers each installation from the matrix `owner`; installation ID variables
are not required. Store the downloaded PEM
key as the `ORCASTRATE_PRIVATE_KEY` repository secret in `michidk/workflows`.

## Renovate

Always place repository Renovate configuration at `.github/renovate.json5`.
Remove root Renovate configs after preserving their repository-specific rules;
Renovate reads the root config first and does not merge it with this file.
For existing configs written as strict JSON, preview consolidation with
`python3 scripts/migrate-renovate-config.py ../repository` and add `--write`
to apply it. The script uses the shared preset and preserves local settings,
with the existing `.github` settings taking precedence on conflicts.
Create that file with the following content to use the shared preset:

```json5
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>michidk/workflows//templates/presets/renovate"]
}
```

Renovate reads `templates/presets/renovate.json` from this repository's default branch
on each run. Changes to the preset apply without a sync PR. Orcastrate continues
to manage the GitHub Actions workflows. Configure repository-specific settings
alongside `extends` and enable the Renovate GitHub App for the repository.

The preset delays npm package updates by three days and groups minor and patch
dependency updates separately for JavaScript and Rust. The npm manager also
handles Bun projects; Rust dependencies use the Cargo manager. Major updates
remain outside these groups. Lockfile maintenance runs before 04:00 UTC
on Mondays and automerges after checks pass.

Libraries extend `github>michidk/workflows//templates/presets/renovate-library`
instead. It builds on the shared preset but keeps compatible version ranges
(`^1.2`, `0.25.1`) rather than pinning exact versions, so projects that depend
on the library can share dependency versions with it. Peer dependency ranges
are widened on major updates, and the lockfile still pins the versions CI tests.
Applications keep the shared preset, which pins development dependencies.

For a fork you maintain, also set `"forkProcessing": "enabled"` in that
repository's `.github/renovate.json5`. Renovate otherwise skips forks when the App has
access to all repositories.

## Release notes

`templates/presets/cliff.toml` is the git-cliff configuration the release
workflows use for release notes and automatic version bumps. Orcastrate manages
a repository's `cliff.toml` (listed in `extra_files`) once the file starts with:

```toml
# @orcastrate
# template: presets/cliff
# @end-orcastrate
```

It groups conventional commits by type, skips `chore` commits, and only treats
stable `vX.Y.Z` tags as releases, so floating major tags are ignored. Set the
optional `initial_tag` parameter for a repository without release tags.

## Rust CI

The `rust/ci` template runs tests, `cargo fmt`, and clippy on every push and
pull request. It uses stable Rust and pinned checkout, toolchain, and cache
actions. Add its frontmatter to `.github/workflows/ci.yml`:

```yaml
# @orcastrate
# template: rust/ci
# params:
#   test_os: [ubuntu-24.04, macos-latest, windows-latest]
#   coverage: false
# @end-orcastrate
```

`test_os` defaults to `[ubuntu-26.04]`. Set `coverage: true` to run the test
suite through `cargo llvm-cov` with all workspace features and write an LCOV
report. Set `codacy: true` to upload that report to Codacy; uploads are
best-effort and require the repository's `CODACY_API_TOKEN` secret. Both
options default to false.
Formatting and clippy run once on `runner_os`, independently of the test matrix.
`runner_os` defaults to `ubuntu-26.04`. For Windows-only crates, set both
`test_os: [windows-latest]` and `runner_os: windows-latest`.

CI renders and lints fixtures for the defaults, a three-platform matrix, and
coverage.

## Rust crate publishing

The `rust/publish-crate` template validates `vX.Y.Z` tags, checks that every
selected Cargo package has the same version, and publishes through crates.io
Trusted Publishing. `manifest_paths` defaults to `[Cargo.toml]`. For a workspace,
list the package manifests in dependency order, with libraries before their
dependent CLI crates. All versions are checked before any crate is uploaded.
Cargo waits for each published crate to appear in the registry index before
the next package is uploaded.

The target repositories do not need a crates.io API token.
Set `runner_os: windows-latest` for crates that require Windows to compile.
It defaults to `ubuntu-26.04`.

For each crate, open its **Settings** page on crates.io and add a GitHub Trusted
Publisher. Use the target repository owner and name, the publishing workflow's
filename, and the environment `publish-crates.io`. For example, a workflow at
`.github/workflows/publish.yml` uses the filename `publish.yml`. Every published
crate in a workspace needs its own Trusted Publisher with the same settings.
Create the `publish-crates.io` GitHub environment if it does not exist. Do not
remove an existing API token until Trusted Publishing has been verified.

To test Trusted Publishing, run **Publish to crates.io** manually and leave
**auth-only** enabled. This obtains and revokes a temporary token without
uploading a crate. Release events always perform normal publication. Rerunning
a release skips versions already present on crates.io.

## Rust releases

The `rust/bump-version` template provides **Bump Version & Tag**. Run it on the
default branch and choose an automatic, patch, minor, or major bump, defaulting
to automatic. The automatic option uses git-cliff and Conventional Commit messages
to choose the bump. The workflow calculates the next `X.Y.Z` version, updates
the package version, preserves locked dependency versions, and pushes the commit
through GitHub's signing API before creating the tag. If git-cliff finds no
unreleased changes, the workflow is a no-op. An existing next-version tag at another commit causes it to fail.

Both release templates accept `manifest_paths`, defaulting to `[Cargo.toml]`.
List all packages that share the release version. The bump updates their
versions and local dependency requirements together, then commits the changed
Cargo manifests and lockfile. The release checks each selected package's
version against the tag.

Version commits use the release App's GraphQL `createCommitOnBranch` API with
the checked-out branch head as `expectedHeadOid`. The workflow verifies GitHub's
signature before creating the tag. Optional `co_authors` entries in the bump
workflow frontmatter become deduplicated `Co-authored-by` trailers; the App
remains the author and committer. A branch conflict or failed signature check
stops tagging. Commit publication and tag creation are separate API operations.

The `rust/release` template verifies the tag and Cargo version, runs formatting,
clippy, and tests, and builds every configured target before creating a release.
It uses the repository's `cliff.toml` to generate the release body with git-cliff.
Archives retain their existing names and include a `SHA256SUMS` file.

Configure its frontmatter with `bin_name` and a `targets` list. Each target needs
`os` and `target`; use `cross: true` for Linux cross compilation and `lib_file`
to include a separate native-library archive.

For projects with their own multi-job verification and packaging, set
`build_workflow: ./.github/workflows/build-release.yml` instead of `bin_name`
and `targets`. The repository-owned reusable workflow accepts a required string
input `tag`, checks out that tag, runs all project checks and uploads flat release
archives in artifacts named `release-*`. It must not create tags or releases.
Orcastrate continues to own tag validation, Cargo version verification, artifact
download, checksums, release notes and publication. No project commands or
platform configuration belong in this shared template.

The release workflow accepts an optional `tag` input for retries from the default
branch. Without it, a tag push or manual run on a tag uses that tag. All checkouts
use the selected tag, and attempts for the same tag share a concurrency group.
The final `Release complete` check rejects failed, cancelled or skipped dependencies.
Deployment belongs in a repository-owned `release: published` workflow and can
be retried independently of building or publishing the release.

For a Rust library without a CLI, set `library_only: true` instead of `bin_name`
and `targets`. The release still verifies the package and generates a git-cliff
body, but does not build or attach binary archives. `runner_os` selects the
release verification runner and defaults to `ubuntu-26.04`. Use `windows-latest`
if the package requires Windows.

Commit `Cargo.lock` so the release and publishing workflows can use `--locked`.
Tests that require hardware or a local WSL distribution must be marked with
`#[ignore]`. Document how to run them manually; CI still compiles ignored tests.

Set the Orcastrate parameter `publish_release: true` to publish immediately after
all artifacts are uploaded. It defaults to false, which creates a draft. A
published release triggers the local crates.io workflow and any other
`release: published` workflows, including Homebrew.

The release and version bump templates use the `RELEASER_APP_ID` and
`RELEASER_APP_PRIVATE_KEY` repository secrets to mint short-lived GitHub App
tokens. The App needs Contents and Actions write access to each target
repository. GitHub's default workflow token suppresses downstream workflow
triggers, so releases use the App token when publishing.

The `common/pr-title` template checks Conventional Commit pull request titles without
checking out pull request code.

## Node and Bun CI

The `node/ci` template supports Bun projects and installs dependencies with
`bun install --frozen-lockfile`. Biome is the required TypeScript and
JavaScript formatter and linter; it runs through Reviewdog, producing PR
annotations and failing the check when diagnostics remain. The command
parameters are optional so repositories can keep their existing test,
verification, and build commands.

## Python CI

The `python/uv-ci` template uses a locked `uv sync`, runs pytest by default,
and optionally runs linting, type checking, and Hadolint. It is intended for
Python services with a committed `uv.lock`.

## OCI image publishing

The `docker/oci-publish` template builds and publishes a multi-platform image
to GHCR on version tags or manual dispatch. It centralizes the Docker action
versions, QEMU/Buildx setup, metadata, registry login, and GitHub Actions cache.
Application checks and multi-job digest assembly stay in the application's own
workflow when they need more than this basic publish path.

## Container images

`.github/workflows/container-image.yml` is a reusable workflow, not an
Orcastrate template, so a repository keeps its own checks and adds the image
build as one job that runs after them:

```yaml
jobs:
  checks:
    # repository-owned checks
  image:
    needs: checks
    uses: michidk/workflows/.github/workflows/container-image.yml@<commit SHA> # main
    permissions:
      contents: read
      packages: write
```

Each platform builds natively (`linux/amd64` on `amd64-runner`, `linux/arm64`
on `arm64-runner`), avoiding QEMU emulation, and a publish job merges the
digests into one manifest at `ghcr.io/<lowercase repository>`. Tags cover the
branch, `sha-<short SHA>`, semver versions, and `latest` on the default branch.
Pull requests build without pushing. Optional inputs: `image`, `platforms` and
`targets` (JSON lists, where each target is `{"target": "<Dockerfile stage>",
"suffix": "<image name suffix>"}`), `context`, `dockerfile`, the two runner
labels, and `timeout-minutes`. Pin the commit SHA so Renovate updates it.

## Repository settings prototype

The manual **Sync repository settings (prototype)** workflow uses
[gh-settings](https://github.com/noirbizarre/gh-settings) to distribute
`settings/common.yml` to exactly the repositories listed in `orchestrator.toml`.
It reads the inventory on each run, including repositories with a nonstandard
default branch. No consumer workflow or settings file is required.

The baseline enables squash merges with the PR title and body as the commit
message, deletes merged branches, allows updating PR branches, defaults Actions
tokens to read access, and prevents workflow tokens from approving PRs.
Existing merge and rebase options remain available. Explicit workflow permissions
continue to override the default token permissions.

The prototype leaves visibility, default branches, security products, branch
rules, labels, topics, environments, and Actions retention unmanaged. Those
settings need repository-specific decisions or depend on GitHub plan support.
Pruning is disabled. Squash commit bodies retain PR text, but contributors must
still include the required co-author trailers in the PR body.

### Setup and trial

1. Give the existing Orcastrate GitHub App **Administration: read and write**
   access and accept the installation permission update for the managed repos.
   This expands the App's privileges beyond workflow synchronization. A dedicated
   settings App can replace it later if those credentials should be separated.
   The existing `ORCASTRATE_APP_ID` variable and `ORCASTRATE_PRIVATE_KEY` secret
   are reused. The workflow requests a token scoped to one target repository.
2. Merge this prototype into the default branch. It deliberately refuses runs
   from other branches and has no push or scheduled trigger.
3. Run the workflow with `command: plan` and one inventory repository such as
   `michidk/vscli`. Review its job summary. Pending changes are reported as drift,
   not workflow failure. Permission and API errors fail the target job.
4. Run with `command: sync` and the same repository to apply the baseline.
   This changes GitHub settings directly; it does not open an Orcastrate PR.
5. Run `plan` again to check convergence. Leave `repository` empty to plan or
   apply across the full Orcastrate inventory. Targets run independently, two
   at a time. A failure does not cancel the other repositories.

Both the upstream action and extension are pinned to gh-settings 0.3.0.
This is a trial baseline; repository overrides and automatic enforcement are
not implemented. Before a fleet apply, check every plan for repos that rely on
workflow approval or default write permissions. To undo an applied value, set
its previous value in the baseline and sync the affected repository. Removing
a key stops managing it and does not restore the previous value.

Preview the target inventory locally without credentials:

```sh
python3 scripts/settings-matrix.py
python3 scripts/settings-matrix.py --repository michidk/vscli
```

## Secret synchronization

The manual **Sync Actions secrets** workflow uses `vars.SECRET_SYNC_APP_ID`
and `secrets.SECRET_SYNC_APP_PRIVATE_KEY`. Store the Releaser App credentials
in `vars.RELEASER_APP_ID` and `secrets.RELEASER_APP_PRIVATE_KEY`. It defaults
to a dry run, only writes the secrets in the allowlist in
`.github/workflows/sync-secrets.yml`, and only targets repositories selected as
described in [Repository lists](#repository-lists). It reads their workflow files
with the Orcastrate App token. The Secret Sync App needs repository **Secrets:
read and write** permission.

## Web application releases

`common/release` provides **Release**, dispatched on the default branch with
`bump_type` set to `auto`, `patch`, `minor`, or `major`. It requires the latest
push run of `ci_workflow` (default `ci.yml`) for the dispatch revision to have
succeeded. It tags that exact tested commit and publishes a GitHub release with
git-cliff notes. It does not change package manifests or create version commits.
The tag is the application release version.

Each consumer owns `cliff.toml`, including its initial version and pre-1.0 bump
policy, for example starting at `v0.1.0` and bumping features to a minor release
and breaking changes to a major release, including before 1.0. Explicit bump choices
override commit inference and start from `v0.0.0` before the first tag. Automatic
mode skips histories without unreleased changelog entries. Rerunning for an
already tagged revision resumes an incomplete release or leaves the published release unchanged. Tags never move.
Run again after CI succeeds if preparation fails its CI gate.

Configure `RELEASER_APP_ID` and `RELEASER_APP_PRIVATE_KEY`, with the Releaser App
installed on the consumer and Contents write permission. Release publication
uses the App token so downstream tag and release workflows run. Give the Secret Sync App access to the consumer to distribute these
credentials. The Orcastrate App needs access before syncing its managed files.

`fixtures/common-release.yml` covers the default template. Version-selection
behavior is tested with real temporary Git histories and git-cliff 2.14.2:

```sh
ORCASTRATE=/path/to/orcastrate GIT_CLIFF=/path/to/git-cliff python3 -m unittest discover -s tests
```
