# Rogue88n_C2 — PC-8801 Rogue CloneII

日本語: [README.md](README.md)

A port of Rogue Clone II for the NEC PC-8801. Disk version (all-RAM)
only. Game rules and numbers follow Clone II (based on the
rogueclone2s sources).

## About this repository

This repository is for binary distribution. The disk image is the
single file `Rogue88n_C2.d88`; no source code is included.

For detailed instructions, see [MANUAL.md](MANUAL.md)
(a detailed manual, in Japanese only).

## Requirements and how to start

- A disk image for the PC-8801 series (all-RAM configuration).
  Set it in a drive of a real machine or an emulator and boot.
- At startup the game shows `Rogue Clone II PC-88 -- loading...`
  while it loads, then asks for a name; entering it starts the
  game. If a previous save exists on the disk, you are offered
  to restore it before the name entry.
- Save data and the Top Ten scoreboard are stored on dedicated
  tracks inside the disk image.

## Features

- 80x25 text screen, name entry at startup; save/restore and the
  Top Ten scoreboard are stored on dedicated disk tracks
- Six trap types, hidden doors and passages, searching, count
  prefixes, and two kinds of running (careful / plain, Shift / Ctrl):
  the Clone II feature set, implemented in full
- `C` toggles color display on/off (an extension unique to this port)

## Differences from Clone II / known limitations

- The `C` key color toggle is an extension unique to this port
  (Clone II has no such command). It is on by default and the
  setting is not stored in the save.
- `o` (set options) is not implemented. Pressing it only shows
  "Unknown command".
- `!` (shell escape) is not implemented. Pressing it only shows
  "Unknown command".
- `a` (repeat the last command) is not implemented. Pressing it
  only shows "Unknown command" (use a count prefix instead).
- There is no wizard mode (Clone II has one; this port does not).

## Controls

Press `?` in game for the full list. Main keys:

| Key                   | Action                                                 |
| --------------------- | ------------------------------------------------------ |
| `h j k l` / `y u b n` | Move (cursor keys and numeric keypad also work)        |
| Shift / Ctrl + move   | Run (Ctrl = careful run)                               |
| `.` / keypad `5`      | Rest                                                   |
| `0-9` + command       | Count prefix (searching, resting, etc.)                |
| `>` / `<`             | Go down / up stairs (the Amulet is required to ascend) |
| `i` / `I`             | Inventory list / single-item display                   |
| `d` / `t` / `z`       | Drop / throw / zap a wand                              |
| `q` / `r` / `e`       | Quaff / read / eat                                     |
| `w` / `W` / `T`       | Wield weapon / wear armor / take off armor             |
| `P` / `R`             | Put on / remove a ring                                 |
| `s` / `^`             | Search / identify a trap                               |
| `f` / `F`             | Fight / fight until death                              |
| `S` / `Q`             | Save and quit / quit                                   |

## License

`LICENSE` contains the license for this program (Rogue88n_C2),
followed by the rogueclone2s license text reproduced unchanged. This
program is distributed under the same terms as rogueclone2s. The
lineage and the original authors' notices are collected in
`THIRD_PARTY_NOTICES`.

To satisfy condition (2) of the license ("all documents must be
included"), the complete rogueclone2s documentation set (README,
doc/, man/, msg/, etc.) is included unchanged in `rogueclone2s_docs/`.
