# setup-verible

This action downloads a prebuilt [Verible](https://github.com/chipsalliance/verible) from [daxzio/verible-package](https://github.com/daxzio/verible-package) and adds it to `PATH`. The job that uses it does not compile Verible.

Supported runners: **Ubuntu 24.04** and **Ubuntu 26.04** (including **`ubuntu-latest`** while that label points at 26.04). By default the action downloads the tarball named for the runner’s `VERSION_ID` (`verible-ubuntu-26.04.tar.gz` or `verible-ubuntu-24.04.tar.gz`). Both assets are the upstream static Linux build.

```yaml
name: Check
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: daxzio/setup-verible@v1
      - run: verible-verilog-lint --version
```

Pin a release with `version`. The default is the latest package release.

```yaml
- uses: daxzio/setup-verible@v1
  with:
    version: "v0.0-4306-g230db676"
```

## Tags

| Tag | Upstream |
|-----|----------|
| `v0.0-4306-g230db676` | [verible v0.0-4306-g230db676](https://github.com/chipsalliance/verible/releases/tag/v0.0-4306-g230db676) |
