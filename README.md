# Tales of the Abyss - Enhanced Widescreen

**Version 1.1** · PS2 / PCSX2 · USA

An enhanced 16:9 widescreen patch for Tales of the Abyss, with targeted camera-framing improvements to reduce visible scene edges and graphical artifacts.

[Download the latest release](https://github.com/TalesOfManiac/Tales-of-the-Abyss-Widescreen/releases/latest)

## Features

- 16:9 framing for gameplay, battles and the world map.
- Centered menus, text, cursors, radar charts and confirmation windows.
- Targeted camera corrections at selected positions in Tartarus, Daath, Keterburg, Grand Chokmah, Belkend and other locations.
- Tighter framing in selected doorways and corridors to keep scene edges out of view where possible.

## What's new in v1.1

- Improved camera framing in Akzeriuth Mine Shaft 14 on both track levels, including the switch, final bend and entrance.
- Camera correction around the lower spiral staircase bend.
- Fixed remaining scrollbar and title fragments when switching characters in the Status menu.

[Full v1.1 changelog and test details](https://github.com/TalesOfManiac/Tales-of-the-Abyss-Widescreen/releases/tag/v1.1)

## Compatibility and installation

For the original, unmodified North American PS2 edition in PCSX2. Serial **SLUS-21386**, game CRC **14FE77F7**.

1. Close the game and back up your previous widescreen patch outside the cheats folder. Extract `SLUS-21386_14FE77F7_16x9.pnach` into the PCSX2 cheats folder.
2. In the game's properties, enable cheats and select **Widescreen 16:9** under **Cheats**. Disable other widescreen codes for this game, including the built-in **Widescreen 16:9** entry under **Patches**.
3. Set the aspect ratio to 16:9, restart the game and load an ordinary in-game save.

The patch is standalone, or can be used with the separate [Improved 60 FPS Mod v1.1](https://github.com/TalesOfManiac/Tales-of-the-Abyss-60FPS/releases/tag/v1.1).

## Verification and limitations

Tested in PCSX2 2.9.271 in 16:9. The world-map camera and the English main and System menus were checked with the 60 FPS mod enabled. The Tartarus cabin and its menu were checked at the original frame rate with the 60 FPS mod disabled. Camera corrections apply to selected rooms, angles and story stages; some views may still reveal scene geometry edges, including the floor edge in the Tartarus cabin.

Please report issues with the PCSX2 version, game CRC, location and steps to reach the affected camera angle.

## Credits

Camera corrections and USA port by **TalesOfManiac**. The widescreen base draws on the community patch shipped with PCSX2. Black grid fix by **sergx12**. [PCSX2 patch source](https://github.com/PCSX2/pcsx2_patches/blob/main/patches/SLUS-21386_14FE77F7.pnach).

No game ROM or ISO is included.

[TalesOfManiac.pl](https://talesofmaniac.pl)
