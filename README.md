# dotnet-nativeaot-builder

Minimal Docker builder images with .NET 11 SDK, `clang`, `zlib`, and `git` built on Ubuntu 22.04 (`glibc 2.35`) and Alpine 3.21 (`musl`) for compiling portable Linux NativeAOT binaries.

## Why?

On Linux, .NET NativeAOT binaries dynamically link against the host `glibc`. A binary compiled on a newer distribution (e.g. Ubuntu 24.04 / 26.04) will fail to run on older systems (`GLIBC_2.xx not found`). Since Microsoft does not publish `.NET 11` SDK images for older LTS bases like Ubuntu 22.04 or Debian 12, these images provide a reproducible build environment targeting older `glibc` versions.

Images are rebuilt weekly to include OS security updates and the latest `.NET 11.0.x` SDK patch releases.

## Available Tags

| Tag | Base Image | C Library | Target Compatibility |
| --- | --- | --- | --- |
| `11.0-ubuntu22.04`, `11.0` | `ubuntu:22.04` | `glibc 2.35` | Ubuntu 22.04+, Debian 12+, RHEL 9+ (`linux-x64`) |
| `11.0-alpine` | `alpine:3.21` | `musl` | Alpine / musl-based containers (`linux-musl-x64`) |

Registry: `ghcr.io/codebasepulse/dotnet-nativeaot-builder`

## Usage

### Docker

```bash
docker run --rm \
  -v "$PWD:/src" \
  -w /src \
  ghcr.io/codebasepulse/dotnet-nativeaot-builder:11.0-ubuntu22.04 \
  dotnet publish src/MyApp/MyApp.csproj \
    -c Release \
    -r linux-x64 \
    -p:PublishAot=true \
    -o /src/publish
```

### Podman (with SELinux `:Z` and NuGet cache mount)

```bash
podman run --rm \
  -v "$PWD:/src:Z" \
  -v "$HOME/.nuget/packages:/root/.nuget/packages:Z" \
  -w /src \
  ghcr.io/codebasepulse/dotnet-nativeaot-builder:11.0-ubuntu22.04 \
  dotnet publish src/MyApp/MyApp.csproj \
    -c Release \
    -r linux-x64 \
    -p:PublishAot=true \
    -o /src/publish
```

## Installed Tools

- `.NET 11.0 SDK` (`DOTNET_CLI_TELEMETRY_OPTOUT=1`, `DOTNET_NOLOGO=1`)
- `clang`
- `zlib1g-dev`
- `git` (with `safe.directory '*'` configured for mounted workspaces)
- `curl`, `ca-certificates`
