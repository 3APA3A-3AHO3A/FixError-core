<div align="center">

<img src="docs/logo.png" width="96" alt="FixError">

# FixError-core

The core of the FixError VPN client: source with our patches and ready builds.

[Русский](README.md) · [App](https://github.com/3APA3A-3AHO3A/FixError-releases) · [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core)

<br>

<a href="https://github.com/3APA3A-3AHO3A/FixError-core/releases"><img alt="Core builds" src="https://img.shields.io/github/v/release/3APA3A-3AHO3A/FixError-core?style=for-the-badge&label=builds&color=0FB37A"></a>
&nbsp;
<a href="LICENSE"><img alt="GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-3d4450?style=for-the-badge"></a>

</div>

## What's here

- **The core** [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core), a mihomo fork pinned by tag and commit (`core/VERSION`).
- **Our patches** in `patches/`: TUN on Android without reading the system package list.
- **Builds** for Android (arm64, armv7, x86_64), Windows (x64, arm64) and Linux (x64) in `core-…` releases, with a source archive and `SHA256SUMS`.

Builds are made right here in GitHub Actions and are reproducible: the same commit gives the same files. The app runs the core as a separate process.

## License

[GPL-3.0](LICENSE). The core is the work of the [mihomo](https://github.com/MetaCubeX/mihomo) and [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core) authors. The FixError app is a separate closed-source program.

<details>
<summary>Build it yourself</summary>

```bash
scripts/build-core.sh dist    # git, Go 1.26+, NDK for Android
```

</details>
