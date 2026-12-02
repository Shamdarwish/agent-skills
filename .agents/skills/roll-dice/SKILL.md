---
name: roll-dice
description: Roll dice with a real random number generator: d4, d6, d8, d10, d12, d20, d100, or notation like 2d6+3. Use whenever someone asks to roll a die or dice, or wants a random dice result for a game.
---

# Roll dice

Use a real random number generator for every roll. Don't pick a number in your head, because people rely on the roll being fair.

## Reading the request

Dice notation is `NdS+M`:
- `N` is how many dice to roll (1 if left out, so "d20" means 1d20)
- `S` is how many sides each die has
- `+M` or `-M` is an optional number added to the total

Examples: "roll a d20" → 1d20. "roll 3d6" → three six-sided dice. "2d8+4" → two eight-sided dice, plus 4. "roll a die" with nothing else → 1d6.

## Rolling

Bash (works in a Linux or macOS shell):

```bash
shuf -i 1-<sides> -n 1 -r     # one die
shuf -i 1-<sides> -n <count> -r   # several dice, one result per line
```

If `shuf` isn't available (some macOS setups), use:

```bash
echo $((RANDOM % <sides> + 1))
```

PowerShell (Windows):

```powershell
Get-Random -Minimum 1 -Maximum (<sides> + 1)
1..<count> | ForEach-Object { Get-Random -Minimum 1 -Maximum (<sides> + 1) }
```

Replace `<sides>` with the number of sides (e.g. 6 for a standard die, 20 for a d20) and `<count>` with the number of dice. PowerShell's `-Maximum` is exclusive, which is why it's `<sides> + 1`.

## Reporting the result

Show each die, then the total when there's more than one die or a modifier:

- 1d20 → **14**
- 3d6 → 4, 2, 6 = **12**
- 2d8+4 → 7, 3, +4 = **14**

For a d20, point out a natural 20 or a natural 1, since those usually matter in games.
