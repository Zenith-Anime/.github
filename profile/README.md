<p align="center">
  <a href="https://zenith-anime.pages.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
      <img alt="Zenith" src="./assets/banner-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://zenith-anime.pages.dev">Website</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Zenith-Anime/app/releases">Releases</a>
  &nbsp;&middot;&nbsp;
  <a href="https://zenith-anime.github.io/sdk/">SDK Docs</a>
  &nbsp;&middot;&nbsp;
  <a href="https://zenith-anime.pages.dev/branding">Branding</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Zenith-Anime/app/issues">Issues</a>
</p>

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.webp">
    <img alt="Zenith desktop interface" src="./assets/hero-dark.webp" width="92%">
  </picture>
</p>

## Repositories

| Repository | Description | Links |
| :--- | :--- | :--- |
| **[app](https://github.com/Zenith-Anime/app)** | Zenith client for Android, Android TV, Linux, Windows, and macOS. Built with Kotlin Multiplatform, Compose Multiplatform, and `libmpv`. | [Releases](https://github.com/Zenith-Anime/app/releases) · [Issues](https://github.com/Zenith-Anime/app/issues) |
| **[sdk](https://github.com/Zenith-Anime/sdk)** | Official TypeScript Provider SDK (`@zenith-anime/sdk`), `zenith-sdk` CLI, starter template, and documentation for `.zpk` plugins. | [Docs](https://zenith-anime.github.io/sdk/) · [npm](https://www.npmjs.com/package/@zenith-anime/sdk) |

## Architecture

- **Playback engine**: `libmpv` with GPU shader support and cross-platform hardware acceleration.
- **UI**: Shared Compose Multiplatform interface across mobile, TV, and desktop.
- **Plugins**: Portable `.zpk` packages written in TypeScript using `@zenith-anime/sdk` and executed inside an isolated QuickJS runtime pool.

## Brand & License

Official marks, color tokens (`#72FF30`, `#34D399`, `#080808`, `#F6F6F3`), and typography guidelines live at [zenith-anime.pages.dev/branding](https://zenith-anime.pages.dev/branding).

Released under the [MIT License](https://github.com/Zenith-Anime/app/blob/main/LICENSE).
