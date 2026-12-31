[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/bkcelgoog-ops/curling-clash/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/bkcelgoog-ops/curling-clash/reward.svg)

# Curling Clash — a complete curling game in one HTML file

Open `index.html` in any modern browser. No build step, no dependencies, no network calls.

## What it is
You (red) vs an AI skip (yellow) over 4 ends, 8 stones per team per end.
Real curling rules: alternate throws, hammer (last stone) goes to the loser of
the previous end, hog-line rule, only the team closest to the button scores —
one point per stone closer than the opponent's best.

## Physics
- Kinetic friction deceleration; stones curl laterally as they slow, direction
  set by in-turn / straight / out-turn.
- Elastic stone–stone collisions with restitution and positional separation,
  sub-stepped so takeout-weight hits stay stable.
- Sweeping temporarily lowers friction and curl, so a swept stone runs
  farther and straighter — exactly like the real thing.

## Curling-specific skills layer
- **Ice conditions** re-rolled every end (fast / standard / slow): friction and
  curl change, and the aim guide simulates the same ice, so reading the ice matters.
- **Sweep stamina**: sweeping drains a stamina bar; an empty bar halves its
  effect, and it recovers while you rest.
- **Hot-hand combo**: consecutive stones in the house build a combo that earns
  skill energy faster; knocking opponent stones out earns energy too.
- **Three skills** (spend energy, apply to your next stone, refundable):
  Precision preview (exact stopping + impact points), Power sweep (double
  sweeping, no stamina), Steady hand (curl halved).

## Controls
- Move the mouse on the ice to aim the dashed guide (ghost stone shows where
  draw weight stops); click the ice to throw. Aim freezes when the pointer
  leaves the sheet, so using the Throw button never shifts your line.
- Power slider labelled by shot type: guard / draw / takeout / heavy takeout.
- Hold Sweep (or Space) while your stone slides.
- "Watch Muse play" auto-demo: the red stones play themselves with called
  tactics (takeout / guard / hammer draw), auto-sweeping and skill use.
- Chinese / English toggle (auto-detected from browser language).

## AI opponent
Reads the house each throw: takeout when you sit shot close, guard when it
holds shot, otherwise draw toward the button — with human-like error.

Built for the [make.fun](https://make.fun) bounty "Make the best curling game":
https://make.fun/bounty/best-curling-game-20261228-2125
