# The Killing Floor — prototype notes (v0.1)

## Core mechanic: *openings*
One hero breaks something open, and another hero cashes it in, within the same turn.

- Each turn, each of the three heroes acts once, in any order. An action is one tap on an ability and one tap on a foe.
- Foes show exactly what they will do next (intent over their head, and the target hero's initial). There are no dice.
- **Breaking** armour (Crush) or a ward (Shatter, or killing the Acolyte who sustains it) **exposes** the foe and **interrupts** its intent.
- **Exposed** foes take double damage from everything until the end of the turn.
- **Deaths have consequences:**
  - A Bloat bursts on its neighbours.
  - A fallen Shieldbearer exposes its neighbours.
  - A dead Acolyte drops its ally's ward.
  - A dead Knight shakes its neighbours.
  - A dead Necromancer takes every thrall with it.
- A killing blow on an exposed foe **shakes** adjacent minions. When a leader dies, the minions lose their nerve.
- **Shaken** foes flee. If everyone left is shaken, the fight ends in a **rout**, so you never mop up.

Run structure: 6 fights. After each fight, choose one of two random hero upgrades, or Rest.

## Why this shape (versus the brief)
- No grid, movement, action points or dice. Position is just adjacency in a line, which already supports cleave, bursts, guarding and chaining.
- The intended thought is *"if the Hexer breaks that ward first, the Duelist's Reap doubles and the Knight never swings."*
- Forecast chips show only the *direct* result (damage, KILL, BREAK, STUN, EXPOSE). Cascades are left for you to discover.

## Tuning done with simulated players (not real playtests)
- v0: a greedy bot won 40/40 runs and cleared almost every fight in 1 turn. The cause was Reap's free extra action chaining through every low-health minion.
- Fixes:
  - Reap only grants another action when it kills an *exposed* foe.
  - Shaken no longer implies exposed, which removed a self-playing domino.
  - Only leaders break morale.
  - Foes got about 40% more health, and late enemies hit harder.
- Now:
  - Fights last 2–5 turns.
  - Runs die in fights 5–6 about 10–20% of the time with a greedy bot.
  - Best cascades reach ×6–8.

## Unproven
See the candid assessment delivered with this build. Record real sessions in `../PLAYTEST.md`.
