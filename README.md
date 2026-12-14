# Clay Graph GitHub Actions (`claygraph/actions`)

[![CI](https://github.com/claygraph/actions/actions/workflows/ci.yml/badge.svg)](https://github.com/claygraph/actions/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Reusable GitHub Actions for building, validating, and checksum-stamping native C++20 extensions for Clay Graph across Windows, Linux, and macOS.

## Actions

- **`claygraph/actions/build-plugin@main`** — Fetches `claygraph/clay-sdk`, installs `glslangValidator` if shaders are present, compiles the C++20 extension + SPIR-V shaders, and generates `checksums.json`.
- **`claygraph/actions/validate-plugin@main`** — Validates `clay-plugin.json` v2 manifest fields, built native library artifacts, and SPIR-V shader magic headers (`0x07230203`).

## Example Workflow

```yaml
jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: claygraph/actions/build-plugin@main
        with:
          plugin-dir: "."
          sdk-ref: "main"
      - uses: claygraph/actions/validate-plugin@main
        with:
          plugin-dir: "."
```
