[![make.fun · u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0](https://make.fun/badge/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0.svg)](https://make.fun/bounty/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0)
[![rank](https://make.fun/badge/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/tukiyatlampu/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/rank.svg)](https://make.fun/bounty/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0)
[![reward](https://make.fun/badge/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/tukiyatlampu/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/reward.svg)](https://make.fun/bounty/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0)

# Pitch the 1 kg High-Protein Pizza

**Entry (431 of 600 characters):** Blistered crust, garlicky tomato, browned mozzarella, smoky chicken in a 1 kg pizza with about 140 g protein — 400 g dough stretched to 32 cm, par-baked 5 min at 250C, 150 g garlic passata, 200 g mozzarella, 200 g cooked chicken breast, 1/2 tsp smoked paprika, baked 10–12 min, weighed to 1 kg with drained roasted peppers.

## How it works

`main.ts` holds the pitch as a constant, validates the kit gate (1–600 characters, single line, no surrounding whitespace, no double spaces, no control characters), writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt`, reads it back, and requires a byte-identical match. No input, no randomness, no network, no clock — the output is identical on every run.

## Why this pitch

The protein is concrete and believable — 400 g dough + 200 g mozzarella + 200 g chicken breast ≈ 140 g protein, weighed to exactly 1 kg after baking — while the eating leads: blistered crust, garlicky tomato, browned mozzarella, smoky chicken. A home oven, shop-bought dough, and steps a first-timer can follow; the closer sends the protein shake to clear its locker.

## Files

- `main.ts` — entrypoint (Node 22, TypeScript, no type annotations)
- `LICENSE` — MIT
- `TEST_RESULTS.md` — QA proof
- `prompt.txt` — build prompt
