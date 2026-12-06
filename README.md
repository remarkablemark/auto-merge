# auto-merge

[![GitHub Release](https://img.shields.io/github/v/release/remarkablemark/auto-merge)](https://github.com/remarkablemark/auto-merge/releases)
[![test](https://github.com/remarkablemark/auto-merge/actions/workflows/test.yml/badge.svg)](https://github.com/remarkablemark/auto-merge/actions/workflows/test.yml)
[![lint](https://github.com/remarkablemark/auto-merge/actions/workflows/lint.yml/badge.svg)](https://github.com/remarkablemark/auto-merge/actions/workflows/lint.yml)

🔀 Enables GitHub auto-merge for a pull request.

> [!NOTE]
>
> If you see the error:
>
> ```
> GraphQL: Resource not accessible by integration (enablePullRequestAutoMerge)
> ```
>
> Enable **Settings** > **General** > **Allow auto-merge**

## Quick Start

```yaml
on: pull_request
jobs:
  auto-merge:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - name: Auto-merge PR
        uses: remarkablemark/auto-merge@v1
```

## Usage

Auto-merge PR:

```yaml
- uses: remarkablemark/auto-merge@v1
```

See [action.yml](action.yml)

## Permissions

This workflow requires the permissions:

```yaml
permissions:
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

### `github-token`

**Optional**: GitHub token. Defaults to `${{ github.token }}`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    github-token: ${{ secrets.MY_TOKEN }}
```

### `github-repository`

**Optional**: GitHub repository. Defaults to `${{ github.repository }}`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    github-repository: owner/repo
```

## License

[MIT](LICENSE)
