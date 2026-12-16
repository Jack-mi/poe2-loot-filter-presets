# Path of Exile 2 Loot Filter Syntax Cheatsheet

Quick reference for the filter syntax used by the presets in this repository (Path of Exile 2 1.0).

## Block structure

A filter is a list of `Show` or `Hide` blocks. Blocks are evaluated top to bottom; the first matching block wins.

```text
# Comment
Show
    Class == "Stackable Currency"
    BaseType == "Divine Orb"
    SetFontSize 45
    SetTextColor 255 0 0 255
    SetBorderColor 255 0 0 255
    SetBackgroundColor 255 245 225 255
    PlayAlertSound 6 240
    PlayEffect Red
    MinimapIcon 0 Red Star

Hide
    Class == "Stackable Currency"
    BaseType == "Scroll of Wisdom"
    SetFontSize 18
```

Lines starting with `#` are comments. Indentation is only for readability.

## Conditions used in the presets

| Condition | Example | Meaning |
|---|---|---|
| `Class ==` | `Class == "Waystones"` | Match item class |
| `BaseType ==` | `BaseType == "Divine Orb"` | Match one or more base types |
| `Rarity <=` / `Rarity >=` | `Rarity <= Magic` | Match by rarity (`Normal`, `Magic`, `Rare`, `Unique`) |
| `Quality >=` | `Quality >= 10` | Match items with at least this quality |
| `Sockets >=` | `Sockets >= 2` | Match items with at least this many sockets |
| `AreaLevel >=` | `AreaLevel >= 65` | Match when area level meets threshold |
| `ItemLevel <` | `ItemLevel < 11` | Match by item level (used for Uncut Gems) |
| `WaystoneTier <` | `WaystoneTier < 5` | Match Waystones below a tier |

## Styling directives (`Show` blocks)

| Directive | Example | Notes |
|---|---|---|
| `SetFontSize` | `SetFontSize 45` | Label font size |
| `SetTextColor` | `SetTextColor 255 0 0 255` | RGBA values |
| `SetBorderColor` | `SetBorderColor 255 0 0 255` | RGBA values |
| `SetBackgroundColor` | `SetBackgroundColor 255 245 225 255` | RGBA values |
| `PlayAlertSound` | `PlayAlertSound 6 240` | Sound ID and volume |
| `PlayEffect` | `PlayEffect Red` | Drop beam color |
| `MinimapIcon` | `MinimapIcon 0 Red Star` | Size, color, and shape |

`Hide` blocks only need `SetFontSize 18` (no colors or sounds).

## Preset tuning quick guide

- **Too much loot on screen?** Move to the next stricter preset (Campaign → Semi-Strict → Strict → Very Strict → Uber-Strict).
- **Missing low currency or scrolls while leveling?** Use Campaign or Semi-Strict.
- **Mapping in T10+?** Very Strict hides low-tier Waystones and Uncut Gems below level 15.
- **Running juiced T14+ maps?** Uber-Strict keeps S/A currency and high-level gems only.
- **Want custom colors, sound volume, or thresholds?** Generate a personalized file at [PoE2LootFilter.app](https://poe2lootfilter.app/).
