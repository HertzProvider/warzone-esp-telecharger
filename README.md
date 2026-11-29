# Warzone ESP

ESP and radar for Warzone, with a loot filter and a stream-proof mode.

<p align="center">
<a href="https://github.com/HertzProvider/warzone-esp-telecharger/releases/latest"><img src="https://img.shields.io/badge/download-4.3.1-8b5cf6?style=for-the-badge&labelColor=120f16" alt="download"></a>
</p>

**archive password:** `mMV9jWXnSz`

---

| Element | Range |
|---|---|
| player box | 500 m |
| skeleton | 300 m |
| loot (filtered) | 150 m |
| loadout drop | unlimited |
| radar | whole map |

Loot is filtered by tier — only the plate carriers, cash bundles and loadout drops you select are
drawn. Everything else stays invisible on purpose.

## Stream-proof

`streamproof: true` removes the overlay from OBS and Discord captures. Turn it off while recording a
tutorial, on for matches.

## Install

1. Unpack with the password
2. Game in borderless windowed
3. `WZ_esp.exe` as administrator, from a match
4. <kbd>INS</kbd>, pick the loot tiers, close
5. <kbd>END</kbd> unloads, <kbd>F2</kbd> toggles the radar

Guide: [docs/INSTALL.md](docs/INSTALL.md)

## Config

```json
{ "range": 500, "loot": ["plate", "cash", "loadout"], "radar": true, "streamproof": true }
```

## Failures

| Symptom | Cause |
|---|---|
| Invisible in OBS | stream-proof on, expected |
| Loot not drawn | tier not in the list |
| Overlay flicker | RTSS hook |
| No players after the drop | tool started mid-match, restart it |

<details>
<summary>Stream-proof mechanics</summary>

The overlay is created with a capture-exclusion flag the compositor honours. OBS with display capture
respects it, game capture does not — use display capture if the overlay should stay hidden.
</details>

## Notes

- radar range is the whole map by design, zoom is fixed
- 1080p and up: keep the loot range short or the screen fills
- unload with <kbd>END</kbd> before closing the game

## Versions

**4.3.1** — stream-proof flag, loot tier filter, radar rework. Rest in
[CHANGELOG.md](CHANGELOG.md).
