# syshud

A small system monitor for the Mac. It shows how busy the CPU, the GPU and the memory are, updated every second.

You see the numbers in one place at a time:

- in the menu bar, as `12 8 61` (CPU, GPU and RAM in percent), with a menu for details. This is the default.
- on the desktop, as a line of text at the top right: `CPU 23%   GPU 8%   RAM 61%`. The text lies in front of all windows or
  behind them, and clicks go through it. syshud then takes no space in the menu bar.

It has no Dock icon. The whole app is one Swift file of about 430 lines, and it builds with Apple's free Command Line Tools.

## Install

You need macOS 12 or newer, on Apple silicon or Intel. With Homebrew:

```bash
brew install deltabydelta/tap/syshud
brew services start syshud       # optional: start at login, in the menu bar
```

Homebrew compiles syshud on your Mac in about 30 seconds. macOS shows no security warning, because the app was built there.

From the source:

```bash
git clone https://github.com/deltabydelta/syshud
cd syshud && ./build.sh
./autostart.sh install           # optional: start at login
```

To remove it: `brew services stop syshud && brew uninstall syshud`.

## Switch the mode

| Mode | Menu bar | Desktop |
|------|----------|---------|
| `menubar` | the numbers and a menu | nothing |
| `front` | nothing | text in front of every window, on all Spaces |
| `back` | nothing | text behind the windows, on the wallpaper |

In the menu bar, click the numbers and choose "Show Overlay (Front)" or "Show Overlay (Back)". From the two desktop modes, the
terminal is the only way back, because there is no menu to click:

```
syshud                     start in the menu bar
syshud menubar|front|back  start in that mode
syshud set <mode>          switch the syshud that is running
syshud toggle              change between front and back
syshud --sample            print the numbers once and exit
```

If syshud is already running, starting it again only switches its mode.

## Start at login

With Homebrew, use `brew services start syshud` and `brew services stop syshud`. With a copy of the source, use
`./autostart.sh install [menubar|front|back]`, `./autostart.sh uninstall` and `./autostart.sh status`. Neither needs admin
rights. Use only one of the two, or two copies will start at login.

`pkill syshud` stops it until the next login.

## What the numbers mean

- CPU is the busy share of all cores over the last second (`host_processor_info`).
- RAM is "Memory Used" from Activity Monitor: app memory, wired and compressed, as a share of the physical memory
  (`host_statistics64`).
- GPU is `Device Utilization %` from the graphics driver. Some Intel graphics drivers do not report it.

If a number cannot be read, syshud shows a dash and keeps running.

## Problems

- You see no numbers in the menu bar: it may be full, and Macs with a notch hide what does not fit. Try `syshud set front`.
- You see no text in `back` mode: a window covers that corner.
- The menu bar numbers are gone: `syshud set menubar` brings them back.
- The build fails after a macOS update: run `xcode-select --install`, then `./build.sh`.

## For maintainers

`StatsSampler` reads the numbers. `AppCoordinator` holds the timer and the mode, and passes each sample to
`StatusItemController` (menu bar) or `OverlayController` (desktop). `syshud set` reaches the running app through a distributed
notification named `local.syshud.command`.

Two things that took time to find:

- Create the menu bar item in `applicationDidFinishLaunching`. If it is made before `app.run()`, it never appears, and there is
  no error.
- On macOS 26, menu bar items belong to Control Center, so you cannot find them in the window list under the name of the app.

To release a version:

```bash
./build.sh && ./syshud --sample
git tag v1.0.1 && git push origin main v1.0.1
curl -sL https://github.com/deltabydelta/syshud/archive/refs/tags/v1.0.1.tar.gz | shasum -a 256
```

Then put the new `url` and `sha256` into `Formula/syshud.rb` in
[homebrew-tap](https://github.com/deltabydelta/homebrew-tap). Everyone else updates with `brew update && brew upgrade syshud`.

## Licence

[MIT](LICENSE)
