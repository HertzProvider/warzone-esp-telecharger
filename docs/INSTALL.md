# Install

## Need

- Windows 10 22H2 / 11 x64
- borderless windowed mode
- administrator rights

## Steps

1. Unpack with the README password
2. Game in borderless windowed, enter a match
3. `WZ_esp.exe` as administrator
4. <kbd>INS</kbd>, choose loot tiers, close the menu
5. <kbd>F2</kbd> radar, <kbd>END</kbd> unload

## Config

`config\esp.json`

```json
{ "range": 500, "loot": ["plate", "cash", "loadout"], "radar": true, "streamproof": true }
```

Loot tiers: `plate`, `cash`, `loadout`, `ammo`, `meds`. Anything not listed stays hidden.

## Stream-proof

On = excluded from OBS and Discord captures, display capture only. Off = visible in every capture.

## Problems

- Overlay missing in OBS: display capture instead of game capture
- No loot drawn: tier list empty or wrong
- Flicker: another overlay hooked
- Nothing after the drop: restart the tool from the match
