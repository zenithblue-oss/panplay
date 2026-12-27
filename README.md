<p align="center"><img src="docs/panplay-logo-512.png" width="128" alt="PanPlay logo"></p>

<h1 align="center">PanPlay</h1>

<p align="center">
  Play Windows games on Android phones and tablets with a Mali GPU.<br>
  Wine, DXVK and vkd3d-proton, with the open <a href="https://github.com/zenithblue-oss/panvk-kbase-android">Mesa PanVK driver</a> built in.
</p>

<p align="center"><a href="https://ko-fi.com/zenithblue"><img src="https://img.shields.io/badge/Ko--fi-Support%20this%20project-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support this project on Ko-fi"></a></p>

<p align="center">
  <a href="https://github.com/zenithblue-oss/panplay/releases/latest"><img src="https://img.shields.io/github/v/release/zenithblue-oss/panplay?style=flat-square&label=PanPlay&logo=android&logoColor=white" alt="Latest PanPlay release"></a>
  <a href="https://t.me/+E-NhUATmkqE5ODg1"><img src="https://img.shields.io/badge/Telegram-Join%20testers-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Join the Telegram testers group"></a>
  <img src="https://img.shields.io/badge/Direct3D-8%20to%2012-555?style=flat-square" alt="Direct3D 8 to 12">
</p>

<table>
<tr>
<td align="center" width="33%"><img src="https://raw.githubusercontent.com/zenithblue-oss/panvk-kbase-android/main/docs/releases/1.4.0/panplay-stores.png" width="260" alt="Stores: Steam, GOG, Epic"><br><sub>Stores: Steam, GOG, Epic *</sub></td>
<td align="center" width="33%"><img src="https://raw.githubusercontent.com/zenithblue-oss/panvk-kbase-android/main/docs/releases/1.4.0/panplay-in-game-menu.jpg" width="260" alt="In-game menu: touch controls"><br><sub>In-game menu: touch controls</sub></td>
<td align="center" width="33%"><img src="https://raw.githubusercontent.com/zenithblue-oss/panvk-kbase-android/main/docs/releases/1.4.0/panplay-test-page.png" width="260" alt="Page of a game or test"><br><sub>Page of a game or test</sub></td>
</tr>
</table>

\* Demo data. All pictures are from test builds of 1.4.0.

## Features

- **Stores:** sign in to Steam, Epic and GOG, download your Windows games and start them, Steam games also without the Steam window. Or add any Windows game or `.exe` yourself.
- **In-game menu:** FPS limit, display, controls and performance in a small panel beside the game.
- **Controls:** touch layouts that you can edit, import and export, and up to four controllers.
- **Performance overlay:** FPS with a graph, CPU, RAM, swap, GPU load and battery temperature.
- **Frame generation (experimental):** 2x to 4x as many pictures, off by default. It needs Vulkan 1.3 in the phone's own driver.
- **Game requirements:** installs .NET (Wine Mono), OpenAL, PhysX, Visual C++ and DirectX files from their makers.
- **Component versions:** choose DXVK, vkd3d-proton, FEX, Box64 and Proton for all games or for one.
- **Built-in tests:** 3D scenes for Direct3D 8 to 12.
- **15 languages:** English and 14 machine translations.

## Graphics

| Games with | Run through |
|---|---|
| Direct3D 8, 9, 10, 11 | DXVK, or WineD3D with Zink |
| Direct3D 12 | vkd3d-proton, feature levels 11_0 to 12_1 with driver 27.0.0 |
| OpenGL | Mesa Zink |

## Tested GPUs

Version 1.4.1 has driver [Mesa PanVK 27.0.0](https://github.com/zenithblue-oss/panvk-kbase-android/releases/tag/panvk-kbase-v27.0.0) built in, the same as 1.4.0. The built-in tests ran on these GPUs, most of them with test builds of 1.4.0:

| Mali generation | GPU |
|---|---|
| v7 | Mali-G52 |
| v9 | Mali-G57 |
| v10 | Mali-G610, [tested by a user](https://github.com/zenithblue-oss/panvk-kbase-android/issues/84) |
| v11 | Mali-G615 |
| v12 | Immortalis-G720 |
| v13 | Immortalis-G925 |
| v14 | Mali-G1-Ultra |

The driver also supports v6, but this version is not tested there. Details are in the [test results](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/releases/panplay-1.4.0-details.md#tested).

## Install

1. Download the APK from the [latest release](https://github.com/zenithblue-oss/panplay/releases/latest). You need Android 10 or newer, arm64, and a Mali GPU.
2. Install it. An update over an older version keeps your games and containers.
3. Add a game or sign in to a store, then start it.

To check your GPU first, use [PanProbe](https://github.com/zenithblue-oss/panprobe).

## Good to know

- **Stores:** PanPlay is not made or approved by Valve, Epic or GOG. They could limit your account, so you use the stores at your own risk. Games with anti-cheat may not start, and online play could get you banned.
- **Frame generation** can show ghosting, most of all at a low frame rate.
- **[Known issues](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/releases/panplay-1.4.0-details.md#known-issues)** · **[Changelog](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/CHANGELOG.md)**

## Help us test

After a run, open the session logs and tap **Send to cloud** or **Share as ZIP**. Send the link or ZIP to the [Telegram group](https://t.me/+E-NhUATmkqE5ODg1) or open an [issue](https://github.com/zenithblue-oss/panplay/issues), with the game, your GPU, the FPS and what went wrong.

## Source and build

> [!NOTE]
> The code in this repository is version 1.2.7. The current code is in [`apps/panvk-launcher`](https://github.com/zenithblue-oss/panvk-kbase-android/tree/main/apps/panvk-launcher) of the driver repository.

How to build it is in the [development guide](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/DEVELOPMENT.md#2-build-panprobe--panplay-apks).

## License

MIT for this project's own code ([`LICENSE`](LICENSE)). The built-in X server is derived from [Winlator](https://github.com/brunodev85/winlator) and stays LGPL-2.1 ([`third_party/winlator/LICENSE`](third_party/winlator/LICENSE)). See [`NOTICE.md`](NOTICE.md) and the [notices of all components](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/apps/panvk-launcher/app/src/main/assets/components-NOTICE.txt). PanPlay builds on the work of many projects: see the [credits](https://github.com/zenithblue-oss/panvk-kbase-android#credits).
