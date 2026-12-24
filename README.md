# RANSAC's Rift Arena

RANSAC's Rift Arena is a fast, low-poly arena shooter for offline play and local multiplayer. Chain dodges and Rift Beacon teleports, race for pickups, or switch to a team mode. The game favors responsive controls and readable arenas over high-end effects. No account or internet connection is required to play after installation.

## Game modes

| Mode | What to do |
| --- | --- |
| **Deathmatch** | Fight for the highest score. Play with bots, host on LAN, or practice solo. |
| **Capture the Flag** | Bring the opposing flag back to base while defending your own. |
| **Bombing Run** | Contest a ball at midfield. Throw it into the enemy goal for 3 points or carry it through for 7 and respawn after 5 seconds. Ball carriers can't fire ordinary weapons or teleport. |
| **Vehicle CTF** | Play Capture the Flag on larger maps with a fast bike, a turret buggy, a tank, a hover skimmer, and a flyer. Flag carriers can ride as passengers with a teammate driving but can't drive or man a turret. |
| **Firefight** | Join one co-op squad against monster waves. Survive three rounds of five waves without reaching 10 shared team deaths. |
| **Test Your Sight** | Practice aim offline in a 20-target drill. Get a score for accuracy and fast reactions, and share personal bests the next time you join a LAN match. |

## Features

- **Local multiplayer:** Up to eight human players, including the host. Optional bots fill a roster of up to 16 and make room for humans who join. In Firefight, all humans are on the same team against the monsters.
- **Configurable bots:** Twenty difficulty levels, from Newbie to Godlike. Set team counts and orders independently and adjust them mid-match.
- **Movement and arena pickups:** Directional dodge, Rift Beacon teleportation, an enemy grapple, launch pads, and glider, speed, and damage pickups.
- **Your controls:** Keyboard and mouse, controller remapping, and classic or twin-stick Android touch controls. Mouse sensitivity can be adjusted mid-match. Controller rumble and phone vibration are separate settings.
- **Performance options:** Change 3D render resolution independently of the HUD. Android adapts to the active screen when the usable display area changes.
- **Match customization:** Custom display names, LAN leaderboard sync, team colors, and a friendly fire toggle. Eliminations use a digital dissolve, with no blood or gore.

## Get the playtest

The v0.10.18 preview is available for Android, Linux and Windows. Use matching v0.10.18 packages for LAN play.

| Platform | Download |
| --- | --- |
| **Android** | [Signed APK](https://github.com/Ransac4987/ransacs-rift-arena/releases/download/v0.10.18-android-preview/Ransacs-Rift-Arena-v0.10.18-Android-Preview.apk). Installs separately as Rift Arena Preview; saves and settings are separate. |
| **Linux x86-64** | [AppImage](https://github.com/Ransac4987/ransacs-rift-arena/releases/download/v0.10.18-desktop-preview/Ransacs-Rift-Arena-v0.10.18-Linux-x86_64.AppImage). Make executable and launch. |
| **Windows x86-64** | [Portable ZIP](https://github.com/Ransac4987/ransacs-rift-arena/releases/download/v0.10.18-desktop-preview/Ransacs-Rift-Arena-v0.10.18-Windows-x86_64.zip). Extract it and keep the game data file with the executable. |

Release notes and checksums: [Android Preview](https://github.com/Ransac4987/ransacs-rift-arena/releases/tag/v0.10.18-android-preview) · [Linux & Windows Preview](https://github.com/Ransac4987/ransacs-rift-arena/releases/tag/v0.10.18-desktop-preview).

Open **LAN** from the title screen. On the same local network, choose **Host LAN** on one device and **Find nearby games** on the others. If discovery doesn't find the match, enter the host's local IPv4 address and select **Join LAN**.

**Network security:** Use trusted LANs. Version 0.10.18 uses UDP port 25985 for local discovery and match traffic. Do not forward this port on your router or expose it to the public Internet. Only allow the needed game traffic on trusted private networks.

**Playtest status:** Native Windows launch, Windows-to-Android LAN play, and physical-device performance still need hardware testing. The Windows playtest is unsigned.
