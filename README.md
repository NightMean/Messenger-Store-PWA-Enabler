<div align="center">
  <h1>Messenger Store PWA Enabler</h1>
  <p>A lightweight Tampermonkey userscript that force-enables full PWA mode for Messenger on Microsoft Edge.</p>
</div>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
</p>

## Overview

When running Facebook Messenger installed through the Microsoft Store on Windows via Microsoft Edge, the application appends `__pwa=1` to the URL. This parameter can limit standard PWA functionality or force degraded web wrappers.

This userscript intercepts navigation at document start, resets `__pwa` to `0`, and restores the full progressive web application interface.

## Features

- Fast execution: Runs at `document-start` before DOM construction to avoid visual flickers or delayed redirects.
- Universal domain matching: Intercepts all subdomains under `messenger.com`.
- Minimal footprint: Pure native JavaScript with zero external libraries.

## Requirements

A compatible userscript manager extension installed in Microsoft Edge or Chromium:
- [Tampermonkey](https://www.tampermonkey.net/)
- [Violentmonkey](https://violentmonkey.github.io/)

## Installation

1. Install a userscript manager in your browser.
2. Open [`messenger-store-pwa-enabler.user.js`](https://raw.githubusercontent.com/NightMean/Messenger-Store-PWA-Enabler/main/messenger-store-pwa-enabler.user.js) in your browser.
3. Confirm the installation in your userscript manager prompt.

## Usage

1. Launch your installed Messenger PWA application or navigate to `https://www.messenger.com/`.
2. The userscript automatically detects and clears the `__pwa=1` query parameter from the URL.

## Support this project

<p align="center"><sub><sub>
  <a href="https://github.com/sponsors/NightMean"><img src="https://raw.githubusercontent.com/NightMean/NightMean/main/assets/sponsors/sponsor-github.png" width="184" height="37" alt="Sponsor NightMean on GitHub"></a>
  <a href="https://www.buymeacoffee.com/nightmean"><img src="https://raw.githubusercontent.com/NightMean/NightMean/main/assets/sponsors/sponsor-buy-me-a-coffee.png" width="132" height="37" alt="Buy me a coffee"></a>
  <a href="https://ko-fi.com/nightmean"><img src="https://raw.githubusercontent.com/NightMean/NightMean/main/assets/sponsors/sponsor-ko-fi.png" width="184" height="37" alt="Support me on Ko-fi"></a>
</sub></sub></p>

## License

This project is licensed under the [MIT License](LICENSE).
