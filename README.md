# Reproducible Windows x64 TDLib JSON Build

This public repository qualifies a standard GitHub-hosted Windows x64 runner for a future reproducible build of TDLib's JSON interface.

## Frozen inputs

- TDLib source: https://github.com/tdlib/td
- TDLib commit: `022d60202e446ad1287b9fb68e687c8a0760788b`
- vcpkg source: https://github.com/microsoft/vcpkg
- vcpkg commit: `bc3512a509f9d29b37346a7e7e929f9a26e66c7e`

## Current scope

The current workflow performs resource and toolchain measurements only on the explicit `windows-2025` runner image. It does not acquire either frozen source, install dependencies, compile, link, or produce a DLL.

The repository contains public build-recipe material only. Runtime data and private application data are outside its boundary.
