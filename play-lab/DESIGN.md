# Play Laboratory — design notes

> **Superseded (Dec 2026).** Direction changed from mechanical toys to small complete combat loops. Current prototype: `killing-floor/` (see its NOTES.md). Tether is archived in `archive/tether/`. Siphon, Glyph and Rewind below are **not** being pursued as written.

Status (historical): one experiment built (Tether), three proposed.
Everything here is **hypothesis** until it has playtest observations behind it (see `PLAYTEST.md`).

---

## 1. What we are looking for

One small physical interaction that is pleasurable on its own, keeps gaining meaning in new contexts, and could later carry tactics, exploration, puzzles and story without having to be replaced.

### What makes Fruit Ninja work (what we are borrowing)

| Property | Fruit Ninja | Lesson for us |
|---|---|---|
| The verb is the gesture | A swipe *is* a cut. Nothing sits between intention and result. | Every core verb should be one gesture whose shape matches what it means. |
| Response happens instantly | The fruit splits under your finger in the same frame. | Show the consequence on contact, then let the slower consequences play out. |
| Every target reacts differently | Fruit, bombs and pomegranates react differently to the same swipe. | Keep a small vocabulary of verbs and a varied set of materials that answer them. |
| Combos come free | One long swipe through three fruit is a combo. Nobody teaches it. | Higher-level play should emerge from the same verb, not from new buttons. |
| It sounds and feels physical | Wet slices, a different sound per fruit. | Each material needs its own audio and motion character, not one generic "juice". |

What we are **not** borrowing: reflex pressure, timers, or score as the only reason to play. Our game is tactical, so the gesture should express *intention* and leave time to think.

### The six scales applied to the lab

| Scale | Question each experiment must answer in the first 10 seconds |
|---|---|
| Tactile | Is touching an object pleasant even when nothing happens? |
| Mechanical | Is performing the verb satisfying in itself? |
| Tactical | Can I set up a consequence and watch it land? |
| Situational | Does a messy arrangement invite a "what if I…"? |
| Developmental | Can I picture this verb getting stronger or stranger with progression? |
| Narrative | Could a character, place or story be *about* this verb? |

---

## 2. Lab line-up

I folded the brief's four territories into four experiments, each centred on one gesture that is clearly different from the others.

| # | Experiment | Core gesture | Territories covered | Status |
|---|---|---|---|---|
| 1 | **Tether** | Drag from object to object (tie). Drag to empty space (throw). Swipe (cut). | Connecting/severing, transferring properties, momentum, positioning | **Built (v0.1)** |
| 2 | **Siphon** | Press and pull a *property* out of one object, then drop it onto another | Transmutation, revealing hidden properties | Proposed |
| 3 | **Glyph** | Draw one loose stroke *around or through* objects; the stroke's shape is the verb, and what it touches is the target | Inscription, drawing magic, combining intentions | Proposed |
| 4 | **Rewind** | Make one move, watch the turn resolve, scrub time back with a thumb and change one thing | Sequences, timing, causality | Proposed |

**Why these replace the brief's A–D as written**
- *Impulse* on its own is one verb: displacement. It is stronger as a component, so throwing lives inside Tether.
- *Conduit* and *Impulse* share one gesture: a drag from an object. Tether lets the **release point decide the meaning** (on an object = tie, in the air = throw), so two verbs cost the player no extra UI.
- *Transmutation* becomes **Siphon**, because "properties as something you physically carry with a finger" fits a touchscreen better than picking from a menu.
- *Inscription* becomes **Glyph**, with a strict rule: recognition is generous, and the stroke's *rough shape* carries the meaning, not its precision. That avoids a motor-skills test.
- **Rewind** is new. It speaks directly to the brief's points on anticipation (7) and decisions per input (8), and it is the experiment most likely to inform turn-based combat.

### Why Tether was built first
1. It covers the most territories with the fewest gestures (3 gestures, 6 materials).
2. Drawing a line between two things is one of the most natural finger motions there is.
3. Ropes make consequences **visible before they happen**: you can see where fire will travel, what is holding what up, and which way a stone will swing. That is anticipation for free.
4. It already suggests tactics: tie an enemy to a pillar, tie a shield to an ally, or run lightning through a chain of foes.

---

## 3. Tether v0.1 — what is in it

### The verbs (three gestures, no menus)
| Gesture | Result | Why this gesture |
|---|---|---|
| Drag from a shape, release **on another shape** | Tie an elastic rope between them. Doing it again on the same pair reels the rope in. | The finger's path *is* the rope. |
| Drag from a shape, release **in open space** | Throw it in the opposite direction, slingshot-style, with a dotted trajectory preview | Same gesture as tying. The band you pull *is* a rope until you let go. |
| Swipe across empty space | Cut every rope you cross | A cut is a line, and the blade trail shows it. |
| Tap a shape | Its material acts (see below) | One tap, one consequence. |
| Hold a shape | Inspect card: what it is, what tapping does | Accessible alternative to experimenting blind. |
| Drag a peg | Move the anchor; whatever hangs from it swings | Direct manipulation of the world |

### Materials (each answers the same verbs differently)
| Material | Weight / feel | Tap | Systemic rules |
|---|---|---|---|
| Stone | Heavy, low thud, brief hit-stop | Thump: radial shove | Blocks fire (glows instead). The wrecking ball. |
| Glass | Light, bright clink | Ring: every glass in its web chimes in turn, as an arpeggio | Shatters on hard impacts and from lightning. Fire stops at glass. |
| Ember | Glowing, crackle | Ignite: fire crawls along its ropes | Fire burns a rope **through**, so it is a timed cut. It passes through embers and pegs. |
| Frost | Dense, chime | Freeze the whole web: ropes become rigid rods; tap again to thaw | Fire melts a rod (steam). Ember hitting frost = steam burst. |
| Spark | Light, zap | Discharge: lightning races hop by hop through the web | Shatters glass, ignites embers, jolts everything else. Fire reaching a spark sets it off. |
| Peg | Fixed | Reel in all its ropes (winch) | Drag to reposition. |

### Combinations that should surprise the player (to verify in playtest)
- **Fire is a timer.** Tie an ember into a rope that holds something up, and lighting it means "cut this rope in about a second". (Fuse scene.)
- **A frozen web is one body.** Freeze a web, then throw one member, and the whole structure spins as a rigid club. (Drift scene.)
- **Lightning finds a path.** One spark tap in Drift shatters three glasses, lights an ember, and that fire then crawls back into the spark and sets it off again.
- **Steam as a bomb.** Throw an ember at frost and everything nearby gets blown outward.
- **Glass as music.** Tie several glasses together, tap one, and you get a chord. A nonviolent use of the same web.
- **Pegs as bats.** Drag a peg quickly through hanging objects and it knocks them away.

### Game feel decisions
- **Touch acknowledgment:** each material plays its own short note on touch-down, and a ring blooms.
- **Anticipation:** the band preview, the target snap ring (plus a click) and the trajectory dots show the result before release.
- **Weight:** rope stiffness scales with mass, so heavy things stretch ropes visibly. Only stone impacts get hit-stop and shake. Glass gets a sharper, shorter stop.
- **Restraint:** ordinary bumps are quiet knocks. Shake is reserved for stone, steam and big shatters. Hit-stop is 25–60 ms, never long enough to feel like waiting.
- **Legible chain reactions:** lightning has an 80 ms delay per hop and the glass ring 90 ms, so the cause can be followed.
- **Slow motion** (top bar) for watching a plan unfold. **Light effects** and **screen shake** toggles follow `prefers-reduced-motion` by default.
- **Haptics:** `navigator.vibrate` where supported. On iOS 18 Safari, a best-effort tick via the switch-input technique, only during direct touches. A native wrapper would be needed for true impact haptics.

### Known gaps and limits (honest list)
- Haptics can't fire on simulated impacts on iPhone. They only fire on touches.
- Ropes are springs between two bodies. There's no rope-to-rope collision, and objects pass through ropes.
- Throws ignore attached ropes in the preview, so the preview is approximate for tied objects.
- Sound is muted when the iPhone's silent switch is on. That's iOS behaviour for web audio.

---

## 4. The other three experiments (proposed, not built)

### 2 · Siphon: properties as liquid
- **Gesture:** press an object and pull outward. Its property (heat, weight, light, bounce, stickiness, sound) comes out as a blob on your finger, and the object goes grey. Release over another object to pour it in.
- **Systemic hook:** properties combine when poured into the same object (heat + water = steam cloud). Objects with no property become *inert*, which is itself a tactical state.
- **Surprise target:** pull *weight* out of a boulder and it floats. Pour it into a bird and the bird drops.
- **RPG potential:** a thief who steals properties, enemies who are defined by them, puzzles of conservation.

### 3 · Glyph: shapes as intent
- **Gesture:** draw one stroke on the world. A loop **binds** what it encloses. A line **pushes** along its direction. A zigzag **charges**. A spiral **pulls inward**.
- **Systemic hook:** the stroke's shape picks the verb, and what it passes through picks the targets. A loop around two enemies binds them *to each other*.
- **Anti-motor-skill rule:** classify only coarse features (closed or open, net direction, number of turns). Hold to preview before release, and drag off-screen to cancel.
- **RPG potential:** spellbooks become a vocabulary of strokes, and character growth adds new strokes and new modifiers (size, persistence).

### 4 · Rewind: tactical anticipation
- **Gesture:** take one action per turn (for example a Tether throw), watch the turn resolve, then scrub a timeline with your thumb. Release on any moment to branch from there.
- **Systemic hook:** enemy intentions are shown as ghosts. Rewind is limited (charges or time cost), so committing is a choice.
- **RPG potential:** this is the strongest bridge to turn-based combat, and it pairs with any of the other three.

---

## 5. Advancement gate (not yet reached)

We don't design combat until at least one experiment scores well on the subjective questions in `PLAYTEST.md` **from real sessions on an iPhone**. If Tether passes, the next investigation is how a turn-based encounter would spend its verbs:
action points per tie, throw and tap; enemies as materials with their own rope rules; and terrain as pegs.
