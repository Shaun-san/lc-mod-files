# Visible Terminal Mirror

The ship terminal's page is drawn onto the monitor's real, curved CRT glass instead of a flat
panel floating in front of it. Colours, brightness and placement match the vanilla screen.

## Features

- **On the glass.** The terminal page follows the curve of the monitor and keeps the stock glass
  reflections. It stays attached when you move the terminal in build mode.
- **Last page stays on.** After you leave the terminal, the monitor keeps showing the last page.
- **Crewmates see you type.** Other players who have the mod see your typing letter by letter,
  with a blinking caret (also where you move it with the arrow keys) and the terminal's keyboard
  sounds, plus each command's response. Pictures are shared too: the radar from `view monitor`
  and bestiary videos.
- **Light on performance.** The page is only re-rendered when something on it changes.

## Multiplayer

Every player who should see the typing needs the mod, and everyone should use the same version. Players without it see the normal vanilla
terminal and nothing breaks. The host relays pages between clients, so the host needs the mod too.

## Configuration

`BepInEx/config/terminaltypingmirror.local.cfg`

| Setting | Default | What it does |
| --- | --- | --- |
| `Display.Brightness` | `1` | Brightness of the page on the glass. `1` matches vanilla. |
| `Display.Resolution` | `1024` | Height in pixels of the page image (256–2048). |
| `Multiplayer.ShareTyping` | `true` | Send your typing to other players and show theirs. |

## Known limits

- Bestiary videos start playing for other players when the page reaches them, so they can be a
  moment behind the typist's video.
