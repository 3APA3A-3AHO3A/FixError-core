<div align="center">

<img src="docs/logo.png" width="96" alt="FixError">

# FixError-core

Ядро VPN-клиента FixError: исходники с нашими правками и готовые сборки.

[English](README.en.md) · [Приложение](https://github.com/3APA3A-3AHO3A/FixError-releases) · [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core)

<br>

<a href="https://github.com/3APA3A-3AHO3A/FixError-core/releases"><img alt="Сборки ядра" src="https://img.shields.io/github/v/release/3APA3A-3AHO3A/FixError-core?style=for-the-badge&label=сборки&color=0FB37A"></a>
&nbsp;
<a href="LICENSE"><img alt="GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-3d4450?style=for-the-badge"></a>

</div>

## Что здесь

- **Ядро** [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core), форк mihomo, закреплённый по тегу и коммиту (`core/VERSION`).
- **Наши правки** в `patches/`: TUN на Android без чтения системного списка пакетов.
- **Сборки** для Android (arm64, armv7, x86_64), Windows (x64, arm64) и Linux (x64) в релизах `core-…`, с архивом исходников и `SHA256SUMS`.

Сборки делаются здесь же, в GitHub Actions, и воспроизводимы: тот же коммит даёт те же файлы. Приложение запускает ядро отдельным процессом.

## Лицензия

[GPL-3.0](LICENSE). Ядро — работа авторов [mihomo](https://github.com/MetaCubeX/mihomo) и [Prizrak-Core](https://github.com/legiz-ru/Prizrak-Core). Приложение FixError — отдельная закрытая программа.

<details>
<summary>Собрать самому</summary>

```bash
scripts/build-core.sh dist    # git, Go 1.26+, для Android — NDK
```

</details>
