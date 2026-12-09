# DDN-RedClient

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Version 4.0.25** · 2026-12-09 · **Phase 3** · see [CHANGELOG.md](CHANGELOG.md)

Portable client for **DDN Infinia**: realm administration, S3 browse and transfer, cluster monitoring, and S3 load generation — as a CLI (`redclient`) and a desktop window (`redclient gui`).

## Prerequisites

RedClient is a **demo / operations client for an already-installed Infinia system**. It does not install, bootstrap, or define the cluster for you.

Before you can use it, finish Infinia configuration and installation at least through:

- A **defined, functioning cluster** on the realm
- A working **`realm_admin`** login (password known) against that realm’s RED API URL
- **Network reachability** from the RedClient host to the realm endpoint **and** to the Infinia cluster nodes (DNS or hosts-file resolution for node names and tenant S3 vhosts such as `{tenant}.s3`)

Until those are in place, `redclient` / `redclient gui` cannot log in, provision tenants, browse S3, or run load gen. After that baseline, save the realm account (`redclient account add realm` or the GUI login) and continue with `redclient help start`.

## Download

Installers for Linux, Windows, and macOS are published on this repository’s **Releases** page (not in the git tree). Pick the asset that matches both your **OS** and your **CPU**.

### Which Linux file?

| Your machine | Debian / Ubuntu | RHEL / Rocky |
| --- | --- | --- |
| Intel / AMD **x86_64** | `red-demo-client_*_amd64.deb` | `red-demo-client-*.x86_64.rpm` |
| Arm **aarch64** | `red-demo-client_*_arm64.deb` | `red-demo-client-*.aarch64.rpm` |

Same CPU, different package name: Debian uses `amd64` / `arm64`; RPM uses `x86_64` / `aarch64`.

| Platform | Asset | Notes |
| --- | --- | --- |
| Debian / Ubuntu | `.deb` above | Ubuntu **24.04+** / Debian **12+** when frozen on 24.04 |
| RHEL / Rocky | `.rpm` above | RHEL/Rocky **9+** when frozen on that baseline |
| macOS | `red-demo-client_*_macos-arm64.zip` or `*_macos-x86_64.zip` | Match the Mac CPU |
| Windows | `red-demo-client_*_windows-amd64.zip` | 64-bit Windows |

Linux packages need **glibc ≥ the freeze host** (not a specific kernel). See **[INSTALL.md](INSTALL.md)** for install commands, upgrades, and the full matrix. After install: `redclient help platforms`.

## License

This project is licensed under the [MIT License](LICENSE).

## Security

To report a vulnerability, see **[SECURITY.md](SECURITY.md)**.

**Maintainer:** Norman St.Pierre — nstpierre@ddn.com · norman.stpierre@gmail.com

## Changelog

Release history: [CHANGELOG.md](CHANGELOG.md).
