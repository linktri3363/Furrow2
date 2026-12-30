> [!CAUTION]
> # 🛑 DO NOT CONTACT ME IN GAME ABOUT THIRD-PARTY CONTENT OR ADD-ONS 🛑
> **This means no tells, no party chat, no linkshell chat. Do not bring it up in game at all.**

# Furrow2

A Windower 4 addon for Final Fantasy XI that runs your Mog Garden furrows for you: plant, fertilize, wait, harvest, repeat.

**Version:** 3.0.1 · **By:** Linktri & Algar

## What you need

- Access to your Mog Garden, with at least one furrow unlocked. It works with 1, 2 or 3.
- Seeds and fertilizer in your inventory
- To be standing near the furrows when you start

## Installation

1. Put `Furrow2.lua` in `Windower/addons/Furrow2/`.
2. In game: `//lua load furrow2`
3. `//fu help` lists the commands.

## Commands

`//fu` and `//furrow2` both work. Put names with spaces in quotes.

| Command | What it does |
|---|---|
| `//fu start [seed] [fertilizer]` | Run the full cycle until you stop it. Uses the defaults if you leave the names out |
| `//fu stop` (or `abort`) | Stop everything |
| `//fu status` | Show what it's doing and how long it's been running |
| `//fu plant [seed]` | Plant only |
| `//fu fertilize [fertilizer]` | Fertilize only |
| `//fu harvest` | Harvest only |
| `//fu config seed <name>` | Change the default seed |
| `//fu config fertilizer <name>` | Change the default fertilizer |
| `//fu config waittime <1-180>` | Minutes to wait between fertilizing and harvesting |
| `//fu config debug` | Turn detailed messages on or off |
| `//fu config show` | Show the current settings |
| `//fu help` | List the commands |

Examples:

```
//fu start
//fu start "Revival Root" "Miracle Mulch"
//fu plant "Gysahl Greens"
//fu config waittime 45
```

### Defaults

| Setting | Default |
|---|---|
| Seed | Revival Root |
| Fertilizer | Miracle Mulch |
| Wait before harvest | 30 minutes |
| Debug messages | Off |

Changes made with `config` last until the addon is reloaded. They aren't saved to a file.

## How the cycle works

1. **Plant:** targets each furrow and plants the seed.
2. **Fertilize:** starts right after planting.
3. **Wait:** 30 minutes by default, with chat reminders at 20, 10 and 5 minutes left.
4. **Harvest:** harvests each furrow, then starts over.

The cycle keeps going as long as at least one furrow works in each step. Messages like "Successfully planted 2 out of 3 furrows" are normal if you have fewer than three.

## Tips

- Keep the game window active and don't move or press keys while it's working in a menu. It uses key presses.
- Use `//fu stop` before you zone or log out.
- Spell item names exactly.

## Troubleshooting

| Problem | What to do |
|---|---|
| "Could not find Garden Furrow" | Stand closer to the furrows and clear your target |
| An item isn't used | Check the spelling, and that it's in your inventory rather than storage |
| Stuck in a menu | `//fu stop`, close the menu by hand, then run `plant`, `fertilize` or `harvest` on its own |
| The cycle stopped | Read the chat log, check `//fu status`, then `//fu start`. `//fu config debug` shows more detail |

## Version history

- **3.0.1:** Fixed the harvest reminders, which came at 10, 9 and 8 minutes left
- **3.0:** Adjustable wait time; renamed to Furrow2 with the short command `//fu`
- **2.1:** Added fertilizing and the 30-minute wait
- **2.0:** Better targeting, error handling and menu navigation
- **1.x:** Planting and harvesting

This addon automates game actions. Use it at your own risk, and keep an eye on it while it runs.
