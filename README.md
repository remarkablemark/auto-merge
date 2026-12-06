# auto-merge

[![GitHub Release](https://img.shields.io/github/v/release/remarkablemark/auto-merge)](https://github.com/remarkablemark/auto-merge/releases)
[![test](https://github.com/remarkablemark/auto-merge/actions/workflows/test.yml/badge.svg)](https://github.com/remarkablemark/auto-merge/actions/workflows/test.yml)
[![lint](https://github.com/remarkablemark/auto-merge/actions/workflows/lint.yml/badge.svg)](https://github.com/remarkablemark/auto-merge/actions/workflows/lint.yml)

🔀 Enables GitHub auto-merge for a pull request.

## Quick Start

```yaml
on: push
jobs:
  auto-merge:
    runs-on: ubuntu-latest
    steps:
      - name: Auto-merge PR
        uses: remarkablemark/auto-merge@v1
```

## Usage

**Basic:**

```yaml
- uses: remarkablemark/auto-merge@v1
```

See [action.yml](action.yml)

## Inputs

### `version`

**Optional**: The version. Defaults to `1.2.3`:

```yaml
- uses: remarkablemark/auto-merge@v1
  with:
    version: 1.2.3
```

## License

[MIT](LICENSE)
