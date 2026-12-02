# Murder-Mystery Generator (剧本杀生成器 · 万圣夜谋杀谜案)

> Type one sentence, get a full playable murder mystery — characters, murderer, tarot clues and a six-act storyboard; friends join by code or QR.

A Halloween murder-mystery game generator built in Kiro (Frankenstein). Type one sentence and it generates a complete playable mystery: 5–6 characters, the murderer, tarot-style clue spreads, and a six-act canvas storyboard, ending with an accusation round and a truth recap. Each game issues a 6-digit invite code and a QR code so friends can join the same game by typing the code or scanning. Built with Kiro; tarot spreads and storyboard build on two earlier prototypes (tarot app, canvas director platform).

- **Built with:** Kiro, HTML/CSS/JS
- **Category:** Frankenstein (Kiroween 2026)

## How to play

1. Type one sentence (e.g. “On Halloween night, a magician died in the castle”) and click Generate.
2. You get a full game: 5–6 characters (including the murderer, each with a motive and a secret script), 10 tarot clue cards (3 key clues uniquely identify the murderer), and a six-act storyboard.
3. Play with friends: every game issues a 6-digit invite code and a QR code. Friends type the code or scan it to join the same game.
4. Accuse the murderer in public. The truth timeline then replays the whole case and gives you a detective rating.

## Run locally

Static single-page app — no build step, no backend:

```bash
# Open index.html directly in a browser, or serve it locally:
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Project structure

```
.
├── index.html                  # The game (static single page)
├── assets/
│   └── mansion.webp            # Haunted-mansion hero image
├── .kiro/
│   ├── steering/product.md     # Product notes (Kiro steering)
│   └── specs/murder-mystery-generator/requirements.md  # Requirements spec
└── README.md
```

## Notes

- Kiroween 2026 entry, built with Kiro.
- Generation is deterministic: the same invite code always reproduces the same game, so friends can replay and compare.
- The game itself is in Chinese; the demo video includes English subtitles.
