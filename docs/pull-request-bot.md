# Pull-request bot

*New in 1.4.* The review of the change and the architecture gate as **one comment on every pull
request**, updated on every push, with the check failing only on findings that are new.

It is the command-line tool that already ships inside the module
(`extensions/MendixArchitect/cli/mendix-architect.mjs`), wrapped for GitHub Actions and Azure
Pipelines. Nothing else is installed from us; the pipeline downloads MxBuild from Mendix to read the
model. Commit the app's `extensions` folder, so the pipeline finds the tool beside the `.mpr`.

## What the comment says

1. The verdict: passed or failed, with the `--fail-on` mode, and how many findings are new and fixed.
2. The **review of the change**, the same as System → Compare → *Review of the change*: a
   plain-language summary, the new findings (security first), the changed documents with the widest
   reach, and what changed.
3. Folded: the gate's table (new, accepted, fixed, unchanged, debt added and paid off) and the new
   findings by name.

The next push edits the same comment instead of adding another one.

## GitHub Actions

```yaml
name: Mendix architecture
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  architecture:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: MohamedElNady/Mendix-Architect-Extension/action@v1
        with:
          mpr: MyApp.mpr
          mxbuild-version: 10.24.10.83478
```

`fetch-depth: 0` matters: the base branch's model is read from Git history. `mxbuild-version` is the
app's full Studio Pro version.

| Input | Default | |
|---|---|---|
| `mpr` | (required) | The app's `.mpr`, from the repository root |
| `mxbuild-version` | | MxBuild to download from cdn.mendix.com |
| `mx` | | An `mx` already on the runner, instead of a download |
| `cli` | the one in the module | Path to `mendix-architect.mjs` |
| `base` | the pull request's base branch | Branch or commit to compare with |
| `fail-on` | `new` | `new`, `new-warnings`, `any` or `never` |
| `comment` | `true` | Post or update the comment |
| `sarif` | `false` | Also write `mendix-architect.sarif`, for `github/codeql-action/upload-sarif` |

Outputs: `comment-file` and `failed`. The gate's summary also goes to the job summary.

Source: [action/action.yml](../action/action.yml).

## Azure Pipelines

Copy [ci/azure-pipelines/mendix-architect.yml](../ci/azure-pipelines/mendix-architect.yml) into your
repository and use it from the pipeline your branch policy runs for build validation:

```yaml
trigger: none
pool:
  vmImage: ubuntu-latest
steps:
  - checkout: self
    fetchDepth: 0
  - template: mendix-architect.yml
    parameters:
      mpr: MyApp.mpr
      mxbuildVersion: 10.24.10.83478
```

The build service needs **Contribute to pull requests** on the repository for the comment
(Project settings → Repositories → Security); the gate works without it.

## Any other pipeline

```bash
node mendix-architect.mjs check --mpr App.mpr --base-commit origin/main --comment comment.md --fail-on new
node mendix-architect.mjs pr-comment --file comment.md              # inside GitHub Actions or Azure Pipelines
node mendix-architect.mjs pr-comment --file comment.md --provider github --pr 12
```

`pr-comment` reads the pipeline's own variables (`GITHUB_TOKEN` and the event on GitHub;
`System.AccessToken` and the pull-request variables on Azure DevOps). The token goes only to the API
those variables name. A refused token says which permission is missing.

## Accepting a finding

A finding the team accepts goes into `mendix-architect.rules.json` with a reason. It stays in the
comment as accepted and no longer fails the check. **System → CI** in the pane previews the gate and
has these snippets ready to copy.
