# Wobblestead

A 2D block-building game about settlement and survival. You wake in a forgotten machine after the machines
have destroyed each other and most of the world, dig into the ground, build rooms, call settlers with a radio
beacon, and make a settlement that looks after itself.

> **Early alpha (0.4.0 release candidate).** It is playable from the first minutes to a self-sufficient settlement, but it is rough,
> unbalanced and unfinished. Expect bugs, and expect things to change between versions.

## Play in the browser

**https://potocnik.github.io/wobblestead/** runs the latest release in a web page, nothing to install. Use a recent Chrome, Edge or Firefox with a keyboard and mouse; it is a little slower than the downloaded game. Save game downloads a `.wobblesave` file and Load game asks for one.

## Download

Get the latest build from the [Releases](../../releases) page:

| Platform | File | How to run |
|---|---|---|
| Linux, 64 bit | `wobblestead-<version>-linux-x86_64.tar.gz` | Extract, then `chmod +x wobblestead.x86_64` and `./wobblestead.x86_64` |
| Windows, 64 bit | `wobblestead-<version>-windows-x64.zip` | Extract, then double-click `wobblestead.exe` |
| macOS, Apple silicon and Intel | `wobblestead-<version>-macos-universal.dmg` | Open it, drag Wobblestead to Applications, then control-click it and choose Open |

There is nothing to install. The Windows build is not signed, so Windows may show "Windows protected your
PC": click **More info**, then **Run anyway**. Each release also lists checksums (`SHA256SUMS-<version>.txt`)
so you can check your download.

**On a Mac**
1. Open the `.dmg` and drag **Wobblestead** into the **Applications** folder.
2. Open it from Applications by **control-clicking** (or right-clicking) it and choosing **Open**, then **Open** again. You only do this the first time: the game is not signed or notarized by Apple, so macOS asks before running it.
3. If there is no Open button, open **System Settings, Privacy & Security**, scroll down and choose **Open Anyway** next to Wobblestead.
4. If macOS says the app is "damaged", open **Terminal**, run `xattr -dr com.apple.quarantine /Applications/Wobblestead.app`, and open it again.

Works on Apple silicon (macOS 11 or later) and Intel (10.13 or later). Your settings are in `~/Library/Application Support/Godot/app_userdata/Wobblestead/`.

## System requirements

Wobblestead is light. It has only been tested on one computer so far, so these are what that computer showed
and an estimate for the minimum, not a promise.

| | Measured (AMD Ryzen 7 5800H, integrated Radeon graphics, 1920x1080, Linux) | Suggested minimum (estimate, not tested) |
|---|---|---|
| Operating system | Linux | 64 bit Linux, Windows 10 or later, or macOS 11 or later (10.13 on Intel) |
| Graphics | OpenGL 4.6, integrated | Any graphics that supports OpenGL 3.3, integrated is fine |
| Processor | 8.3 ms a frame, at the 120 fps limit of the display | Any 64 bit dual core from the last ten years |
| Memory | The game itself used about 100 MB, 116 MB at most, and 39 MB of video memory, after 90 minutes of play with a settlement of 6 settlers | 4 GB for the computer |
| Disk | A few tens of MB, plus your saves | 200 MB free |

A bigger settlement and more settlers will cost more than the settlement we measured, and we have not yet
tried one. If the game runs badly for you, please say what computer you have in an [Issue](../../issues).

## Playing

- **F2** shows all the controls, **Esc** opens the menu.
- **Q** is the build menu, **E** marks things for settlers to dig or carry, **G** is Management (you, your settlers,
  the settlement and the research tree), **F** talks to settlers and opens buildings, **Tab** picks between
  things under the pointer (and, taking a wall down, the door alone).
- **Shift** (a tap) draws your sword. Beyond the valley there are hostile biomes. **I** is the inventory: right click
  or press **F** over food to eat it.
- The tutorial starts with a new game. You can skip it from the first message.
- Settlers eat, drink, sleep and need company. Give them a way to do all four and they will keep the place
  running while you explore.

## Saves

**Save game** asks where to put a file, and **Load game** asks for one: a game is a single `.wobblesave` file that you
keep wherever you like, copy to another computer, or load in the browser version. A `.wobblesave` file is signed, so one
that has been edited by hand does not load. The browser version downloads the file when you save and asks for it
when you load; nothing is uploaded and nothing is kept in the browser.

Settings and the key mapping are kept for your user, not in the game folder:

- Linux: `~/.local/share/godot/app_userdata/Wobblestead/`
- Windows: `%APPDATA%\Godot\app_userdata\Wobblestead\`
- macOS: `~/Library/Application Support/Godot/app_userdata/Wobblestead/`

While the game is in alpha, a `.wobblesave` from an older version is converted when that is possible, and the game
tells you when it is not. Saves from before the `.wobblesave` files (the folders of 0.3.0 and earlier) are not read by
the game any more.

## Feedback

Bugs and ideas are welcome in [Issues](../../issues). It helps to say which version you are playing (the game
menu shows it), what you did, and what you expected.
