# Facelift

**A visual GUI builder for REAPER JSFX plugins.**

Build a face for any JSFX plugin by drag-and-dropping parts onto it. No gfx code to write.
See every change live in REAPER, drawn with real JSFX pixels.
It's a free desktop app for Windows, macOS and Linux.

![Facelift main window](assets/facelift-main.png)

*Facelift building the Phoenix face, with the Constructor live preview in the middle.*

## Who it's for

- JSFX developers who want a real GUI without writing drawing code.
- Audio tinkerers who never liked the stock JSFX sliders.
- Parents and kids who want to build a plugin face together on a weekend.

## How it works

1. Install and open Facelift.
2. Open REAPER and run the included `Facelift_Reaper_Bridge.lua` script.
3. Put **Facelift Live Preview** on a track. The Bridge script creates this plugin for you.
4. In Facelift, import any JSFX plugin. Facelift finds its sliders and binds to parts.
5. Add parts to the face, then place, color and name them.
6. Watch every change in REAPER as you make it.
7. Click **SHIP** to export one `.jsfx` with everything inside, ready to share.

![Importing a JSFX plugin](assets/import-jsfx.png)

*Importing a plugin: Facelift lists its sliders and keeps your face when the plugin updates.*

![The SHIP card](assets/ship-card.png)

*Shipping a plugin: the SHIP card holds the file name, credits, versions and licenses.*

## Parts you can use

- **Ready:** Button, Label, Knob, Numbox, LED, Meter.
- **Coming soon:** Shapes, Fader, Ticks.

Every control can also get:

- a keyboard key;
- a label and a number box;
- its own colors, hover colors and shapes.

## Example: JClones Phoenix

Most of the free [JClones](https://github.com/JClones/JSFXClones) plugins have no GUI.
Here is Phoenix, a tape saturation plugin, with a second face built in Facelift.

![JClones Phoenix with a Facelift face](assets/phoenix-facelift.png)

Added with Facelift:

- Bypass button, Dry Gain knob, and IN and OUT meters with number boxes.
- Keyboard keys for every control, shown beside it.
- `-` `+` `\` keys to scale the whole window.

[See the Phoenix page and download it](https://github.com/heavywateraudio/JClones-Facelift/blob/master/JClones_Phoenix_Facelift.md).

## More plugins with a Facelift face

- [CNF Console Noise Floor](https://github.com/heavywateraudio/cnf-jsfx): the quiet hiss of an analog mixing console, by Heavy Water Audio.
- [JClones CA2A Facelift](https://github.com/heavywateraudio/JClones-Facelift/blob/master/JClones_CA2A_Facelift.md): a leveling compressor, with a new face, meters and keyboard keys.
- [JClones Phoenix Facelift](https://github.com/heavywateraudio/JClones-Facelift/blob/master/JClones_Phoenix_Facelift.md): tape saturation, with a new face, meters and keyboard keys.
- [JClones L2 Facelift](https://github.com/heavywateraudio/JClones-Facelift/blob/master/JClones_L2_Facelift.md): a brickwall limiter, with a new face, an Attenuation meter and keyboard keys.
- [Stillwell 1175 Facelift](https://github.com/heavywateraudio/1175-facelift): a fast attack compressor by Thomas Scott Stillwell, with a new face, a gain reduction meter and keyboard keys.

## Download

**Free. [Download Facelift](https://github.com/heavywateraudio/facelift-jsfx/releases)**

| System | Version | File |
| --- | --- | --- |
| Windows 10 (1607 or later) or 11, 64-bit | [1.3.30](https://github.com/heavywateraudio/facelift-jsfx/releases/tag/v1.3.30) | `Facelift-1.3.30-windows-setup.exe` |
| Mac with an Apple chip, macOS 15 or later | [1.3.30](https://github.com/heavywateraudio/facelift-jsfx/releases/tag/v1.3.30) | `Facelift-1.3.30-mac-arm64.dmg` |
| Mac with an Intel chip, macOS 15 or later | [1.3.30](https://github.com/heavywateraudio/facelift-jsfx/releases/tag/v1.3.30) | `Facelift-1.3.30-mac-x64.dmg` |
| Linux, 64-bit | [1.3.30](https://github.com/heavywateraudio/facelift-jsfx/releases/tag/v1.3.30) | `Facelift-1.3.30-linux-x64.run` |

Step-by-step install guide: [heavywateraudio.com/facelift/install](https://heavywateraudio.com/facelift/install/)

Use it for your own projects, forever.
It works offline. Its only internet use is a check for a newer version when it starts, which you can turn off in **Settings**.

## Runs on

- Windows, macOS and Linux.
- .NET comes inside the app, so you don't need to install it.
- Needs REAPER for the live preview.

## Updates and bug reports

- New versions are posted on the [releases page](https://github.com/heavywateraudio/facelift-jsfx/releases).
- Facelift tells you when a new version is out. **Help > Check for updates** checks at once.
- **Help > Generate bug report** makes a `bug-report.txt`.

## How it was built

Andy Rx: Built over 4 months in C#, .NET and Avalonia, with AI coding tools.
Every change went through tests, checks and my own review.
Every decision is mine: my taste, my vision, my architecture.

## License

Facelift is free to use, including for commercial work.
You may sell the plugins you make with it.
Read the full [Facelift License](LICENSE.md).
