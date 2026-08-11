# Reproducible Windows x64 TDLib JSON Build

This public repository qualifies and uses a standard GitHub-hosted Windows x64 runner for a reproducible build of TDLib's JSON interface.

## Frozen inputs

- TDLib source: https://github.com/tdlib/td
- TDLib commit: `022d60202e446ad1287b9fb68e687c8a0760788b`
- vcpkg source: https://github.com/microsoft/vcpkg
- vcpkg commit: `bc3512a509f9d29b37346a7e7e929f9a26e66c7e`

## Workflows

- `runner-preflight.yml` preserves the completed resource/toolchain qualification workflow.
- `build-tdlib.yml` acquires only the frozen official inputs, builds the shared Windows x64 Release `tdjson` target with conservative concurrency, verifies the runtime set, generates manifests and SHA-256 sums, creates GitHub provenance attestations, and uploads the verification bundle.

The repository contains public build-recipe material only. Runtime data and private application data are outside its boundary.
