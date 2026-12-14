# Setup NPL

GitHub Action to install and configure the [NPL](https://github.com/kimmywork/npl) programming language toolchain (`npl`, `nplc`, `npli`, and `nplup`) in GitHub Actions workflows.

By default, it installs any missing build dependencies (`cmake`, `ninja`, `git`, `curl`, C compiler), fetches `nplup`, builds the latest `master` toolchain from the verified bootstrap SSA seed, caches the result by resolved commit SHA, and adds NPL to `PATH`.

## Usage

### Basic (latest `master`)

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: npl-lang/setup-npl@v1
      - run: npl --locked test
```

### Pin a specific version (tag or branch)

Use the `version` input to pass an `nplup` selector (`master`, `tag/<name>`, `branch/<name>`, or a bare version tag like `v0.1.0`):

```yaml
- uses: npl-lang/setup-npl@v1
  with:
    version: tag/v0.1.0 # or simply 'v0.1.0' or 'branch/my-feature'
```

### Build and test a project

```yaml
name: Build & Test

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: npl-lang/setup-npl@v1
        with:
          version: master
      - run: npl --locked test
      - run: npl --locked build
```

## Inputs

| Input | Description | Default |
| --- | --- | --- |
| `version` | `nplup` selector: `master`, `tag/<name>`, `branch/<name>`, or a bare tag like `v0.1.0`. | `master` |
| `npl-home` | Custom `NPL_HOME` directory. | `~/.npl` |
| `repository` | Custom Git repository URL (`NPLUP_REPOSITORY`). | `https://github.com/kimmywork/npl.git` |
| `nplup-url` | Custom download URL for `nplup` (`NPLUP_URL`). | `https://raw.githubusercontent.com/kimmywork/npl/master/tools/nplup` |
| `install-deps` | Automatically install missing host tools (`cmake`, `ninja`, `git`, `curl`, `gcc`) on Linux/macOS. | `true` |
| `cache` | Cache the compiled toolchain in GitHub Actions cache keyed by OS, arch, selector, and commit SHA. | `true` |

## Outputs

| Output | Description |
| --- | --- |
| `npl-home` | Resolved `NPL_HOME` path. |
| `toolchain-path` | Path to the active toolchain (`nplup show`). |
| `npl-version` | Output of `npl --version`. |
| `cache-hit` | Whether the toolchain was restored from cache (`true` or `false`). |

## Documentation

See the [NPL Getting Started Guide](https://npl.kimmy.fun/guide/getting-started.html) for full details on `nplup` and the `npl` CLI.

## License

[MIT](LICENSE)
