# azplint action

Runs [azplint](https://github.com/azplint/azplint) in a GitHub Actions job: it expands Azure Pipelines YAML locally with the errors the Azure DevOps server would give, and lints it for mistakes the server accepts.

```yaml
- uses: actions/checkout@v7
- uses: azplint/action@v1
```

This lints `azure-pipelines.yml` at the root of the repository, or the pipelines listed in its [`.azplint.yml`](https://github.com/azplint/azplint/blob/main/docs/configuration.md), with the latest release of azplint. The step fails when azplint exits with anything but 0: see [Exit codes](https://github.com/azplint/azplint#exit-codes).

## Inputs

| Input | Default | What it is |
|---|---|---|
| `args` | `lint` | The arguments of azplint, as in a shell: `expand ci/build.yml -p env=prod`. `lint` with no file lints the `pipelines` of `.azplint.yml`, else `azure-pipelines.yml`. See [Usage](https://github.com/azplint/azplint#usage). azplint runs at the root of the workspace, so name files from there |
| `version` | `latest` | The release of azplint, such as `v0.9.1`; v0.1.1 or later |
| `token` | `${{ github.token }}` | The token the release is downloaded with |

## Examples

Findings as annotations on the lines of a pull request:

```yaml
- uses: azplint/action@v1
  with:
    args: lint --format github ci/build.yml
```

Findings in GitHub code scanning (in a private repository it needs GitHub Advanced Security; the output formats are in azplint's [docs/lint.md](https://github.com/azplint/azplint/blob/main/docs/lint.md)):

```yaml
permissions:
  contents: read
  security-events: write
  actions: read # in a private repository
steps:
  - uses: actions/checkout@v7
  - uses: azplint/action@v1
    id: azplint
    continue-on-error: true # upload the findings first
    with:
      args: lint --format sarif > azplint.sarif
  - uses: github/codeql-action/upload-sarif@v4
    with:
      sarif_file: azplint.sarif
  - if: steps.azplint.outcome == 'failure'
    run: exit 1 # then fail as azplint did
```

With the organization, so that pools, service connections, variable groups and tasks are checked too (the token's scopes are in azplint's [docs/organization.md](https://github.com/azplint/azplint/blob/main/docs/organization.md)):

```yaml
- uses: azplint/action@v1
  env:
    AZURE_DEVOPS_TOKEN: ${{ secrets.AZURE_DEVOPS_TOKEN }}
  with:
    args: lint --org https://dev.azure.com/contoso --project web
```

Pin a version of azplint, so a new release doesn't change a build by itself:

```yaml
- uses: azplint/action@v1
  with:
    version: v0.9.1
```

## How it works

1. Downloads the archive of the release for the runner's system (Linux, macOS or Windows; x64 or ARM64) with the GitHub CLI, which the GitHub-hosted runners have.
2. Checks with `gh attestation verify` that the release workflow of azplint built that very archive.
3. Puts `azplint` on the `PATH`, so later steps can run it too, and runs it with `args`.

`args` is run by bash as it is written. Don't put into it what someone else could choose, such as `${{ github.head_ref }}`, the title of a pull request or the inputs of a manual run: pass such values through `env` instead, and name them in `args` as `"$NAME"`.

## Versions

`@v1` follows the latest `v1.x.y` of this action. Pin a commit for a fixed one:

```yaml
- uses: azplint/action@<commit SHA> # v1.0.0
```

## License

[MIT](LICENSE)
