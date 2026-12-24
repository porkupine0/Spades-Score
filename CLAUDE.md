# Spades scorekeeper
One of 13 card game apps that open on their own or from Card Night (porkupine0/card-night). The whole app is `index.html`: no build step. Live at https://porkupine0.github.io/Spades-Score/, served from `main`.

## Shared code: don't edit it here
- **Claude helper** (between `ai:css:start` / `ai:js:start` and their `end` markers) is generated. Edit `source/claude/` in card-night, then run `node source/claude/ai-inject.js ../Spades-Score source/claude/adapters/spades.js` from there. This game's part is that adapter file. The model is set once, in `ai-module.js`.
- **Game history** (the `game history (shared module…)` block) is the same code in 12 games. This game's part is the `HX` object just above it. A fix to the shared block goes into every game.
- **Paused games** (between `pause:css:start` / `pause:js:start` and their `end` markers) is generated too. Edit `source/pause/` in card-night, then run `node source/pause/inject.js ../Spades-Score source/pause/adapters/spades.js` from there.

## House rules (scoring is in `scoreHand(h, t)` and `run()`)
- Two teams of 2, to 500. Bids don't have to add up to 13: show the total, never block it.
- Making the bid is 10 per trick bid. Extra tricks are bags and score **0** points. Set is −10 per trick bid.
- Every 10 bags cost 100, then the count starts over.
- Nil is +100 / −100 for that player alone; the partner still plays their own bid. "Lose at −200" and blind nil are options, off by default.
- Tricks a nil bidder takes count as bags, not toward the partner's bid. The group never confirmed this one: ask before relying on it.

## Rules that must hold
- Saved data: `spades-scorekeeper-v1` for the game in progress, the History key, and `spades-paused-v1` for paused games (whole saved games, not in backups). Old saves and backups must keep loading, so new fields are optional.
- Every key is shared with other apps on the same site. The Claude key lives in `cards-claude-key` and never goes into a backup.
- Card Night reads this game's History and saved game directly. Changing either format means changing card-night too.
- How to play is also what the Claude helper answers from. When a rule changes, change the guide with it.
- `sw.js` loads the page from the network first, so editing `index.html` needs no cache bump.

## What the group likes in every game
Fast entry with big taps, a dealer tracker, edit and undo, gaps to the leader and the next player up, fun stats and awards, and the screen staying on.

## Checking a change
There are no test files here. For pausing or saving, run `NODE_PATH=$(npm root -g) node source/pause/check.js ../Spades-Score spades` from card-night. For anything else, play a full game in Playwright at 390 px wide (`NODE_PATH=$(npm root -g)`, Chromium is preinstalled), check the score by hand, and check for page errors. Then push to `main`.
