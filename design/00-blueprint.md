# THE STRANGE BUS RIDE — Master Game Blueprint

> Document 00 of 10 · The top-level design. Every other document expands a section of this one.

---

## 1. High Concept

**THE STRANGE BUS RIDE** is a first-person, 3D pixel-style horror simulation. You are the night driver
of **Route 7N**, a rural loop the company schedules but never talks about. Your shift runs
**22:00 to 06:00 — eight real-time hours**. You drive, you stop, you take fares, you refuel,
you read the notes the last drivers left you, and you follow the rules printed on the laminated
card above your sun visor.

The roads look normal. The passengers look normal. The world looks normal.

**The entities do not.**

You are not the prey. The passengers are. The things on this route obey old laws, and those laws
protect a driver who keeps the route. Every death in this game is a door the player opened.

- **Genre:** Horror simulation / driving / observation
- **Perspective:** First person, fixed to the driver's seat and cab (free head-look, mirror glances)
- **Session:** One shift = one full game = 8 real-time hours (suspendable only at stations, engine off)
- **Aesthetic:** Low-resolution 3D "pixel" rendering — chunky texels, dithered darkness, crushed
  color depth, vertex wobble. PS1-adjacent but cleaner. Darkness is rendered with dither, never pure black.

---

## 2. Design Pillars

1. **Ritual over reflex.** The game is won by procedure — counting heads, serving stops, keeping
   lights on — not by aim or speed. Tension comes from doing a boring job perfectly while something
   watches you do it.
2. **The rules ARE the difficulty.** There are no difficulty tiers. The simulation is one fixed
   ruleset; mastery is knowledge. A player who knows every rule can drive a clean shift. A player
   who guesses will open doors that cannot be closed.
3. **You are safe; they are not.** The driver under the Covenant (see World Rules) cannot be touched.
   The horror is custodial: things are hunting the people behind you, and every mistake is paid by
   them first.
4. **Attention and invitation are consent.** Every entity acts only through a permission the player
   grants — a stare held too long, a door opened, a phone answered. Nothing in this game kills
   without being let in. (Formalized in the Permission Matrix, doc 09.)
5. **One night, whole game.** No meta-progression, no upgrades, no unlocks. The eight hours are the
   entire arc: learning, dread, crisis, dawn.

---

## 3. Core Gameplay Loop

### Macro loop — the Lap (~48 minutes, 10 laps per shift)

```
DEPOT GATE ─▶ drive segment ─▶ MARKED STOP ─▶ doors / fares / count ─▶ drive ─▶ ...
   ▲            (watch road,      (board &        (PAX audit,                  │
   │             mirrors,          deboard)        seat management,            │
   │             fuel, radio)                      logbook flags)              │
   │                                                                          ▼
   └── GAS STATION (refuel · Inspector sweep · notes · breather) ◀── remaining stops
```

### Micro loop — the Stop (60–90 seconds)

1. Announce the stop on the intercom.
2. Brake smoothly into the lit pool. Open front door.
3. Deboard passengers whose destination this is. Board the waiting.
4. Take fares. Watch each boarder in the mirror for one breath. *(Do they blink?)*
5. Close doors — under 20 seconds at night.
6. **Read the brass counter. Count heads. They must agree.**
7. Flag anything wrong in the logbook. Drive.

### Micro loop — the Drive (3–7 minutes per segment)

- Hold speed, hold lane, watch the treeline **without watching it too long**.
- Manage lights (interior ON after midnight, high beams situational).
- Listen: engine drone, rain, the radio, the phone that must not be answered.
- React to events (fog, detour signs, things beside the road) using the rules.

### The tension engine

Every subsystem feeds one question: **"is everything on this bus what it claims to be?"**
The counter says 6. You count 7 heads. Somewhere in your mirror, one of them isn't blinking —
and the next station is nine minutes away.

---

## 4. Player Role & Responsibilities

You are **Driver 21**, covering the night shift on Route 7N.

**Contractual duties (the job):**

| Duty | System | Doc |
|---|---|---|
| Clock in at Millbrook Depot, do walkaround, read handover notes | Notes | 06 |
| Drive the route, in order, every lap | Fuel & Route | 05 |
| Serve every marked stop; board and deboard passengers | Passengers | 03 |
| Take fares, keep the logbook | Bus Systems | 04 |
| Refuel at Red Rooster or Last Light before the tank runs out | Fuel & Route | 05 |
| Cooperate with the Inspector at stations | Inspection | 07 |
| Hand the bus to your relief at 06:00 | Run Endings | 10 |

**Survival duties (the other job):**

- Obey **The Twelve** (the visor card — doc 01).
- Learn the unwritten rules from notes before you need them.
- Detect Mimics and flag them for the Inspector; never confront them yourself.
- Manage seating so passengers watch each other (observed passengers can't be swapped).
- Keep the phone ringing and unanswered.
- Keep your eyes disciplined: the road, brief mirror glances, never a held stare.
- Protect the passengers. Five lost souls closes the route — and ends your run.

**You are not being hunted. The passengers are. You are only in danger if you break the rules.**

---

## 5. Systems Index (the essential set — nothing else)

| # | System | Purpose | Doc |
|---|---|---|---|
| 1 | World Rules & The Five Laws | The logic every entity obeys | 01 |
| 2 | Entity Rulebook (12 entities) | Behaviors, triggers, weaknesses | 02 |
| 3 | Passenger simulation | Archetypes, panic, seating, swaps | 03 |
| 4 | Bus systems | Driving, lights, doors, phone, counter, damage | 04 |
| 5 | Fuel, route & shift clock | Travel, schedule, refueling, stranding | 05 |
| 6 | Notes system | Knowledge delivery, ink/pencil truth | 06 |
| 7 | Inspection system | The Inspector's sweep, flags, extraction | 07 |
| 8 | Weather & environmental events | Fog, rain, outages, detours, 03:00 | 08 |
| 9 | Simulation logic | Director, permissions, budgets, fairness | 09 |
| 10 | Run endings | Win, losses, the handover | 10 |

**Deliberately excluded (out of scope, do not add):** difficulty modes or tiers, sanity meters,
combat, inventory beyond the logbook, upgrades/economy, multiple routes or buses, procedural
route generation, multiplayer, collectible achievements. The shift is the whole game.

---

## 6. Horror Pacing — the Eight Hours

Real-time schedule. The Director (doc 09) enforces this arc; timings drift ±15 minutes but the
shape is fixed. One shift = 10 laps.

| Hour | Clock | Phase | What the night does |
|---|---|---|---|
| 1 | 22:00–23:00 | **Orientation** | Grace window (no encounters before 22:20). Normal passengers, working radio, readable notes. The Regular boards at 23:00. Teaches the job while it's still just a job. |
| 2 | 23:00–00:00 | **First wrongness** | The phone rings once and stops. First Mimic swap becomes possible (telegraphed by a counter mismatch). Rake eyeshine in the Pinewood treeline — distant only. |
| 3 | 00:00–01:00 | **Midnight rules** | Interior lights now mandatory (Rule 5). First fog bank. First full Rake encounter (stalk/test only unless stared at). First light flicker — the Standing One becomes possible. |
| 4 | 01:00–02:00 | **Escalation** | Heavy rain arrives; Tailgater eligible. Broadcast makes its first fake dispatch call. Hitcher appears at an unmarked bend. Passenger count runs low — the bus feels emptier than it should. |
| 5 | 02:00–03:00 | **The deep hours** | The Sleeper boards at the Flats. Strange lights event. Phone rings longer, more often. Ashfield pass: the Children take their place at the school stop. |
| 6 | 03:00–04:00 | **The Still Minute & the worst of it** | At exactly 03:00 the world stops for 60 seconds — anything that keeps moving is not a passenger. Peak contamination pressure, storm peak, possession walk if the Caller ever got in. |
| 7 | 04:00–05:00 | **The long dark** | Fewer real passengers wait. Entities grow patient instead of loud — long silences, wrong details. The night tests knowledge, not nerves. |
| 8 | 05:00–06:00 | **Dawn approach** | 05:12 the Regular deboards. 05:40 last new boarder. Sky greys; entities withdraw to consequences already in motion. 06:00: your relief taps the doorframe twice. The last rule is the hardest: *don't look back.* |

**Pacing laws (enforced by the Director, doc 09):** minimum 8 minutes between major events; 8-minute
mandatory calm after any jumpscare; one Apex entity active at a time; the same entity never
jumpscares twice within 20 minutes; silence is scheduled like an event, because it is one.

---

## 7. Win / Loss (summary — full trigger chains in doc 10)

**WIN — "Clean Handover":** Be parked at Millbrook Depot at 06:00, engine idling, with the route
kept. The relief driver taps the doorframe **twice**. Leave the logbook, take nothing, exit, walk
to the depot office, **do not look back**. Epilogue scales with souls delivered vs. lost.

**LOSSES (each is a specific, telegraphed rule failure):**

1. **Taken by the Rake** — held its stare, or left the bus in its territory.
2. **The Long Route** — the Caller's third answer, or the possessed reached your seat. The route stops having stops.
3. **Route Closed — Contamination** — the bus reached 100 contamination; the Inspector relieves you of it.
4. **Route Closed — Five Souls** — five passengers lost on your watch. The route no longer needs a driver.
5. **Stranded** — fuel or engine dead in an unlit stretch for 10 minutes. The night closes in procedurally.
6. **The Early Relief** — you opened the doors or left the seat for a relief that came before 06:00, or one that tapped three times, or one that spoke.
7. **The Gates** — you crossed the rail crossing while the gates were down. Instant. There is always a train.

**SECRET NEUTRAL — "You'll Be Back":** win, but look back at the bus during the walk away.
You see what's driving the next shift. You clock in again tomorrow. (Not a loss. Worse, quieter.)

---

## 8. Art & Audio Direction (reference)

**Three canonical reference images (provided) define the entity look:**

1. **The Mimic — revealed form:** a tall, thin, pitch-black silhouette with elongated limbs and
   long fingers, and a flat salmon-pink oval face — two hollow black eyes, one wide carved smile.
   In disguise it is a normal pixel-art passenger; THIS is what's under it. The reveal is a
   1-frame face-swap under a light flicker.
2. **The Rake — trailcam form:** pale grey-white crouched humanoid, caught mid-turn, retina
   eyeshine blowing out in the headlights. It should always look like bad camera footage —
   rendered slightly out of step with the world (lower framerate, no motion blur, no shadow).
3. **The Caller — the phone:** a scuffed red 1900s rotary desk phone, coiled cord running into
   the floor of the last row. It is the only saturated red object on the bus. The Caller has no
   body; the phone IS its appearance.

**Audio bed:** engine drone (the safety blanket — its pitch never lies about speed), rain layers,
wiper rhythm, farebox clink, counter *thunk*, phone bell (physical, in-world, positional at the
back), and scheduled silence. Entities each own one sound that always precedes them (doc 09,
telegraph invariant). No orchestral stingers; the world is the score.
