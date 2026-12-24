# davidkhala/setup-bob

A composite GitHub Action to install and configure [IBM Bob Shell](https://bob.ibm.com/docs/shell/getting-started/install-and-setup) (`bob`) so you can run `bob` commands in GitHub Actions workflows across Linux, macOS, and Windows.

## Quick Start

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: davidkhala/setup-bob@main
    with:
      api-key: ${{ secrets.BOB_API_KEY }}
  - name: Run Bob Shell
    run: |
      bob --version
      bob run "Summarize the changes in this repository"
```

## Inputs

| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `version` | IBM Bob Shell version to install (e.g. `"2.2.0"`). Defaults to latest. | `false` | `''` |
| `node-version` | Node.js version to setup (Bob Shell requires Node.js 24 or later; set to `'none'` to skip). | `false` | `'24'` |
| `verify` | Run `bob --version` after installation and expose it as the `version` output (`'true'` or `'false'`). | `false` | `'false'` |
| `api-key` | IBM Bob API key exported as `BOB_API_KEY` to `GITHUB_ENV` for non-interactive CI/CD usage. | `false` | `''` |

## Outputs

| Output | Description |
| --- | --- |
| `version` | Installed IBM Bob Shell version (only set when `verify` is `'true'`) |

## Authentication in CI/CD

Non-interactive `bob run` sessions require `BOB_API_KEY` to be set (interactive SSO/IBMid tokens are not reused).

1. Create an API key with **Scope** set to **Inference** in the IBM Bob web portal.
2. Store it as a GitHub Actions secret (for example, `BOB_API_KEY`) and pass it via `api-key: ${{ secrets.BOB_API_KEY }}`.
3. If your API key is of type **general** rather than **Inference**, pass `--team-id <team-id>` when invoking `bob`.

See the [IBM Bob Shell installation and setup documentation](https://bob.ibm.com/docs/shell/getting-started/install-and-setup) for full details.
