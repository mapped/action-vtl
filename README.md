# GitHub Action for Consistent Versioning, Tagging, and Labeling of Builds

This GitHub Action creates consistent versioning, tagging, and labels for use in package/assembly versions and docker images.

## Version automatic increment

All versions are stored inside of tags. After every commit inside of the main branch (you may override it by `releasesBranch` parameter) version is incremented according to [conventional commit messages](https://www.conventionalcommits.org/en/v1.0.0/) in commit messages and associated pull request titles, then saved into a new tag. There are some quick examples:

| Commit or pull request title                                                | What happens to versioning                                                                                                                                                                                                          |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `feat(profile): allow users to edit their profile`                          | Increment **MINOR** version                                                                                                                                                                                                         |
| `fix: remove memory leak inside of WebController`                           | Increment **PATCH** version                                                                                                                                                                                                         |
| `feat(api)!: rewrite user JSON representation in API`                       | Add **MAJOR** version (by adding `!` sign)                                                                                                                                                                                          |
| PR title `feat: add API key creation` (even if its commits are only `fix:`) | Increment **MINOR** version                                                                                                                                                                                                         |
| Squash merge titled `fix: …` whose squashed commits include `* feat: …`     | Increment **MINOR** version (squashed commit lines in the body are also considered)                                                                                                                                                 |
| `fix: Remove wrong user name\n\nBREAKING CHANGE: Changed user name format`  | Increment **MAJOR** version (by adding a `BREAKING CHANGE:` footer. It must be uppercase, contain `:` without any spaces in between, and be separated from the title by a blank line, otherwise git treats it as part of the title) |
| `Rename user profile classes`                                               | If you do NOT follow the [conventional commit messages](https://www.conventionalcommits.org/en/v1.0.0/) then it will increment **PATCH**                                                                                            |

### Product and tooling scopes

A repository can say which conventional-commit scopes ship to users (product) and which only serve development
(tooling: CI, tests, internal CLIs), so that tooling features do not move the product's minor version. Put one scope per
line into `.github/release-notes-tooling-scopes` and `.github/release-notes-product-scopes` (`#` starts a comment line;
the `toolingScopesFile` and `productScopesFile` inputs override the paths). The highest rule that applies to any commit
message, pull request title or squashed commit line since the last release decides:

| #   | Change                                                       | Bump      |
| --- | ------------------------------------------------------------ | --------- |
| 1   | breaking (`!` or `BREAKING CHANGE:`), whatever the scope     | **MAJOR** |
| 2   | `feat` with at least one scope that is not a tooling scope   | **MINOR** |
| 3   | `feat` without a scope                                       | **MINOR** |
| 4   | `feat` whose scopes are all tooling scopes, e.g. `feat(ci):` | **PATCH** |
| 5   | anything else                                                | **PATCH** |

A scope in neither list counts as product and is reported as a warning; a scope in both lists counts as product. Without
a tooling list every `feat` bumps the minor version, as before. The workflow must check out the repository before this
action runs, so that the lists can be read.

**NOTE**: Tags are only created in the `main` branch (or the exact branch named by `releasesBranch`). So if you work in a separate branch it will NOT create any release until you merge the changes into `main`.

**NOTE**: If you want tags to be created on every build even if there is no any change detected from previous release then set `forcePatchIncrementIfNoChanges: true` parameter.

## Versioning

| Event          | Ref                           | Commit SHA | Base Ver | Run # | `${{ ver_semVer }}`                              | `${{ ver_tag }}` |
| -------------- | ----------------------------- | ---------- | -------- | ----- | ------------------------------------------------ | ---------------- |
| `schedule`     |                               |            | `1.2.3`  | `99`  | `1.2.3-rc.99+20200919T202359087Z`                | `nightly`        |
| `pull_request` | `refs/pull/2/merge`           | `a123b570` | `1.2.3`  | `99`  | `1.2.3-rc.99+20200919T202359087Z.sha-a123b570`   | `pr-2`           |
| `push`         | `refs/heads/<default_branch>` | `676cae2a` | `1.2.3`  | `99`  | `1.2.3-rc.99+20200919T202359087Z.sha-676cae2a`   | `edge`           |
| `push`         | `refs/heads/dev`              | `cf202579` | `1.2.3`  | `99`  | `1.2.3-rc.99+20200919T202359087Z.sha-cf202579`   | `dev`            |
| `push`         | `refs/heads/my/branch`        | `a5df6872` | `1.2.3`  | `99`  | `1.2.3-rc.99+20200919T202359087Z.sha-a5df6872`   | `my/branch`      |
| `push tag`     | `refs/tags/v1.2.3`            |            | `1.2.3`  | `99`  | `1.2.3+20200919T202359087Z.sha-a8cb3d0e`         | `v1.2.3`         |
| `push tag`     | `refs/tags/v1.2.3-alpha.1`    |            | `1.2.3`  | `99`  | `1.2.3-alpha.1+20200919T202359087Z.sha-a8cb3d0e` | `v1.2.3-alpha.1` |

## Docker Tags

Borrowed logic from the [docker/build-push-action](https://github.com/docker/build-push-action/blob/master/README.md#complete-workflow) and [Docker Tagging: Best practices for tagging and versioning docker images](https://stevelasker.blog/2018/03/01/docker-tagging-best-practices-for-tagging-and-versioning-docker-images/) _(both of which are worth reading)_, this action also produces docker tags and a push flag that are for use in a subsequent Docker build or push.

| Event          | Ref                           | Commit SHA | `${{ docker_tag }}`           | `${{ docker_push }}` |
| -------------- | ----------------------------- | ---------- | ----------------------------- | -------------------- |
| `schedule`     |                               |            | `nightly`                     | true                 |
| `pull_request` | `refs/pull/2/merge`           | `a123b57`  | `pr-2`                        | false                |
| `push`         | `refs/heads/<default_branch>` | `676cae2`  | `sha-676cae2`, `edge`         | true                 |
| `push`         | `refs/heads/dev`              | `cf20257`  | `sha-cf20257`, `dev`          | true                 |
| `push`         | `refs/heads/my/branch`        | `a5df687`  | `sha-a5df687`, `my-branch`    | true                 |
| `push tag`     | `refs/tags/v1.2.3`            |            | `1.2.3`, `1.2`, `1`, `latest` | true                 |
| `push tag`     | `refs/tags/v1.2.3-alpha.1`    |            | `1.2.3-alpha.1`               | true                 |

**NOTE**: the `latest` docker tag is only added if the **release** repo tag is actually the highest SEMVER tag that exists for the repo. This ensures that a patch release of v1.2.3 will not steal the latest tag from v2.1.7. No `latest` docker tag is created for a pre-release repo tag.

## Open Container Image Format Labels

This action also produces [OCI Image Format Specification](https://github.com/opencontainers/image-spec/blob/master/annotations.md) labels for use in a subsequent Docker build or push. These labels are produced from repository information and generated version information to provide, as an example, for this repository this action produces:

```bash
steps.vtl.outputs.oci_title="action-vtl"
steps.vtl.outputs.oci_description="GitHub Action for establishing a consistent semver"
steps.vtl.outputs.oci_url="https://github.com/mapped/action-vtl"
steps.vtl.outputs.oci_source="https://github.com/mapped/action-vtl.git"
steps.vtl.outputs.oci_version="1.2.3-rc.21+20200919T205832346Z.sha-caed088d"
steps.vtl.outputs.oci_created="2020-09-19T20:58:32.346Z"
steps.vtl.outputs.oci_revision="caed088d0624b0dcb22cdf31b70ff0daff4c10d1"
steps.vtl.outputs.oci_licenses="MIT"
steps.vtl.outputs.oci_labels="org.opencontainers.image.title=action-vtl
                org.opencontainers.image.description=GitHub Action for establishing a consistent semver
                org.opencontainers.image.url=https://github.com/mapped/action-vtl
                org.opencontainers.image.source=https://github.com/mapped/action-vtl.git
                org.opencontainers.image.version=1.2.3-rc.21+20200919T205832346Z.sha-caed088d
                org.opencontainers.image.created=2020-09-19T20:58:32.346Z
                org.opencontainers.image.revision=caed088d0624b0dcb22cdf31b70ff0daff4c10d1
                org.opencontainers.image.licenses=MIT"
```

_(These outputs are not shown in the examples below for brevity)_

## Usage:

```yml
# Recommended: the latest release of major version 1. Never includes breaking changes.
- uses: mapped/action-vtl@v1
  with:
    baseVersion: '1.2.3'

# Pin an exact release, or its full commit SHA, if you update it yourself.
- uses: mapped/action-vtl@v1.0.0
  with:
    baseVersion: '1.2.3'

# The newest release of any major version. It can include breaking changes; use it at your own risk.
- uses: mapped/action-vtl@latest
  with:
    baseVersion: '1.2.3'
```

### Inputs

The following inputs can be passed to this action as `step.with` keys:

| Name                             | Type   | Description                                                                                                                                                                                                        |
| -------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `baseVersion`                    | String | The base version of this repo. The first version of release. Applied if there is no any release yet. "v" prefix is optional.                                                                                       |
| `dockerImage`                    | String | The name of the docker image to produce tags for. If omitted, no docker tags will be produced. (default ``)                                                                                                        |
| `gitHubToken`                    | String | The GITHUB_TOKEN value. Requires `contents: write` to create release tags. Optional `pull-requests: read` lets PR titles drive version bumps; without it only commit messages are used. (default ``)               |
| `branchMappings`                 | List   | Used for mapping untagged branches to tag names. Mappings are one per line, each as `branch:target_name`. (default `main:edge`)                                                                                    |
| `prereleasePrefix`               | String | The <pre-release> prefix on an untagged run. (default `rc`)                                                                                                                                                        |
| `tagPrefix`                      | String | Prefix GitHub tag names with a string of your choice.                                                                                                                                                              |
| `versionFile`                    | String | A filename where the full SEMVER and commit SHA will be written. Set to empty string if you do not want a version file to be created. (default `VERSION`)                                                          |
| `releasesBranch`                 | String | Branch where automatic releases should be created, matched by its exact name (`main` does not match `main-foo`). Set to empty string to deactivate releases creation. (default `main`)                             |
| `forcePatchIncrementIfNoChanges` | String | Forces to increment patch if no changes were made since the last release. (default ``)                                                                                                                             |
| `dockerPlatformSuffix`           | String | Adds a suffix to the docker tag to identify the platform that can be referenced by a composit manifest. (default ``)                                                                                               |
| `toolingScopesFile`              | String | Scopes that only serve development, one per line; a `feat` with only these scopes bumps the patch version (see "Product and tooling scopes"). Empty turns it off. (default `.github/release-notes-tooling-scopes`) |
| `productScopesFile`              | String | Scopes that ship to users, one per line; used to warn about scopes in neither list. (default `.github/release-notes-product-scopes`)                                                                               |

## Examples:

### 1. Release Tag Created

With the following input:

- Action run# 23
- Action YML:
  ```yml
  - uses: mapped/action-version
    id: vtl
    with:
      baseVersion: '1.2.3'
      dockerImage: 'owner/container-name'
      gitHubToken: ${{ secrets.GITHUB_TOKEN }}
      branchMappings: |
        main:latest
      prereleasePrefix: 'prerelease'
      versionFile: 'VERSION'
  ```
- Last commit in the tag: `a8cb3d0eae1f1a064896493f4cf63dafc17bafcf`
- `v1.3.5` **release tag is created**

This action will produce the following output variables:

```bash
steps.vtl.outputs.ver_major=1
steps.vtl.outputs.ver_minor=3
steps.vtl.outputs.ver_patch=5
steps.vtl.outputs.ver_preRelease=''
steps.vtl.outputs.ver_metadata='20200919T202359087Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_buildNumber='23'
steps.vtl.outputs.ver_created='2020-09-19T20:23:59.087Z'
steps.vtl.outputs.ver_tag='v1.3.5'
steps.vtl.outputs.ver_semVer='1.3.5+20200919T202359087Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_semVerNoMeta='1.3.5'
steps.vtl.outputs.ver_semVerNoMetaPyPA='1.3.5'
steps.vtl.outputs.ver_semVerFourTupleNumeric='1.3.5.23'

steps.vtl.outputs.release_previousTag='v1.3.4'

steps.vtl.outputs.docker_tags='owner/container-name:v1.3.5,owner/container-name:v1,owner/container-name:v1.3'
steps.vtl.outputs.docker_push='true'
```

and create a `VERSION` file with the contents:

```
1.3.5+20200919T202359087Z.sha-a8cb3d0e
```

_Note that the `20200918T041126920Z` portions are UTC datetime strings representing the time the action was run._

### 2a. Push to a Mapped Branch

With the following input:

- Action run# 23
- Action YML:
  ```yml
  - uses: mapped/action-version
    id: vtl
    with:
      baseVersion: '1.2.3'
      dockerImage: 'owner/container-name'
      gitHubToken: ${{ secrets.GITHUB_TOKEN }}
      branchMappings: |
        main:latest
      prereleasePrefix: 'prerelease'
      versionFile: 'VERSION'
  ```
- **Push to `main` branch** with a commit hash of `a8cb3d0eae1f1a064896493f4cf63dafc17bafcf`

This action will produce the following output variables:

```bash
steps.vtl.outputs.ver_major=1
steps.vtl.outputs.ver_minor=2
steps.vtl.outputs.ver_patch=3
steps.vtl.outputs.ver_preRelease='prerelease.23'
steps.vtl.outputs.ver_metadata='20200919T202219571Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_buildNumber='23'
steps.vtl.outputs.ver_created='2020-09-19T20:22:19.571Z'
steps.vtl.outputs.ver_tag='edge'
steps.vtl.outputs.ver_semVer='1.2.3-prerelease.23+20200919T202219571Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_semVerNoMeta='1.2.3-prerelease.23'
steps.vtl.outputs.ver_semVerNoMetaPyPA='1.2.3rc23'
steps.vtl.outputs.ver_semVerFourTupleNumeric='1.2.3.23'

steps.vtl.outputs.docker_tags='owner/container-name:edge,owner/container-name:sha-a8cb3d0e'
steps.vtl.outputs.docker_push='true'
```

and create a `VERSION` file with the contents:

```
1.2.3-prerelease.23+20200918T041126920Z.a8cb3d0e
```

### 2b. Push to an Unmapped Branch

With the following input:

- Action run# 23
- Action YML:
  ```yml
  - uses: mapped/action-version
    id: vtl
    with:
      baseVersion: '1.2.3'
      dockerImage: 'owner/container-name'
      gitHubToken: ${{ secrets.GITHUB_TOKEN }}
      branchMappings: |
        main:latest
      prereleasePrefix: 'prerelease'
      versionFile: 'VERSION'
  ```
- **Push to `my-working-branch` branch** with a commit hash of `a8cb3d0eae1f1a064896493f4cf63dafc17bafcf`

This action will produce the following output variables:

```bash
steps.vtl.outputs.ver_major=1
steps.vtl.outputs.ver_minor=2
steps.vtl.outputs.ver_patch=3
steps.vtl.outputs.ver_preRelease='prerelease.23'
steps.vtl.outputs.ver_metadata='20200919T201859527Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_buildNumber='23'
steps.vtl.outputs.ver_created='2020-09-19T20:18:59.527Z'
steps.vtl.outputs.ver_tag='my-working-branch'
steps.vtl.outputs.ver_semVer='1.2.3-prerelease.23+20200919T201859527Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_semVerNoMeta='1.2.3-prerelease.23'
steps.vtl.outputs.ver_semVerNoMetaPyPA='1.2.3rc23'
steps.vtl.outputs.ver_semVerFourTupleNumeric='1.2.3.23'

steps.vtl.outputs.docker_tags='owner/container-name:my-working-branch,owner/container-name:sha-a8cb3d0e'
steps.vtl.outputs.docker_push='true'
```

and create a `VERSION` file with the contents:

```
1.2.3-prerelease.23+20200918T041126920Z.a8cb3d0e
```

### 3. Pull Request

With the following input:

- Action run# 23
- Action YML:
  ```yml
  - uses: mapped/action-version
    id: vtl
    with:
      baseVersion: '1.2.3'
      dockerImage: 'owner/container-name'
      gitHubToken: ${{ secrets.GITHUB_TOKEN }}
      branchMappings: |
        main:latest
      prereleasePrefix: 'prerelease'
      versionFile: 'VERSION'
  ```
- **Pull Request** with a head commit hash of `a8cb3d0eae1f1a064896493f4cf63dafc17bafcf`

This action will produce the following output variables:

```yml
steps.vtl.outputs.ver_major=1
steps.vtl.outputs.ver_minor=2
steps.vtl.outputs.ver_patch=3
steps.vtl.outputs.ver_preRelease='prerelease.23'
steps.vtl.outputs.ver_metadata='20200919T201457882Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_buildNumber='23'
steps.vtl.outputs.ver_created='2020-09-19T20:14:57.882Z'
steps.vtl.outputs.ver_tag='pr-37'
steps.vtl.outputs.ver_semVer='1.2.3-prerelease.23+20200919T201457882Z.sha-a8cb3d0e'
steps.vtl.outputs.ver_semVerNoMeta='1.2.3-prerelease.23'
steps.vtl.outputs.ver_semVerNoMetaPyPA='1.2.3rc23'
steps.vtl.outputs.ver_semVerFourTupleNumeric='1.2.3.23'

steps.vtl.outputs.docker_tags='owner/container-name:pr-37'
steps.vtl.outputs.docker_push='false'
```

and create a `VERSION` file with the contents:

```
1.2.3-prerelease.23+20200918T041126920Z.a8cb3d0e
```

## Building / Testing / Contributing

1. Install the dependencies

   ```bash
   $ npm ci
   ```

1. Build, lint, bundle and test

   ```bash
   $ npm run all
   ```

1. Commit `dist/` together with your source changes. The action runs from `dist/`, and CI fails when
   `dist/` does not match the source.

## Releases

Every merge to `main` creates a release from the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
since the previous one, using this action itself: `fix:` and other types bump the patch version, `feat:`
the minor version, and `!` or `BREAKING CHANGE:` the major version. CI then:

- tags the merge commit `vX.Y.Z` and publishes a GitHub release with generated notes,
- moves the major tag (`vX`) to it, so `@v1` users get every non-breaking release,
- moves `latest` to it.

A breaking change starts a new major tag (`v2`); `v1` stays on the last `v1.x.y` release.
