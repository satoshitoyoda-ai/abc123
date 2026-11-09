# ABC 123 — prototype v0.1

A small offline web app for a 4-year-old: letters (name → sound → word) and numbers (count, "how many?", a 1–10 board walk), with English and Japanese shown together and spoken one language at a time.

## Install on iPad / iPhone
1. Open the site URL in **Safari**.
2. Share → **Add to Home Screen**.
3. Open it from the Home Screen once while online (it then works offline).
4. Parent settings: **hold the ⚙︎ button (top right) for 2 seconds** → set the child's name and Toshi's photo.
5. Optional: Settings → Accessibility → **Guided Access** to lock the device to this app.

## Privacy
No accounts, ads, analytics or network calls. Name, photo and progress stay in the device's local storage.

## Updating
After changing files, bump `VERSION` in `sw.js` so devices pick up the new version (open the app twice).

## What's new in v0.5
- Built from the first school progress sheet. New games: **Shapes**, **What comes next?** (patterns), **First, second**, **Big and small** (lowercase), **Hear it** (sound to letter), **My name**, **Write my name**, **Write numbers**, **Keep counting** (on to 120, by 10s, 5s, 2s), **Blast off** (count backwards), **Make 10** (add, take away, build and break apart ten).
- **Write** now teaches stroke order for capitals and digits: green start dot, arrow, one stroke at a time, fading over 3 levels. Lowercase keeps the colour-in check.
- **How many?** goes up to 20 objects.
- The game screen shows today's picks (rotating by day) with an **All games** tile. The lesson offers a rotating goal game, and every other day's home mission is an off-screen skill with a grown-up tip.
- Parent view: **School goals** table (app results only) and a last-name field.

## What's new in v0.4
- **Practice letters** (set in the parent panel): they get their own 🎯 game (say it, tap every one, find it, picture to letter, then write), come first in the daily lesson, and appear more often in the other letter games. Wrong choices are look-alike capitals.
- Letter activities are English only. Number activities stay bilingual.
- First sound no longer offers C, K and Q against each other.

## What's new in v0.3
- 4 new games: **First sound** (which picture starts with this letter), **Spell it** (put letters in order; the child's own name from level 2), **Number match** (numeral → dots / ten-frames, up to 20), **Which is more?** (and "fewer" at level 3).
- **Levels** for every scored game. 3 first-try rounds in a row → up one; 2 rounds in a row needing help → down one. The child never sees levels or scores.
- **Parent view → "What was played":** pick a day to see rounds per game, % right on the first try, and every round with its time, level, question and result (first try / 2nd try / needed help, plus level changes). Levels can be set by hand there.

## What's in v0.1
- Session: hello → letter card → find the letter (+1 review) → child picks *How many?* or *Toshi's walk* → EN/JP bridge → home mission → bye.
- Two sessions a day, then "Toshi is resting".
- Mastery = correct on 3 separate days (parent panel).
- Speech uses the device voices (EN/JP). Family recordings come in the MVP.
