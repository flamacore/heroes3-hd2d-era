# Heroes3D for ERA

The adventure map, the battles and the towns of _Wake of Gods_ as living 3D scenes, with sunlight, real shadows, moving water, rolling fog of war,
volcanoes that smoke, sieges with real castles, ray tracing and DLSS. Every creature, hero, town and map object is still the picture its artists painted.
It only changes the picture: rules, maps and saves stay as they are.

This repository holds the finished mod for the **ERA Mod Browser**. The source code, the full list of features and the version for _Complete_ and
_Horn of the Abyss_ are at [flamacore/heroes3-hd2d](https://github.com/flamacore/heroes3-hd2d).

## Install

**Used our installer in this game before?** Run it once more and click *Remove* first. Otherwise the copy in the game folder is the one that runs.

1. In the Heroes Launcher, open **ERA > Mod Browser** and install **Heroes3D**. By hand: download this repository as a zip and unpack it as
   `Mods\Heroes3D` in your ERA folder, so that `mod.json` is right inside `Heroes3D`.
2. Switch the mod on in the **Mod Manager** and start the game. HD Mod can stay in any graphics mode.

**The game doesn't start at all?** Look in the Mod Manager first: after a new installation the mod can be switched off. If HD Mod was set to
*32-bit DirectDraw* for an earlier version of this mod, the game may not start without it. Switch the mod on, or choose another graphics mode in
`HD_Launcher.exe`.

### Optional: DLSS and FSR

Press **Ctrl+O** in the game and click the button at the top: **Get NVIDIA DLSS** (RTX cards) or **Get AMD FSR** (other cards). It downloads the files once
from NVIDIA's or AMD's own GitHub page and switches them on right away. They belong to NVIDIA and AMD, so they can't be included in the mod.

They are kept in `Runtime\Heroes3D` in the game folder, together with your settings (`h3hd.ini`), so an update of the mod removes neither. To do it by
hand, put these into `Runtime\Heroes3D`:

- **NVIDIA RTX cards:** `nvngx_dlss.dll` from [NVIDIA's DLSS repository](https://github.com/NVIDIA/DLSS) (`lib/Windows_x86_64/rel`)
- **Other cards:** `amd_fidelityfx_loader_dx12.dll` and `amd_fidelityfx_upscaler_dx12.dll` from the
  [AMD FSR SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (`Kits/FidelityFX/signedbin`, version 2.4)

### Optional: DLSS 5 (unofficial)

NVIDIA offers no download of its DLSS 5 file, `nvngx_dlssnr.dll`, so the mod can't include it or get it for you. If you have a copy, press **Ctrl+O** during a game and
click **Add DLSS 5 file...** under *Picture*: pick the file, read the short notice and say yes. The mod copies it into `Runtime\Heroes3D` and switches DLSS 5 on.

The notice also says whether NVIDIA's signature on your copy is intact. Copies made for cards older than the RTX 50 series are changed files: only use one if you trust
the place you got it from, and at your own risk.

> [!IMPORTANT]
> **AI Disclosure:** No generative AI model was used in any process. I actually have rejected a few pull requests that have added AI upscaling. Shaders & tech art work is my own (which is the whole thing here). I have 15+ years of experience in the industry and counting. It's a little bit disheartening to see my own work labelled AI. I of course use Claude to help me code & especially handle boilerplate code like deep engine hooks or just copying my shaders that have existed long before AI has to the project. I also use it for Matrix math for the camera for example but what it needs definitely comes from me. Nothing is designed by AI. Everything is solely my design, my intention and my art direction. Like it or not, that's another discussion but know that every bit there is intention. Not AI dark magic.

## In the game

| Key | |
|---|---|
| **Ctrl+O** | all settings |
| **Ctrl+Shift+O** | HD off and on, to compare |
| **Ctrl+Shift+F** | fog of war: smoke, stars or black |
| **F4** | full screen and back |
| **Mouse wheel** | zoom, on the map and in battles |
| **Middle mouse button** | turns the view in battles; twice puts it back |
| **F11** | screenshot, into the `Screenshots` folder |

## Recent changes

The biggest ones since the first release:

- The ground is 3D: bumps and hollows that catch the light, throw shadows and shift as the camera moves, on the map and on battlefields, each with its own settings.
- The underground gets nearly the same light as the map above, and a slider makes it as dark as you like: then lamps, fires and your hero's torch light the way. The solid rock between the caves is real rock now instead of plain black.
- Save your settings under a name and share them with other players, as a file or as a code to paste into a chat (**Ctrl+O**, *Save and share*).
- Five graphics presets at the top of the settings, from the original look to everything switched on, and a button to undo them.
- Creatures, heroes, flags and buildings can move more smoothly, with poses worked out between the original ones.
- DLSS and AMD FSR come with one click in the settings. For slower cards there is also an FPS limit, and a 3D resolution that follows your frame rate. In the background the game draws less, and nothing while it is minimized.
- New looks to choose from: borders and drifting mist for the map, six ways to enlarge the old art (none of them AI), sharp texts in a Windows font, a starry sky over the unexplored.
- Rivers run along their beds down to the sea, narrow streams have water in them, dunes no longer cover roads, and magical grounds, ponds and mines overlap as in the original game.
- 3D battles show how far a creature can move, clearly on sand and snow too: hold Shift over any of them. No more dark strips after a creature's panel closes, and towns without a fort are fought for on an open field.
- 3D battles get along with other mods: JS - main module no longer keeps them flat, panels such as quick spells and the battle queue are shown, and so are battlefields of mods such as More Battlefields. The field no longer turns pink with some sets of mods.
- With many mods installed, the hero, the towns and everything else on the map no longer turn into black boxes. Mods that bring their own ground no longer turn it black either.
- Everything is much sharper on screens where Windows' display scaling is above 100 %, as on most 4K monitors.
- The camera is freer: your hero stays in the middle of the screen, even in the corner of the map, and you can look well past the map's edges.
- Shadows fall the same way everywhere, the camera no longer jumps when you tilt or zoom it, and clicks and Dimension Door land on the tile you point at. In battles the mouse picks the hex under it, as in the original game.
- The smoke over unexplored land runs much faster, above all on older graphics cards, and stays puffy however long you play.
- Hold **Alt** to see the names over all objects in 3D (with Game Enhancement Mod).

## Good to know

- **It needs** 64-bit Windows, a graphics card with OpenGL 4.6, and HD Mod, which comes with ERA. Ray tracing needs a card that supports it. If it runs
  slowly, turn off *Ray tracing* first, then lower *3D resolution*.
- **Tested with** the ERA package 2.306, WoG, Knightmare Kingdoms, More Battlefields and Vivid Dwelling Battlefields. There are many mods for ERA and only a few of them were tried.
- **Online play is untested.** Please leave it out of ranked and tournament games.
- **To remove it,** uninstall the mod and delete `Runtime\Heroes3D`. If you had set HD Mod to *32-bit DirectDraw* for it, choose another graphics mode in
  `HD_Launcher.exe`.

**Bugs and crashes:** please open an [issue](https://github.com/flamacore/heroes3-hd2d/issues) with your graphics card, a screenshot, `Debug\Era\log.txt`
from the game folder, and `h3rt.log` and `h3hd.ini` from `Runtime\Heroes3D` there. The logs contain the path of your game folder, which can include your Windows user name.

## Thank you

To the WoG Team for _In the Wake of Gods_, to Berserker and the [ERA Project](https://github.com/ERA-Projects/era-project-eng), to daemon_n for the help
in making this a mod, and to Alexander Barinov (baratorch) for [HD Mod](https://sites.google.com/site/heroes3hd/eng).

This is an independent fan project. It is not made or endorsed by any of them, and none of their files are in it. The licences are in [LICENSE](LICENSE).
