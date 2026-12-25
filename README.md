<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/lina-symbol-dark.svg">
    <img src="docs/assets/lina-symbol.svg" alt="LINA butterfly symbol" width="120">
  </picture>
</p>

<h1 align="center">LINA OS</h1>

<p align="center">
  <b>A Linux computer with LINA built in.</b><br>
  Your world. One connected mind.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Sustainable%20Use-456FFF.svg" alt="License: Sustainable Use 1.0"></a>
  <a href="https://github.com/lina-system/lina-os/issues/1"><img src="https://img.shields.io/badge/status-exploration-orange.svg" alt="Status: Exploration"></a>
</p>

<p align="center">
  <a href="https://github.com/lina-system/lina">LINA</a> ·
  <a href="docs/definition.md">Definition</a> ·
  <a href="https://github.com/lina-system/lina-os/issues/1">Roadmap</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

LINA OS is a Linux distribution with [LINA](https://github.com/lina-system/lina) installed. You start at a desktop and use windows and a web browser as on any computer, with your agents close at hand.

> [!NOTE]
> **There is nothing to install yet.** LINA comes first, and LINA OS has no release date. To use LINA today, start with the [LINA install guide](https://github.com/lina-system/lina/blob/main/docs/operations/install.md); you do not need LINA OS for it.

## What it is meant to be

- **A normal computer first.** Your windows, apps and browser work the way you expect.
- **Familiar from the web app.** Moving between LINA in the browser and LINA OS should not feel like learning a new product.
- **Agents that can use the computer with you.** They open apps, organize files and change settings.
- **Hangul from the first login.** Korean input is set up from the start.

## Two ways to use it

| Mode | Where LINA runs | Who it is for |
| --- | --- | --- |
| **Client** | On a separate server that this computer connects to | Most people. This mode comes first. |
| **All-in-one** | On this computer, which is both the LINA server and your main OS | People who want everything on one machine |

## What lives here

This repository holds the OS layer only. LINA itself, including its web app, is developed in [lina-system/lina](https://github.com/lina-system/lina).

| Path | What lives here |
| --- | --- |
| [`docs/definition.md`](docs/definition.md) | Early technical definition, on top of [Omarchy](https://omarchy.org). It predates the two modes above and will be revised before work starts. |
| [`manifest/lina-os.toml`](manifest/lina-os.toml) | Format for pinning released components. Nothing is pinned yet. |
| [`profiles/`](profiles/) | Placeholders for the install profiles in the early definition |

## License and contributions

LINA OS is licensed under the Sustainable Use License 1.0 ([LICENSE](LICENSE)). You may use and modify it for your own internal business, non-commercial or personal use; you may not sell it or offer it as a service to others. Omarchy, LINA and the other components keep their own licenses.

See [CONTRIBUTING.md](CONTRIBUTING.md). Report a problem or an idea in this repository's [Issues](https://github.com/lina-system/lina-os/issues).
