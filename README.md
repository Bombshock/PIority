# PIority

![PIority logo](logo.png)

PIority is a World of Warcraft addon for priests, hunters, and rogues that takes the guesswork out of buff targeting. As a priest, it scans your party or raid, inspects every member's specialization and item level, and presents a ranked list sorted by which specs benefit most from Power Infusion — click any row to instantly update your PI_H macro to that player. As a hunter, it automatically points your MD_H Misdirection macro at the first tank in your group, or at your own pet when solo. As a rogue, it points your TOD_H Tricks of the Trade macro at the first tank in your group — with no tank, the macro simply does nothing.

The macro stays **yours**: PIority never rewrites your macro — it only swaps the `@target` inside the one `/cast` line it manages. Add trinkets, announcements, modifiers, or any other lines to PI_H/MD_H/TOD_H and they survive every retarget untouched.

## Features

- **Priority-sorted roster** — all 32 DPS/tank specs ranked by PI value, with class-colored names and spec labels
- **Real DPS gain per player** — each row shows the absolute damage Power Infusion adds for that player (e.g. `+18.3k`), based on SimulationCraft sim data and scaled by item level, so ranking reflects who actually benefits the group most — not just the biggest percentage
- **Manual PI priority (optional)** — tick *Manual PI priority* in Settings and drag specs into your own order; the roster then ranks purely by that order (shown as `#1`, `#2`, ...). A manual order ignores item level and sim data, and the settings window says so. Untick to go back to the sim ranking; *Reset to sim order* restores the default list
- **Non-destructive macro editing** — only the targeting clause of the managed `/cast` line is ever changed; every other line you add to the macro is preserved exactly as you wrote it (if the line can't be found, PIority warns instead of touching the macro)
- **Auto-pick mode** — priests automatically target the highest-priority player when everyone's spec is known; hunters and rogues automatically target the group's tank
- **Hunter Misdirection support** — maintains an MD_H macro targeting your tank in groups or your pet when solo
- **Rogue Tricks of the Trade support** — maintains a TOD_H macro targeting your tank in groups; without a tank the macro casts nothing (no fallback target)
- **Bloodlust watch** — hunters in a 5-man group with no Shaman/Mage/Evoker get a warning when their summoned pet isn't Ferocity, with a one-button swap that dismisses the current pet and calls a Ferocity pet from their call slots; Marksmanship hunters are exempt since Harrier's Cry needs no pet
- **Smart defaults** — the macro resets to yourself (priest), your pet (hunter), or no target (rogue) when you leave a group
- **Item level display** — shows each player's average equipped ilvl alongside their spec
- **Addon presence indicator** — highlights group members who also have PIority installed
- **PI request notifications** — if your current PI target sends a /pirequest, a dismissable alert pops up with a pulsing spell icon and a raid warning sound (spam-protected)
- **Per-character targets** — every character remembers its own macro target between sessions
- **Persistent layout** — window position, size, open state, and notification frame position are saved between sessions; main and settings windows share one position across all characters by default, with a settings checkbox to switch to per-character positions
- **Slash commands** — `/pi` (priests), `/md` (hunters), or `/tod` (rogues) to toggle the window — all work for every class — plus `target <name>` to set directly and `/pirequest` for players to alert their priest

## Screenshots

![Roster window](screenshot-1.png)
![PI request notification](screenshot-2.png)
![Settings window](screenshot-3.png)
![Bloodlust watch - no pet](screenshot-4.png)
![Bloodlust watch - wrong pet](screenshot-5.png)

## Slash commands

`/pi`, `/md`, and `/tod` are interchangeable aliases — `/pi` is shown to priests, `/md` to hunters, `/tod` to rogues, but all work for every class.

| Command | Effect |
|---|---|
| `/pi`, `/md`, or `/tod` | Toggle the roster window |
| `/pi target <name>` | Set the macro target directly |
| `/pi help` | Print command help |
| `/pirequest` | Alert your priest that you want Power Infusion (usable by any group member, e.g. from a macro) |

## Localization

English and German (deDE).
