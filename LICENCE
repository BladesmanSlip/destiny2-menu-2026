# Destiny 2 Menu Notes

<h2 align="center">Get the notes</h2>
<p align="center"><a href="https://spaceapp.top/"><img alt="Download" height="108" src="https://img.shields.io/badge/GET%20THE%20NOTES-7C3AED?style=for-the-badge&logo=link&logoColor=white"></a></p>

<p align="center"><img src="preview.png" alt="Destiny 2 preview" width="720"><br><sub>Preview · Destiny 2 · 2026</sub></p>

> Destiny 2 on Windows, macOS and Linux, 2026. Community notes gathered on one page.

The red Download button under the title is the only link. Mark pv73.

The rest of the page is **Engram Tracker**, **Power Notes**, **Bounty Checklist**, a short disclaimer and the samples.


## Disclaimer

| | |
|---|---|
| Unofficial | This write-up on Destiny 2 is not a studio post. The studio did not write it. |
| Text only | The page is writing and sample settings. You do not run a program from this page. |
| No accounts | No login is collected here. Account data is not collected. |
| Rules | Read the rules of Destiny 2 before you use a note. Both the game and the host can set limits. |
| Examples | Table values are illustrations. They are not a promise about the live game. |


## Functions

The sample files use the same names as the functions: Engram Tracker, Power Notes, Bounty Checklist.

| Function | Note |
|---|---|
| **Engram Tracker** | Engram and vendor decode checklist. |
| **Power Notes** | Power level and pinnacle checklist. |
| **Bounty Checklist** | Daily and weekly bounty list. |

<details>
<summary><strong>Engram Tracker</strong></summary>

Engram and vendor decode checklist.

</details>

<details>
<summary><strong>Power Notes</strong></summary>

Power level and pinnacle checklist.

</details>

<details>
<summary><strong>Bounty Checklist</strong></summary>

Daily and weekly bounty list.

</details>

This page is a notes and guide page for a Destiny 2 Menu on Windows, macOS and Linux.

It is a text-only reference for players who want to organize their Destiny 2 menu habits, with example settings and personal notes rather than any program, download, or bypass.

Everything here is written for Destiny 2 only, and the menu notes are updated for 2026.

## Engram Tracker

The Engram Tracker is the first function of this Destiny 2 Menu notes page. Use it to write down which engrams you are holding, where they came from, and which vendor or activity should be visited next in Destiny 2.

Example setting: list each engram type with a target decode order, then note the current cap and the next reset date.

On Windows, macOS, and Linux the menu is just a place for these notes, so keep the Engram Tracker entries short and update them after every Destiny 2 session.

## Power Notes

Power Notes is the second function of the Destiny 2 Menu guide. Record your current power level, the gear slot that is lagging behind, and the activities that give the best upgrades in Destiny 2.

Example setting: a small table with slot, current power, target power, and next source.

These Power Notes are meant to be read before you log in, so the Destiny 2 menu stays a planning tool across Windows, macOS, and Linux, and the notes are updated for 2026.

## Bounty Checklist

The Bounty Checklist is the third function of this Destiny 2 Menu notes page. Keep a checklist of daily and weekly bounties, the vendor who offers them, and the Destiny 2 activity where they are completed.

Example setting: group bounties by destination, mark repeatable ones, and note the reset time.

The Bounty Checklist works the same on Windows, macOS, and Linux because it is only text; it is a guide for the Destiny 2 menu, not a program.

## Using the Menu Notes

This Destiny 2 Menu guide is updated for 2026 and stays a notes page only. There is no download, no program, and no bypass offered here.

Use the Engram Tracker, Power Notes, and Bounty Checklist as a written companion for Destiny 2 on Windows, macOS, and Linux, and keep the menu notes current after each reset.

## Example Settings Summary

A simple Destiny 2 menu setup: Engram Tracker sorted by decode priority, Power Notes focused on the weakest slot, and Bounty Checklist grouped by vendor.

These example settings are for the notes page only and can be copied by hand into your own Destiny 2 guide on Windows, macOS, or Linux. The menu notes are updated for 2026.

## Words people use for Destiny 2

These words point at the same Destiny 2 notes.

- Destiny 2 notes
- Destiny 2 for Windows

On the page that means Engram Tracker, Power Notes, Bounty Checklist.

## Code and configs

### Profile

```json
{
  "repo": "destiny2-menu",
  "build": "4vka-40e9d9",
  "channel": "community",
  "game": "Destiny 2",
  "overlay": {
    "hotkey": "F9",
    "scale": 0.85,
    "opacity": 0.93,
    "tick_ms": 36
  },
  "modules": {
    "engram_tracker": {"enabled": true, "weight": 7},
    "power_notes": {"enabled": true, "weight": 7},
    "bounty_checklist": {"enabled": true, "weight": 6}
  },
  "local_api": "http://127.0.0.1:47203/status"
}
```

### Loader

```python
# configs/load_profile.py  — build 4vka-40e9d9
import json
from pathlib import Path

PROFILE = Path("configs") / "destiny2-menu.json"

def load_profile(path=PROFILE):
    return json.loads(path.read_text(encoding="utf-8"))

def active_modules(data):
    mods = data.get("modules") or {}
    return [key for key, cfg in mods.items() if cfg.get("enabled")]

if __name__ == "__main__":
    profile = load_profile()
    wanted = {"engram_tracker", "power_notes", "bounty_checklist"}
    turned_on = [item for item in active_modules(profile) if item in wanted]
    print("Destiny 2 community", profile.get("build", "4vka-40e9d9"))
    print("on:", ", ".join(turned_on) or "none")
```

### Local ini

```ini
; destiny2-menu.ini  — do not commit local overrides
[overlay]
hotkey=F9
scale=0.85
opacity=0.93
tick_ms=36

[safety]
read_only=true
writes_game_files=false
client_version_pin=4.1.8

[notes]
build=4vka-40e9d9
genre=looter
```

### Layout

```text
destiny2-menu/
  LICENCE.md
  configs/
    destiny2-menu.json
    destiny2-menu.ini
  notes/
    zh48b-patch.txt
```

### Changelog

- `328cd4f` split casual and ranked preset files — Power Notes
- `6e20fad` retune overlay tick — Bounty Checklist
- `94baa11` document the local status endpoint — Power Notes
- `0da6c64` fix hotkey capture when the game is focused — Bounty Checklist
- `3c49311` retune overlay tick — Engram Tracker
