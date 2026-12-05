# Advisory scan

`.github/workflows/advisory-scan.yml` is a reusable workflow that looks up known advisories in two places Dependabot cannot watch: GitHub Actions pinned by commit SHA, and the Docker images a repository builds. Each repository calls it once a week. Findings upload as SARIF to code scanning and appear as alerts in the calling repository's Security tab. A job fails only when a tool fails, unless the caller passes `code-scanning: false` (see [Private repositories without Code Security](#private-repositories-without-code-security)).

## What it scans

The `actions` job checks out the caller and runs [zizmor](https://docs.zizmor.sh) 1.33.1 online, so its `known-vulnerable-actions` audit resolves every `uses:` in the repository's workflows and composite actions, SHA pins included, and queries the GitHub Advisory Database for it. zizmor has no flag to run one audit, so the job passes a temporary config that disables the other audits that call the GitHub API (`impostor-commit`, `ref-confusion`, `ref-version-mismatch`, `stale-action-refs`, `archived-uses`, `typosquat-uses`), and keeps only `known-vulnerable-actions` results before upload. The job reads no `zizmor.yml` from the calling repository. The offline audits belong to each repository's own CI.

The `images` job runs once per entry in the `dockerfiles` input. It builds the image for `linux/amd64` without pushing it, then scans it with Trivy 0.77.0 through `aquasecurity/trivy-action`: vulnerabilities only, `HIGH` and `CRITICAL`, fixed ones only (`--ignore-unfixed`). The scan covers operating-system packages and the language packages installed in the image, which includes interpreter packages that come with a base image. Each image uploads under its own code-scanning category, `advisory-scan-image-<label>-<hash>`. The label is the Dockerfile path and context with a leading `./` removed and every character outside `A-Za-z0-9._-` replaced by `-`, cut to 60 characters. The hash is the first eight hex digits of the SHA-256 of the path and context, so entries that differ only in separators, such as `a/b-Dockerfile` and `a-b/Dockerfile`, or in context, such as `Dockerfile` and `Dockerfile:backend`, get distinct categories. `Dockerfile`, `./Dockerfile`, and `Dockerfile:.` share one category. Removing or renaming a `dockerfiles` entry leaves the alerts of its old category open until someone deletes them from code scanning by hand.

## Inputs

| Input         | Default | Meaning                                                                                                                                                                                                         |
| ------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dockerfiles` | `[]`    | JSON array of `"path[:context]"` strings. `path` is the Dockerfile and `context` the build context, both relative to the repository root. The context defaults to the root. `[]` or empty skips the image scan. |
| `code-scanning` | `true` | Upload findings as SARIF to code scanning. Pass `false` for a private repository without GitHub Code Security. |

Builds take no build arguments or secrets.

## Calling it

Add `.github/workflows/advisory-scan.yml` to the repository, with the `uses:` ref pinned to a commit of this repository:

```yaml
name: Advisory scan

on:
  schedule:
    - cron: "37 4 * * 1"
  workflow_dispatch:

permissions: {}

jobs:
  scan:
    permissions:
      contents: read
      security-events: write # upload SARIF to code scanning
      actions: read # upload-sarif reads the workflow run on private repositories
    uses: DevelopmentFinanceObservatory/.github/.github/workflows/advisory-scan.yml@<commit SHA> # main
    with:
      dockerfiles: '["Dockerfile"]'
```

A repository with no image leaves out `with:`. With the default `code-scanning: true`, code scanning must be available to the repository, which it is for every public repository.

## Private repositories without Code Security

On a private repository without GitHub Code Security, the SARIF upload fails with "Code Security must be enabled for this repository to use code scanning". Pass `code-scanning: false` in `with:`:

```yaml
    with:
      code-scanning: false
      dockerfiles: '["Dockerfile"]'
```

Both jobs still produce the same SARIF, then skip the upload. Each job writes its findings to the job summary instead: a table of rule, file, line, and message for actions, and package, installed version, fixed version, advisory id, and severity for each image. A job fails when it has at least one finding, so the weekly run goes red and GitHub notifies the repository's watchers. A tool error fails the job in either mode. Findings are not tracked between runs: the run stays red until the advisory is fixed, and nothing can be dismissed.

The reusable workflow's jobs still request `security-events: write` and `actions: read`, because job permissions cannot depend on an input. A called workflow cannot hold more than its caller grants, so the caller keeps the same `permissions:` block as in the snippet above.
