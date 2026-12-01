# 🦐 Shrimpion

### The daily trivia dive where rarer answers sink deeper.

Shrimpion is a browser-based trivia game inspired by the daily dive format of [Krillion](https://krillion.io/), rebuilt with original prompts, copy, artwork, scoring language, and interface styling. The curated pool focuses on familiar subjects from geography, nature, science, culture, food, history, and sports. Every answer sends your shrimp buddy deeper into a themed world — the more unexpected the answer, the deeper the dive.

[**Play Shrimpion →**](https://gg-flipper.github.io/shrimpion/)

## What is inside

- **Daily Dive** — seven prompts with a fresh daily challenge.
- **Unlimited Ocean** — keep diving with an endless stream of prompts.
- **Themed Packs** — switch between ocean, cinema, geography, and other visual worlds.
- **Shrimp Relay** — a same-device party mode for passing the keyboard around.
- **Answer tiers** — move from Plankton to the ultimate **One in a Shrimpion** result.
- **Field guide** — browse your discovered answers and saved dive history.
- **Dive buddies** — unlock and equip illustrated companions.
- **Offline-first storage** — scores, settings, and progress stay in your browser.
- **Optional live lookup** — Wikipedia and Wikidata can verify submitted answers; disable it in Settings whenever you want.

## Run locally

Shrimpion has no build step and no package dependencies.

```sh
git clone https://github.com/GG-FLIPPER/shrimpion.git
cd shrimpion
python3 -m http.server 4173
```

Open <http://localhost:4173> in a browser. You can also open `index.html` directly, but a local server provides the most consistent browser behavior.

## How to play

1. Pick a mode from the menu.
2. Read the prompt and type the answer that feels right.
3. Submit before the timer expires.
4. Watch the depth meter reveal how rare your answer was.
5. Use the archive, wardrobe, and field guide to track your progress.

The game is designed for keyboard and mouse, with touch-friendly controls for smaller screens. Sound, high-contrast colors, answer corrections, live lookup, and low-power mode are available in Settings.

## Project layout

```text
index.html   App shell and dialogs
app.js       Game state, prompts, rendering, audio, and interactions
styles.css   Pixel-inspired responsive visual system
```

## Privacy

Shrimpion does not require an account or a backend. Local progress is stored with `localStorage` in your browser. If **Live Archive Search** is enabled, the current prompt and submitted answer may be sent to the public Wikipedia/Wikidata APIs to check niche entries. Turning the setting off keeps play local.

## Attribution

Shrimpion is an independent, original project inspired by the broad idea of rare-answer daily trivia. It is not affiliated with or endorsed by Krillion. Krillion's [FAQ](https://krillion.io/faq) and [themed packs](https://krillion.io/packs) were consulted only as product references; Shrimpion's content and implementation are its own.

## License

The repository is published publicly for personal use, learning, and experimentation. See the repository history for the complete source.
