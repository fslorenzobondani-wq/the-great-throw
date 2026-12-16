# CLAUDE.md · The Great Throw

## What it is
A browser game for the Vibe Coding final project (Elisava). Players throw flags at a spinning circus wheel with faceless, censored world leaders. Laptop = target screen, phone = controller (paired after picking the countries). Real data: petrol prices, exchange rates, Brent, weather, live cams.

## About me
Lorenzo — fashion editor and creative director, not a developer. Explain changes in plain words.

## Stack
HTML, CSS, JS in a single `index.html`. No build step. GitHub Pages.

## Rules
- Text in the game only in English, and only on: the How to Play screen, the news ticker on the character selection, the scenario cards (headline explaining the duel), the "PLAYER n THROWS" sign in the duel, the who-starts screens (MONEY VALUE, SAME CURRENCY · PUBLIC DEBT, UNVERIFIED / NORTH KOREA STARTS), the leader-hit screen, the battle result and the final WINS! screen; everything else: icons, flags, colours, numbers.
- Characters are named after nations, never people; no words put in politicians' mouths.
- Soundtrack: `audio/soundtrack.mp3`, played with Web Audio (real visualiser, tape-stop on crash). Lorenzo chose to host the file in the repo knowing it is public.
- No API keys or personal data in the repository.

## How to work
- Tell me the plan before changing code; one change at a time.
- When I say "save version": copy index.html to versions/vN.html, add an entry to process.md, commit "vN: what changed".
- Ask before adding a library or a paid service.
