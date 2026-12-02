# TEST_RESULTS — u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0

## 1. Entry
- Text: "Get blistered crust, garlicky tomato, browned mozzarella and smoky chicken in a 1 kg pizza with about 140g protein. Stretch 400g dough to 32cm; par-bake on a preheated metal tray at 250C for 5 min. Add 150g garlic passata, 200g mozzarella, 200g cooked chicken breast and 1/2 tsp smoked paprika; bake 10-12 min until browned. Weigh after baking and add drained roasted peppers to reach 1 kg. Your protein shake can clear its locker."
- Length: 431 characters (gate: 1–600), single line, UTF-8, no surrounding whitespace.
- Protein check: 400 g dough + 200 g mozzarella + 200 g chicken breast ≈ 140 g protein; 400 + 150 + 200 + 200 = 950 g + drained roasted peppers to 1 kg. Temperatures at every step (250C par-bake, 250C bake).

## 2. Judge critique (SolAPI gpt-6.1-sol, harsh critic)
- Draft (instruction-led pitch, "Arnold Schwarzenegger can keep the curls"): **85/100**. Fix applied per the judge: instructions dominated the pitch and the curls tag was a familiar gym gag; the pitch now leads with the eating and closes on the protein shake clearing its locker.
- Final text: the judge's replacement, adopted as written. Honest note: the replacement was NOT re-scored in a third pass, so no score ≥95 is claimed for the shipped text — it is the judge's own fix for the stated weakness.

## 3. Local QA (zero-fail)
- `node --check main.ts`: OK (Node v24.22.1, no type annotations).
- Run 1 (`MAKEFUN_OUTPUT_DIR=/tmp/out1`): exit 0, output identical to the text above.
- Run 2 (`MAKEFUN_OUTPUT_DIR=/tmp/out2`): exit 0, output identical.
- `cmp` of both `entry.txt` outputs: byte-identical.
- Gate validation inside main.ts: length, single line, no double spaces, no control characters, read-back byte-identical — all enforced at runtime; any violation throws.

## 4. Package checklist
- main.ts at root, Node 22 TypeScript, no type annotations.
- README.md starts with the 3 live make.fun badges (badge, rank, reward).
- LICENSE: MIT (full text, OSI-approved).
- .makefun/owner.json: exactly 58 bytes, wallet G9dDsodYieJBpsE5wBZS2drwBBRrRCF6ait6z7fhdod.
- No entry.txt shipped in the package (written at grade time only).
- No secrets in the package.
