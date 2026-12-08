[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/LILI1211/neon-cup-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/LILI1211/neon-cup-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

# Neon Cup Soccer — Make the Best Soccer Game

A complete, original 4v4 arcade soccer game with a pseudo-3D broadcast camera,
built for the make.fun bounty “Make the best soccer game”
(https://make.fun/bounty/best-soccer-game-20261207-1600,
$100, 50 places, ends Dec 8 2026 16:00 UTC).

One self-contained file: `game/index.html` (inline CSS + JS, no external
requests, no assets). Open it in a desktop browser, pick your match setup,
and press **KICK OFF**.

## How to play

You are **Azure Waves** (blue), attacking the goal on the right. **Crimson Blaze**
(red) attacks the goal on the left. The match is played at the **Neon Dome**
under the floodlights.

- **WASD / Arrow keys** — move (you control the blue player with the gold ring;
  control auto-switches to the blue outfield player nearest the ball)
- **Space** — shoot at goal; hold to charge the power bar (more power = faster shot)
- **Shift** — sprint (drains the stamina bar under your player; standing still refills it)
- **Click** — pass toward the click (a dashed target line shows where the pass goes),
  or shoot if you are in the attacking third
- **P** — pause, **R** — restart match

## The match

- **Pre-match menu:** difficulty (Amateur / Pro / World Class), match length
  (60s / 90s / 120s), and your formation (1-2-1 Balanced, 1-1-2 Attacking,
  2-1-0 Defensive).
- **Two halves** with a half-time break (score + stats so far, then start the 2nd half).
  Up to 3 seconds of stoppage time per half lets a final attack finish.
- **Penalty shootout** if the match is level at full time: 5 kicks each,
  then sudden death. Your kicks: click inside the goal to aim — the keeper
  dives. Then watch your keeper face Crimson's kicks.
- After every goal there is a full-screen **GOAL!** banner with the scorer's
  name, shirt number, match minute and shot speed (km/h), plus confetti and a
  crowd surge. The conceding team kicks off again.
- Corners are taken when the ball crosses the goal line outside the goal mouth.
- Score twice in a row for a **Golden Boot** streak cheer.

## Broadcast presentation — pseudo-3D

- **Tilted broadcast camera (~35–50°):** the pitch renders as a trapezoid — the far
  end smaller, the near end full size — with tiered stands, a humanoid crowd,
  floodlight towers and an evening sky framing the scene. Game logic
  still runs in flat coordinates; only the rendering is projected.
- **Humanoid players (v4, bigger and clearer in v5):** every player is a little
  person — head with hair, team-colour jersey with the shirt number on the chest,
  shorts, and legs that stride while running and plant when idle. Goalkeepers wear
  a distinct kit (yellow for Azure, green for Crimson) so they read instantly.
  Players are 35% bigger with larger numbers and always-visible name labels, so
  they read as people even in a small screenshot thumbnail. Sprinting
  players leave humanoid-shaped afterimages.
- **Humanoid crowd (v5):** the stands are full of little seated spectators — head,
  hair and coloured shirt each, in three tiered rows plus the side stands — not
  dots. On goals they rise and throw their arms up in a wave across the stands.
- **Soft shadows** under every player and the ball; the ball spins and leaves a
  motion trail that grows with shot power; sprinting players leave faint afterimages.
- **Close-up camera:** on every goal and during penalties the camera cuts to a low
  close-up of the goal, then eases back to the broadcast view.
- **0.35× slow-mo replay** after every goal, with a dashed shot-trajectory arc.
- **Crowd reactions:** the stands do a wave on goals, with a live crowd-decibel meter;
  winning the cup sets off confetti fireworks.
- **Cup fixtures frame:** the menu shows the Neon Cup road to the final (quarter-finals,
  semi-final — you are here — final), and full time points to the next fixture.
- **Trophy ceremony:** winning the cup lifts the trophy with confetti, fireworks and
  Man of the Match.

## Broadcast presentation (v2)

- Scoreboard with team badges, half indicator (1ST / 2ND HALF / PENALTIES)
  and a match clock in minutes (90' scale).
- **LUMEN TV commentary ticker** under the pitch with live events
  (kick-off, goals with scorer + speed, corners, half time, penalties, full time).
- **Radar minimap** bottom-right showing all players and the ball.
- **Full-time stats panel:** possession, shots (on target), passes completed,
  corners, saves, goal scorers list and **Man of the Match**.

## The teams

- **Azure Waves** — 1 Kai Voss (GK), 4 Leo Marsh, 8 Nico Reed, 9 Finn Hale.
- **Crimson Blaze** — 1 Max Stone (GK), 5 Rex Cole, 7 Ash Volt, 10 Zed Blaze.
- 4 players each: goalkeeper, defender, midfielder, forward.
- AI teammates hold formation, chase loose balls, pass upfield and shoot
  from range; the goalkeeper tracks the ball and dives to clear danger.
- Crimson AI does the same, so matches swing both ways. Difficulty changes
  Crimson's speed and shooting.

## The stadium

Striped grass, full markings (centre circle + spot, penalty boxes and arcs,
penalty spots, six-yard boxes, corner arcs), goal nets, humanoid spectators in
the stands who rise and wave when a goal goes in, and fictional sponsor boards
around the ground: NEON COLA, VOLT ENERGY, LUMEN TV, PIXEL AIR, ORBIT BANK.

## Playtest results (headless, Playwright bot)

- **v5 playtest (headless Chrome via CDP, 25 checks, all passed):** the crowd is
  humanoid spectators (186 in the top stands + 36 on the sides, each with head,
  hair and coloured shirt; arms up in a wave on goals); players are 35% bigger
  with larger numbers and names and read as little people even in a 250 px
  thumbnail; the menu overlay is light enough that the stadium, players and
  crowd show through behind it. Menu → kick-off → goals on both sides →
  half-time → 2nd half → full time with trophy → penalty shootout to a
  decision → R restart all verified, no page exceptions. Screenshots visually
  inspected at full size and downscaled: players and crowd read as people, not dots.
- **v4 playtest (headless Chrome via CDP, 21 checks, all passed):** humanoid
  players render as little people (head, jersey with number, shorts, striding
  legs); run-cycle animation advances while moving; goalkeepers wear distinct
  kits (yellow Kai, green Max). Menu → kick-off → goals on both sides →
  half-time → 2nd half → full time with trophy → penalty shootout to a
  decision → R restart all verified, no page exceptions. Screenshots visually
  inspected: players read as people, not circles.
- No console errors in any run. No external requests.
- Menu → kick-off → 1st half → half-time → 2nd half → full time verified;
  forced-goal run showed the GOAL! banner ("Finn Hale (#9, Azure Waves) • 5' • 118 km/h")
  and play resumed at 1–0.
- Penalty shootout verified end-to-end (forced 1–1 at the end of the 2nd half):
  user kicks by clicking in the goal, AI kicks automatic, shootout finished
  3–3 on kicks / 4–4 overall in one run. Sudden death verified deterministically:
  a level 4–4 after round 5 advanced to round 6 instead of ending in a draw.
  Two playtest bugs found and fixed along the way: the shootout used to end
  tied after 5 rounds, and completed passes were never counted.
- Stamina verified: sprinting with Shift dropped the controlled player's
  stamina from 100 to ~53 in 2.5 s.
- Balance, 3 × 60-second Pro matches (random-input bot): 3–4, 2–4, 1–0 —
  goals on both sides in every match. A final full match ended 4–3 on
  penalties with sane stats (shots 2–0, passes 1/1 – 19/25, corners 0–0,
  saves 2–1).
- Earlier v1 runs caught and fixed a real bug: goal credit was swapped
  (right-goal entries were credited to Crimson); the goalkeeper and AI
  shooting were then rebalanced across three further 8-round runs.

## Screenshots

- `screenshots/1-menu.png` — pre-match menu (difficulty / length / formation)
- `screenshots/2-play.png` — mid-match play (humanoid players, radar, stamina bar, ticker)
- `screenshots/3-goal.png` — GOAL! banner with scorer, minute and shot speed
- `screenshots/4-fulltime.png` — full-time stats after a penalty shootout

All are real renders of the game's own code, 1000×1000, each under 256 KiB.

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
