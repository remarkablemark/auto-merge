# auto-merge

[![GitHub Release](https://img.shields.io/github/v/release/remarkablemark/auto-merge)](https://github.com/remarkablemark/auto-merge/releases)
[![test](https://github.com/remarkablemark/auto-merge/actions/workflows/test.yml/badge.svg)](https://github.com/remarkablemark/auto-merge/actions/workflows/test.yml)
[![lint](https://github.com/remarkablemark/auto-merge/actions/workflows/lint.yml/badge.svg)](https://github.com/remarkablemark/auto-merge/actions/workflows/lint.yml)

🔀 GitHub Action that auto-merges a pull request.

> [!NOTE]
>
> If you see the error:
>
> ```
> GraphQL: Resource not accessible by integration
> ```
>
> Go to **Settings** and enable:
>
> 1. **General** → **Allow auto-merge**
> 2. **Actions** → **General** → **Workflow permissions** → **Read and write permissions** and **Allow GitHub Actions to create and approve pull requests**

## Quick Start

```yaml
on: pull_request
jobs:
  auto-merge:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - name: Auto-merge PR
        uses: remarkablemark/auto-merge@v1
```

## Usage

Auto-merge PR in current repository:

```yaml
- uses: remarkablemark/auto-merge@v1
```

Auto-merge PR in another repository:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    token: ${{ secrets.PAT }}
    repository: owner/repo
```

Approve and auto-merge PR with squash:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    approve: true
    merge-method: squash
```

Auto-merge Dependabot PR:

```yaml
- uses: remarkablemark/auto-merge@v1
  if: github.actor == 'dependabot[bot]'
  with:
    approve: true
    merge-method: squash
```

Auto-merge Dependabot PR that matches title:

```yaml
- uses: remarkablemark/auto-merge@v1
  if: >-
    github.actor == 'dependabot[bot]' ||
    startsWith(github.event.pull_request.title, 'build(deps-dev): bump ')
  with:
    approve: true
    merge-method: squash
```

See [action.yml](action.yml)

## Permissions

This workflow requires the permissions:

```yaml
permissions:
  contents: write
  pull-requests: write
```

## Inputs

### `merge-method`

**Optional**: The merge method: `merge`, `squash`, or `rebase`. Defaults to `merge`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    merge-method: squash
```

### `pull-request`

**Optional**: The pull request number. Defaults to `${{ github.event.pull_request.number }}`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    pull-request: 42
```

### `approve`

**Optional**: Approve the PR before enabling auto-merge. Defaults to `false`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    approve: true
```

> [!NOTE]
>
> GitHub doesn't allow users to approve their own pull requests. If the workflow runs under the PR author's account, the approval step will be skipped.

### `token`

**Optional**: GitHub token. Defaults to `${{ github.token }}`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    token: ${{ secrets.MY_TOKEN }}
```

### `repository`

**Optional**: GitHub repository. Defaults to `${{ github.repository }}`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    repository: owner/repo
```

## License

[MIT](LICENSE)
