# wslg-screenshot-paste

Fixes Ctrl+V image paste in Linux GUI apps under WSLg, such as the Claude
desktop app: Windows screenshots (Win+Shift+S) paste as images instead of
being silently ignored.

![The Claude desktop app's message box with a pasted Windows screenshot](docs/pasted-in-claude.png)

## Why paste fails

WSLg puts Windows clipboard images on the Wayland clipboard only, and only as
`image/bmp` ([microsoft/wslg#833](https://github.com/microsoft/wslg/issues/833)).
Its Wayland-to-X11 bridge carries text only, so XWayland apps (most Electron
apps) never see the image.

`bmp2png-watch` notices each Windows copy and, when it holds a BMP, converts it
to PNG and offers it on the X11 clipboard. WSLg doesn't sync that back to
Windows, so nothing loops, and the Windows clipboard keeps the original image.

Under WSLg, every `wl-paste` call briefly grabs keyboard focus, which closes
open menus and resets text selections. So the watcher polls only the X11
clipboard's timestamp, which doesn't need focus, and reads the Wayland
clipboard once per Windows copy.

## Install

```bash
sudo apt install -y wl-clipboard xclip imagemagick
install -m 0755 bmp2png-watch ~/.local/bin/bmp2png-watch
```

To run it while you use the Claude desktop app, merge this hook into
`~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "setsid -f \"$HOME/.local/bin/bmp2png-watch\" </dev/null >/dev/null 2>&1 || true",
        "timeout": 5
      }]
    }]
  }
}
```

The hook runs when a session starts, which the app does when you send your
first message, not when it opens. So after opening the app, send a message
before pasting a screenshot. Only one copy runs at a time, and it exits within
about 5 s of the app closing.
For other apps, run `WATCH_PROC= bmp2png-watch &` to keep it running
regardless of which apps are open.

Settings (environment variables): `POLL` (seconds between checks, default
`0.5`), `LOG` (default `~/.cache/bmp2png.log`), `WATCH_PROC` (the process it
exits with, default `claude-desktop`).

## Notes

- Tested with the Claude desktop app only. A BMP-to-PNG conversion takes about
  50 ms; CPU use stays near 0%.
- The current image is kept in a temporary folder, deleted when the watcher
  exits.

## Uninstall

Remove the hook from `~/.claude/settings.json`, then:

```bash
pkill -f '\.local/bin/bmp2png-watch'; rm ~/.local/bin/bmp2png-watch ~/.cache/bmp2png.log
```
