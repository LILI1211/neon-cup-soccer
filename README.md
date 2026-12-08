[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/LILI1211/neon-cup-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/LILI1211/neon-cup-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

# Neon Cup Soccer — Make the Best Soccer Game

A complete, original 4v4 top-down arcade soccer game built for the make.fun bounty
“Make the best soccer game”
(https://make.fun/bounty/best-soccer-game-20261207-1600,
$100, 50 places, ends Dec 8 2026 16:00 UTC).

One self-contained file: `game/index.html` (inline CSS + JS, no external
requests, no assets). Open it in a desktop browser and press **Kick Off**.

## How to play

You are **Azure** (blue), attacking the goal on the right. Crimson (red)
attacks the goal on the left.

- **WASD / Arrow keys** — move (you control the blue player with the gold ring;
  control auto-switches to the blue outfield player nearest the ball)
- **Space** — shoot at goal; hold to charge for more power
- **Shift** — sprint
- **Click** — pass toward the click, or shoot if you are in the attacking third
- **P** — pause, **R** — restart the match

## The match

- 90-second match clock with a live scoreboard. The match ends at full time
  with a result screen (win / draw / loss) and a Play Again button.
- If time expires while an attack is still live, up to 3 seconds of stoppage
  time are played so the final attack can finish.
- After every goal there is a short celebration (confetti + message) and the
  conceding team kicks off again.
- Score twice in a row for a **Golden Boot** streak cheer.

## The teams

- 4 players each: goalkeeper, defender, midfielder, forward.
- AI teammates hold formation, chase loose balls, pass upfield and shoot
  from range; the goalkeeper tracks the ball and dives to clear danger.
- Crimson AI does the same, so matches swing both ways.

## Playtest results (headless, Playwright bot)

- No console errors in any run. No external JS/CSS.
- Final balance run, 8 × 30-second matches: Azure won 5, lost 1, drew 2
  (goals 6–1). A full 90-second unattended match ended at full time after
  91.1 s of wall time with a result screen.
- Earlier runs caught and fixed a real bug: goal credit was swapped
  (right-goal entries were credited to Crimson); the goalkeeper and AI
  shooting were then rebalanced across three further 8-round runs.

## Screenshots

- `screenshots/1-start.png` — kick-off
- `screenshots/2-play.png` — mid-match play
- `screenshots/3-end.png` — full-time result screen
- `screenshots/4-goal.png` — goal moment with confetti

All are real renders of the game's own code, 1280×900, each under 256 KiB.

## Run it

```sh
node serve.ts
# open http://localhost:8080
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
into `/output` and writes `dossier.json` there for the judge:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
