# ZxModSwitch for LeviLauncher Android

## Introduction

ZxModSwitch is an in-game mod manager for [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android). It lets you turn your installed native mods on and off directly from the Mod Menu while you are in Minecraft, without closing your world or going back to the launcher. Your choices are saved to LeviLauncher automatically.

## Features

- **Toggle mods in-game:** Enable or disable installed native mods straight from **Mod Menu → ZxModSwitch**. No world reload or app restart is needed for most mods.
- **Full mod list:** Every imported mod appears in the list, including mods that are currently turned off.
- **Saved automatically:** Toggles are written back to LeviLauncher's mod configuration, so they stay on or off the next time you play.
- **Mod Menu modules stay in sync:** When you enable a mod that has its own modules, those modules appear in the Mod Menu. When you disable the mod, its modules are turned off and removed so no leftover entries remain.
- **Works with all kinds of native mods:** World, visual, performance, HUD, and utility mods go through the same switch, including mods with multiple modules.
- **Client-side only:** ZxModSwitch only manages mod enablement. It does not modify your worlds, saves, or game data.

## System Requirements

| Requirement | v1.0.3 |
| --- | --- |
| Platform | Android, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android with Preloader and Mod Menu |
| Minecraft Bedrock target | 1.26.71.1 |
| Side | Client only (singleplayer, Realms, and servers) |

## Installation

1. Install [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android/releases) with Preloader support.
2. Download `ZxModSwitch-1.0.3.mcmod` from [Releases](https://github.com/Zxwmwmwm/ZxModSwitch-LL-Android/releases) and import it through the launcher's mod manager.
3. Enable **ZxModSwitch**, then launch Minecraft 1.26.71.1.

## Usage

Open **Mod Menu → ZxModSwitch** in-game. Each installed mod is listed with a toggle. Turn a mod on to load it and show its modules, or off to disable it and clear its modules from the menu. Changes are saved automatically.

If a mod has never been staged by LeviLauncher before, turn it on in ZxModSwitch and restart Minecraft once so the launcher can prepare its files. Some mods install low-level game hooks during startup; their visual effects may still require a restart to fully clear, even after the mod is switched off.

## Troubleshooting

- **A mod's entry does not appear:** Make sure the mod is imported in LeviLauncher and has a valid `manifest.json` and `.so` file.
- **A newly enabled mod does not take effect yet:** Launch Levi Launcher with the mod once so LeviLauncher can stage the mod's files.
- **A mod's effects remain after disabling:** The mod installs startup hooks that are not removed by its own disable function. Restart the game to fully unload it.
- **Mod Menu modules are missing:** Toggle the parent mod off and back on in ZxModSwitch to re-register them.

When [reporting a bug](https://github.com/Zxwmwmwm/ZxModSwitch-LL-Android/issues), include your ZxModSwitch, Minecraft, and LeviLauncher versions, the affected mod, and steps to reproduce the issue.

## Credits & Acknowledgements

- **[Zxwmwmwm](https://github.com/Zxwmwmwm):** ZxModSwitch development.
- **[LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android):** Native mod support and the in-game Mod Menu.
