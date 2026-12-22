# Wobblestead

A 2D block-building game about settlement and survival. You wake in a forgotten machine after the machines
have destroyed each other and most of the world, dig into the ground, build rooms, call settlers with a radio
beacon, and make a settlement that looks after itself.

> **Early alpha.** It is playable from the first minutes to a self-sufficient settlement, but it is rough,
> unbalanced and unfinished. Expect bugs, and expect things to change between versions.

## Download

Get the latest build from the [Releases](../../releases) page:

| Platform | File | How to run |
|---|---|---|
| Linux, 64 bit | `wobblestead-<version>-linux-x86_64.tar.gz` | Extract, then `chmod +x wobblestead.x86_64` and `./wobblestead.x86_64` |
| Windows, 64 bit | `wobblestead-<version>-windows-x64.zip` | Extract, then double-click `wobblestead.exe` |

There is nothing to install. The Windows build is not signed, so Windows may show "Windows protected your
PC": click **More info**, then **Run anyway**. Each release also lists checksums (`SHA256SUMS-<version>.txt`)
so you can check your download.

You need a 64 bit computer with OpenGL 3.3 graphics, which any recent desktop has. No minimum specification
has been worked out yet; on the machine it is developed on it runs at 120 frames a second.

## Playing

- **F2** shows all the controls, **Esc** opens the menu.
- **Q** is the build menu, **E** marks things for settlers to dig or carry, **G** is Management (your settlers,
  the settlement and the research tree), **F** talks to settlers and opens buildings, **Tab** picks between
  things under the pointer.
- The tutorial starts with a new game. You can skip it from the first message.
- Settlers eat, drink, sleep and need company. Give them a way to do all four and they will keep the place
  running while you explore.

## Saves

Saves and settings are kept for your user, not in the game folder:

- Linux: `~/.local/share/godot/app_userdata/Wobblestead/`
- Windows: `%APPDATA%\Godot\app_userdata\Wobblestead\`

While the game is in alpha, a save from an older version is converted when that is possible, and the game
tells you when it is not. Your original save is never changed.

## Feedback

Bugs and ideas are welcome in [Issues](../../issues). It helps to say which version you are playing (the game
menu shows it), what you did, and what you expected.
