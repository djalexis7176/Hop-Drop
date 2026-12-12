# NPBC Hop Drop: ver.14

**Part-Time layers + clearer mistakes** (Dec 12, 2026)

A phone game for learning the North Park Beer Co. tap list: catch each falling ingredient (hops, grain & yeast, ABV, IBU, flavors) in the right glass.

> Not affiliated with North Park Beer Co. This is an unofficial app for educational and entertainment purposes only. It uses NPBC's publicly available information, with placeholders where information is unknown. Nothing is guaranteed to be accurate.

## What's new in ver.14

- Part-Time Shift now fills the glass with lettered layers as you catch ingredients (Ci, Co, 2R, 7.5%, 🍋…), the same as Full-Time and up. You still have to know what's missing.
- Wrong catches now show a bigger red message explaining why it was wrong and where that ingredient belongs, e.g. 'Lemon is not in Freshie, but it is in Hop-Fu!, Birdie'.
- The message stays fully visible for about 5 seconds, then fades away over about 1.5 seconds.
- Two mistakes in a row: if the first message is still fully visible, the new one replaces it. If the first is already fading, the new one appears on top and the old one keeps fading underneath.
- On every level except Cicerone (the final exam only shows a short '💥 Crack!' and explains everything on the score card). Training uses the same message instead of the short toast.
- The message pauses with the game.

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | The whole game (must keep this exact name for GitHub Pages) |
| `manifest.webmanifest` | Home-screen name and icon settings (Android) |
| `icon-192.png`, `icon-512.png` | App icons |
| `README.md` | This file |

## Updating the game on GitHub

1. Unzip the version folder.
2. In the `hop-drop` repo: **Add file → Upload files**, add every file from inside the folder (not the folder itself), and commit.
3. Wait 1–2 minutes for Pages to rebuild, refresh the game, and check the version on the start page.

Saved scores, badges, level points and progress live in your phone's browser and carry over between versions. Use **Scores → Save my progress to file** to back them up.

## Roadmap: remembering players over time

Long-term memory is being added in small steps so nothing breaks:

- **Step 1 (ver.8, done):** this device remembers your name, badges (earned and "earned before"), total and per-level points, skips, and your last game, with Welcome back + Continue. One file backs it all up and merges on another device.
- **Step 2:** player profiles. More than one player on the same phone, with a switcher on the start page.
- **Step 3:** points ranks and a progress page (points over time, badge counts, best phase per level).
- **Step 4:** automatic sync between devices. This needs a small online service (for example a free cloud database or a private GitHub Gist), so it's a bigger step.
- **Later (noted only):** compare scores or compete with other players.

## Version history

### ver.8: Tap to drop, skips & welcome back (Dec 4, 2026)

- Tap any falling ingredient to drop it fast. No more waiting for it to drift all the way down. It still has to land in the right glass.
- Skip ahead: Training → Part-Time, and Part-Time → Full-Time. Skip before a game (start page), during one (pause menu or between phases), or after one (score card). That's the last skip: Manager and up must be earned, or picked on the start page.
- Skipped levels don't earn a badge. The skip is logged on your record.
- Badges: tap “I earned this before” to mark a badge you earned in an earlier game or on another device. Tap again to undo.
- Welcome back: the start page remembers you and shows your total level points, badges and last game, with a one-tap Continue (same beers, the next phase or next level you haven't cleared).
- Level points: every game's score now adds up, per level and in total, shown on the start page and the badges page. Replay finished levels to earn badges again and build points.
- Scores → Save my progress to file now backs up badges, level points and progress along with every game. Loading a file merges it and never lowers what you've earned.

### ver.9: Pick your taproom (Dec 5, 2026)

- 📍 Location on the start page: Crown Point, North Park or All locations (Bankers Hill coming soon). The game uses only the house beers poured there, and your choice is remembered until you change it.
- Crown Point: 13 house beers – Hop-Fu!, Origins of Fu!, Fu! Express, Freshie Fresh, Interpretive Dance, TDH Geometric Galaxy, TDH Aroma Constrictor, Keen On Peacharine, Birdie To Bogey, Shared Detour, NP Dunkel, Dublin Phenix and Dark Side of the Fu!. North Park: the same 17 as before. All locations: 18.
- New beer: Keen On Peacharine (Crown Point) – TDH hazy DIPA, 8.5%, hops Citra (3×, the lead dry-hop), Nelson Sauvin, Peacharine and Rakau; flavors peach, stone fruit and gummy bears. It's in the Hazies group.
- Beer groups, decoys, Random and Pick my own all follow your location. Cicerone is now every house beer at your location, split into 3 even flights.
- One career for every location: badges, level points and progress carry over when you switch.
- Score history and Welcome back show the location of each game; Continue returns to that location. Older games count as North Park.
- Grain & yeast are now labelled 'typical for style': NPBC publishes hops, ABV and IBU but not its malt or yeast.
- Beer data now matches the NPBC Study Cards app (website tap lists Dec 4 + in-store photos Dec 5); the build checks hops, ABV, IBU and locations against it.

### ver.10: Layered glasses (Dec 5, 2026)

- Full-Time, Manager, Brewer and Head Brewer: every ingredient you catch now stacks inside the glass as its own layer, in the order you caught it, with horizontal lines between layers.
- Each layer has a short tag: hops Ci (Citra), Co (Columbus), Mo (Mosaic), Ns (Nelson Sauvin)…; grain & yeast 2R (2-row), Pils, Oat, Wht, LA3 (London Ale III)…; ABV like 7.5%; IBU like 65i; flavors as their emoji (🍋 🌲 🫐).
- A lead dry-hop caught 3 times shows 3 Ci layers, so a full glass shows exactly what's in it and how many of each.
- The tags only show what you've caught, not what's missing: you still need to know the recipe and the amounts. Faint lines above the beer mark how many layers are left.
- When a glass holds many ingredients, the layers split into 2–4 tags side by side so the letters stay readable.
- Training keeps its checklist letters; Part-Time and Cicerone stay letter-free; the rack glasses at the bottom stay plain.

### ver.11: Export beer cards (Dec 11, 2026)

- New button on the start page under 📍 Location: Export beer cards (glass diagrams). It makes one document with a card for every house beer at your chosen location.
- Each card shows the beer's full glass, every ingredient stacked as a layer from the bottom: grain & yeast → hops → ABV → IBU → flavors on top, each group starting on its own row with a thick line between groups, and a colored tab on each layer.
- The lead dry-hop appears 2× (DDH) or 3× (TDH), so the layers add up to everything the glass needs in the Everything phase.
- Beside each glass is a key: every tag spelled out (Ci = Citra, LA3 = London Ale III Yeast, 🍑 = Peach…) by group, with the lead dry-hop marked ×2 or ×3.
- Download document saves an HTML file that opens in any browser; Print / Save PDF opens the print dialog so you can print or save a PDF.
- Cards stay whole when printed, 2 per page (Crown Point = 7 pages).

### ver.12: Flavor sources + sticky menu buttons (Dec 12, 2026)

- Fixed: 'Show beers in this game' drew every glass full with 'undefined%' and no flavors. (The ver.11 export had replaced the drawing code by accident.) The glasses show each beer's ingredients and flavor icons again.
- New: every flavor now says where it comes from, e.g. 🫐 Blueberry (Mosaic hop), 🍋 Lemon (Citra hop), 🍑 Peach (Galaxy hop + London Ale III yeast), ☕ Roast (roasted barley).
- The flavor sources are under every glass on the score card, on 'Beers in this game', and in the exported beer cards.
- Sources follow each hop's usual flavors (the same hop descriptions as the Study Cards Hops tab) and the malt or yeast for the style. NPBC doesn't say which ingredient gives each note; a few notes say 'hop blend' where no single hop is known for that flavor.
- New: a small button bar is locked at the top of the score card, Beers in this game, How to play, What's new, Scores and Badges. It has the same buttons as the bottom of each page (← Score card / 🍺 Beers in game, Next ▶︎, Retry, Play again, 💾, Menu, ✕ Close) plus ⬆︎ back to top, so you don't have to scroll to the bottom to move on.

### ver.13: Unofficial-app note (Dec 12, 2026)

- The start page now has a short note: Not affiliated with North Park Beer Co. This is an unofficial app for educational and entertainment purposes only. It uses NPBC's publicly available information, with placeholders where information is unknown. Nothing is guaranteed to be accurate.
- The same note is in How to play and at the end of exported beer cards.

### ver.14: Part-Time layers + clearer mistakes (Dec 12, 2026)  ← current

- Part-Time Shift now fills the glass with lettered layers as you catch ingredients (Ci, Co, 2R, 7.5%, 🍋…), the same as Full-Time and up. You still have to know what's missing.
- Wrong catches now show a bigger red message explaining why it was wrong and where that ingredient belongs, e.g. 'Lemon is not in Freshie, but it is in Hop-Fu!, Birdie'.
- The message stays fully visible for about 5 seconds, then fades away over about 1.5 seconds.
- Two mistakes in a row: if the first message is still fully visible, the new one replaces it. If the first is already fading, the new one appears on top and the old one keeps fading underneath.
- On every level except Cicerone (the final exam only shows a short '💥 Crack!' and explains everything on the score card). Training uses the same message instead of the short toast.
- The message pauses with the game.

### ver.7: Full pints & phases (Dec 4, 2026)

- Score card glasses are now divided by recipe units and fill from the bottom. Caught = beer color, wrong catch = red, fell past = blue, never fell = clear. Get everything right and you see a full pint with a foam head (e.g. Freshie Mosaic 2/2 = a full glass; 1/2 = half full).
- Over-pours foam over the rim of the score-card glass.
- Every career level is now a series of phases with the SAME beers: Hops → Grain & yeast → ABV & IBU → Flavors → Everything mixed.
- After each phase you choose: Next phase, Replay this phase, or End game & see the score card. Lose a phase and you can retry just that phase.
- Clear the mixed phase to finish the level, then tap Next level to keep going with the same beers.
- Difficulty climbs in small steps: Part-Time (no letters, 2 falling, 5 lives) → Full-Time (faster, 4 lives, decoys) → Manager (mixed phases, 3 falling, foam over-pours) → Brewer (2 big phases) → Head Brewer (one all-mixed phase, 4 falling, shuffled rack) → Cicerone (3 flights of everything). Each phase is a little faster than the last, and lives refill each phase.
- Start page: 'Start at' lets you jump to any phase of the chosen level; cleared phases get a ✓.

### ver.6: Career mode, recipes & badges (Dec 4, 2026)

- Optional player name on the start page, used on your score history and your name-tag badge.
- Career levels: Employee in Training → Part-Time Shift → Full-Time Shift → Manager → Brewer → Head Brewer → Cicerone, plus Free play.
- Employee in Training (tutor mode): letters next to the glass show what it needs (Kr, Co ×3, Ci…) and tick off as you catch them; one glass at a time, tapping another glass swaps it in; no lives lost. Train on Hops, Grain & yeast, ABV & IBU and Flavors, then you're 'ready for experience mode'.
- Recipes have amounts: each ingredient once, except the lead dry-hop of a DDH beer (2×) or TDH beer (3×).
- Extra pours: in Training, Part-Time and Full-Time an extra falls through the glass ('Already in!'). No effect in Training, counts as a miss above it. From Manager up the glass foams over: partial (half) credit for that ingredient and not a perfect pour.
- Perfect pours (exact recipe) glow gold with a ⭐; over-poured glasses show foam.
- Score card explains over-pours, e.g. 'Hop-Fu! has Citra but you put it in 3× (recipe 2×). The extra Citra could have gone into Origins Fu'.
- Badges for each level: Name Tag, Tip Jar Coin, First Dollar Tip, Keys to the Taproom, Mash Paddle, Golden Tap Handle, and the Cicerone Gold Medal for a perfect score on all 17 house beers.
- Career tracking: how many times you've played and completed each level, and how many of each badge you've earned (Badges screen).

### ver.5: Glass points & clear glasses (Dec 4, 2026)

- Score card glasses start clear and empty, with water droplets; only what you caught fills in.
- Caught correctly = the beer's own color, missed = blue, caught in the wrong glass = red (labels on the right).
- Glass points: every glass is worth at least 100. Each ingredient is worth 100 ÷ the number of ingredients (2 ingredients = 50 each, 5 = 20 each); beers with more than 5 ingredients get 20 per ingredient (6 = 120).
- Each glass shows its points plus a bar with caught / missed / wrong / empty percentages.
- Game total at the top of the score card (for example 260 / 620 glass points), also shown in the score history.
- Score card now shows every glass in the game, not just the ones with mistakes.

### ver.4: New start page, scores & what's new (Dec 4, 2026)

- New 'Taproom Night' start page with drop-down menus for difficulty, beers and what falls.
- Score card glasses now fill each ingredient's band with its result color: green caught and blue missed (labels on the left), red wrong glass (labels on the right).
- End-of-game screen always opens on your score card; 'Show beers in this game' is a button.
- Score history: every finished game is saved with your player name; view any past score card, delete games, save all scores to a file and load them on another device.
- Score files include player name, date and app version, ready for a future compare / compete feature.
- In-game 'What's new' page (this list) showing which version you're playing.
- README.md in each version folder.

### ver.3: Aligned diagrams (Dec 3, 2026)

- Every ingredient sits at the same height on every glass so you can follow one line across beers.
- Glasses drawn in each beer's own color.
- Score card shows all ingredients from the game, with gray for ones that never fell.

### ver.2: Score diagrams (Dec 3, 2026)

- End-of-game glass diagrams: caught (green), missed (blue) and wrong-glass (red) lines with notes.
- 'Show beers in this game' view listing what goes in every glass, plus other ingredients under each glass.
- 'End game & see results' (pause menu) and 'Finish & see results' (round clear) so winners see results too.
- Version label on the menu.

### ver.1: First release (Dec 3, 2026)

- Catch falling ingredients in the right North Park Beer Co. glass: tap glasses up from the rack, slide them together, tap to send them back.
- Hops, grain & yeast, ABV, IBU and flavor notes for the 17 North Park house beers.
- Cracks spill the beer and cost a life; decoys from other beers should be dodged.
- Easy / Normal / Advanced (Advanced adds the dry-hop rule: TDH 3x, DDH 2x, otherwise 1x).
- Beer presets (Fu! family, Hazies, Pils/German/dark, random, pick your own) and a level ladder.
- 'Learn from the cracks' list at the end of a game.

---
Data: hops, ABV, IBU and flavors from NPBC's tap lists for North Park and Crown Point (northparkbeerco.com, Dec 4, 2026, plus in-store photos, Dec 5). Grain & yeast are typical for each style; NPBC doesn't publish its malt or yeast.
