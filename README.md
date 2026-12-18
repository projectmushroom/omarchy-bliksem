# BLIKSEM for Omarchy

A DI.fm player on an amber CRT, with a lightning bolt on your bar. Curved glass, phosphor glow, VGA font, foul language.

Radio playback needs a DI.fm premium listen key. The desktop audio visualizer works without an account.
See [BLIKSEM 0.8.0](https://github.com/projectmushroom/bliksem/releases/tag/v0.8.0) for Linux and Mac downloads.

## Install

```sh
omarchy plugin add https://github.com/projectmushroom/omarchy-bliksem.git --enable
```

For radio, click the bolt, paste your key into `key>` with `Ctrl+V`, press `Enter`, and pick a channel.

## Visualize desktop audio

Start a mix in your browser or music player, then run

```sh
~/.config/omarchy/plugins/projectmushroom.bliksem/bin/bliksem --system
```

This opens a separate visualizer. Use **O** to select the output, **G** to toggle Flux and **P** for Potato mode.
Press **6–9** for Monolith, Canopy, Faultline or Braid. Press **X** to shuffle all nine scenes to the beat.
Everything starts in amber. Press **M** for colour and **0** to restore amber. Press **?** for shortcuts or **Esc** to quit.
System audio needs `pactl` and `parec` from libpulse with PipeWire’s PulseAudio service or PulseAudio.

[Full visualizer controls and screenshots](https://github.com/projectmushroom/bliksem#subphase)

## On the bar

| | |
|---|---|
| Click | open or hide the player |
| Middle click | play or stop |
| Scroll | hop channels |
| Right click | like the track |

The music keeps playing when the window is closed. Media keys and Omarchy's media widget work too.

## In the player

| | |
|---|---|
| `Space` | play or stop |
| `V` | visualize radio playback |
| `S` | visualize desktop audio |
| `N` | toggle Night Drive |
| `↑` `↓` | hop channels |
| `F` | fullscreen, `Esc` to leave |
| `Ctrl` `+` `-` `0` | zoom |
| `Ctrl` `L` | like the track |
| `Ctrl` `F` | find a channel |
| `Ctrl` `1`-`9` | favourites, then most played |
| `Ctrl` `Q` | quit |

DI allows one stream per key and the newest connection wins, so another device on your key will kick this one. BLIKSEM reconnects once, then tells you, rather than fighting it.

Your key and history are in `~/.config/bliksem/state.json`, readable only by you. Removing the plugin leaves them there.

## When something goes wrong

If you hear a pop or a glitch, run this straight away so the log shows when it happened:

```sh
~/.config/omarchy/plugins/projectmushroom.bliksem/bin/bliksem mark "pop"
```

This prints a report you can give to an AI agent or paste into an issue. It leaves out your listen key:

```sh
~/.config/omarchy/plugins/projectmushroom.bliksem/bin/bliksem report
```

`AGENTS.md` tells an agent on your machine what to do with it.

## Update and remove

BLIKSEM checks GitHub Releases on startup and every six hours. Click the version in the status bar to check
again, then click `[ INSTALL x.y.z ]` to install and restart. In the visualizer, press **U** to check and **U** again
to confirm an available update.

To upgrade from 0.6.0 or update the whole bar plugin, run the first command below. The other two disable or remove it.

```sh
omarchy plugin update projectmushroom.bliksem
omarchy plugin disable projectmushroom.bliksem
omarchy plugin remove projectmushroom.bliksem
```

## What's in here

`bin/bliksem` is a small script that runs the prebuilt player for your machine: `bin/x86_64/bliksem` or `bin/aarch64/bliksem`, both built natively by GitHub Actions. After an in-app update the launcher uses `bliksem.updated` until the bundled player catches up. If the player can't start or dies, you get a desktop notification, and its errors go to `~/.local/state/bliksem.log`.

The players come from the [BLIKSEM source repository](https://github.com/projectmushroom/bliksem). Plugins run unsandboxed and so do these, so only install this if you trust it. It needs Omarchy 4 with Quickshell plugin support, and `alsa-lib` with `pipewire-alsa`.

The plugin's QML and manifest are MIT, see `LICENSE`. The screen font is the Px437 IBM VGA 9x16 by VileR, under CC BY-SA 4.0, see `FONT-LICENSE.txt`. Compiled-in open source packages are listed in `THIRD-PARTY.txt`. BLIKSEM is an unofficial player and has nothing to do with DI.fm.
