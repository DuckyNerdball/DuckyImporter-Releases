# DuckyImporter

Extra game mounts for [s&box](https://sbox.game): play around with content from games you own inside s&box.

| Game | Engine | What works |
| --- | --- | --- |
| [POOLS](https://store.steampowered.com/app/2663530) | Unity | All chapters as maps, lighting, water, sound, physics props |
| [Playrooms](https://store.steampowered.com/app/5037510) | Unity | Main level as a map with lighting (no sound or props yet) |

## Install

1. Own the game on Steam and have it installed.
2. Switch s&box to the **staging** branch: Steam > s&box > Properties > Betas > staging.
3. Download `DuckyImporter_<date>.zip` from [Releases](../../releases/latest) and unzip it.
4. Close s&box, run `DuckyImporter.exe` and click **Install mounts**.
5. Start s&box, open **Mounted Games** and turn the games on.

**Remove mounts** in the app takes them out again.

## Good to know

- No game files are included. The mounts read the games from your own install.
- The mounts are built for one s&box staging build. An s&box update can break them until a new release is out.
- In multiplayer everyone needs the same release.
- The exe is not code signed, so Windows SmartScreen will warn about it.
- Not affiliated with or endorsed by Facepunch, Unity Technologies, Tensori or Two Pixels.

Third-party notices: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)