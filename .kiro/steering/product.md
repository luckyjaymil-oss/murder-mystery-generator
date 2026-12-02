# Murder-Mystery Generator

## Product
A Halloween murder-mystery game generator. The player types one sentence and
gets a complete playable mystery: 5–6 characters, a murderer, tarot-style clue
spreads, and a six-act storyboard. After the accusation round, a truth recap
reveals what really happened.

## Joining a game
Each generated game issues a 6-digit invite code and a QR code. Friends join
the same game by typing the code or scanning the QR code.

## Tech
Static single-page app (`index.html`, no server). Built with Kiro for the
Kiroween 2026 hackathon, category Frankenstein.

## Rules for changes
- Keep the generator deterministic enough that one sentence always yields a
  complete game: characters, murderer, clues, storyboard, recap.
- Never leave a game without an accusation step and a truth recap.
- Invite codes are 6 digits; QR codes must encode the same game as the code.
