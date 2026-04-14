# ci-workflows

Reusable GitHub Actions workflows for 48Nauts projects.

## Available Workflows

| Workflow | Stack | Checks |
|----------|-------|--------|
| `rust-ci.yml` | Rust / Tauri | clippy, fmt, test, cargo audit |
| `python-ci.yml` | Python | ruff lint, ruff format, mypy (opt), pytest |
| `node-ci.yml` | Node / Bun | eslint, typecheck, build, test |

## Usage

Create `.github/workflows/ci.yml` in your repo:

### Rust / Tauri project

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    uses: 48Nauts-Operator/ci-workflows/.github/workflows/rust-ci.yml@main
    with:
      working-directory: src-tauri
      tauri: true
```

### Python project

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    uses: 48Nauts-Operator/ci-workflows/.github/workflows/python-ci.yml@main
    with:
      python-version: "3.11"
      run-mypy: true
```

### Node / Bun project

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    uses: 48Nauts-Operator/ci-workflows/.github/workflows/node-ci.yml@main
    with:
      package-manager: bun
      test-command: "bun test"
```

## Inputs

See each workflow file for available inputs and defaults.
