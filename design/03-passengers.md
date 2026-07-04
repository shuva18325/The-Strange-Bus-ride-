# Passenger Behavior System

> Document 03 · The simulation of the people you're protecting. Passengers are the game's health
> bar, its fog-of-war (they block swaps by existing), and its emotional stakes.

---

## 1. Passenger lifecycle

```
SPAWN (stop wait-list) → WAITING → BOARDING → PAY → SEAT-SELECT → SEATED
   → [ALERT ⇄ PANICKED]* → DEBOARDING at destination → DELIVERED
Terminal alternatives: TAKEN (swap/Children/roof) · LOST (fled/possessed-released) · POSSESSED
```

- Every passenger owns: `archetype`, `destination` (a marked stop), `fare` (exact coins at night),
  `panic ∈ [0,100]`, `awake` flag, `seat`, `witness set` (adjacent seats it can see).
- **DELIVERED** is the good end. **TAKEN** and **LOST** each cost one strike (doc 10 §2.4).
  The epilogue lists every name in both columns.

## 2. Archetypes (8 — fixed cast of behaviors, procedurally instanced)

| Archetype | Boards at | Destination | Panic bias | Special behavior |
|---|---|---|---|---|
| **Commuter pair** | Old Main St | Church Rd / Depot Gate | −10 | Board and sit together; chat quietly; excellent witnesses (block swaps on 4 adjacent seats between them). |
| **Nightshift Nurse** | Church Rd | Last Light Services | −20 | Calm aura: adjacent passengers' panic decays 2×. The single most valuable soul on the bus. |
| **The Drunk** | Old Main St (23:00+) | Quarry Loop | +20 | Sings; may stand mid-ride (re-seat via intercom); **will wave at anything outside** at panic ≥40 — the Children's best friend. Sits wherever, including seat 7 if not warned. |
| **Teen, headphones** | The Flats | Old Main St | −30 (oblivious) | Never panics below 75, but **counts as asleep for witnessing** — blocks no swaps. Hears no intercom (walk-of-shame: you must flash interior lights to signal their stop). |
| **Old Woman** | Ashfield Green | Church Rd | 0 | Knows things. 30% chance per ride to leave an **ink note** on her seat when deboarding (doc 06 §4). Never sits further back than row 3. |
| **Farmhand** | Quarry Loop | The Flats | −10 | Sleeps immediately (legit sleep — blinks when woken; tutorializes the difference between sleeping and the Sleeper). Wake by intercom at his stop or he rides a full extra lap (occupying capacity). |
| **The Quiet Man** | Church Rd | Pinewood Row | +0 | Never speaks, never answers questions — but **blinks normally** and freezes at the Still Minute. Exists to teach that the blink-test outranks the question-test. Deboards into Pinewood Row's lit pool and walks into the dark like he knows it. |
| **Night Clerk** | Red Rooster | Old Main St | +10 | Ordinary in every way. The baseline human. Most Mimic swaps target Night Clerks (they sit alone). |

Instancing: name pool + palette-swapped sprites per archetype; per-shift seed fixes the night's
manifest (doc 09 §8) so runs are discussable ("the 01:40 nurse").

## 3. Spawn schedule (wait-lists per stop, per hour)

Baseline flow — the Director may shift individual spawns ±1 stop but not totals:

| Clock | New waiting passengers per lap (route-wide) | Notes |
|---|---|---|
| 22:00–23:00 | 6–8 | Normal town traffic. Teaches full buses. |
| 23:00–00:00 | 5–7 | The Regular boards at 23:00 (not counted here). |
| 00:00–01:00 | 4–6 | Last of the shift workers. |
| 01:00–02:00 | 3–4 | The thinning. Hitcher active — queues refuse to board while it rides. |
| 02:00–03:00 | 2–3 | Sleeper window at The Flats. |
| 03:00–04:00 | 1–2 | The deep hours. An empty-feeling bus is CORRECT here, not a bug. |
| 04:00–05:00 | 1–2 | Early workers appear at Old Main St. |
| 05:00–05:40 | 2–3 | Pre-dawn. **05:40: final spawn of the night.** |

- Capacity 28 (27 usable — seat 7 is reserved). Full bus → waiting passengers wait for the next lap
  (they remember; two skips = they walk into the dark = LOST. Serve your stops.)
- **Nobody real ever waits at an unlit or unmarked location** (Law IV). This is a hard spawn rule
  and the player's cleanest heuristic: a figure in the dark is never a fare.

## 4. Panic model

`panic` is per-passenger, 0–100, visible through posture/animation (slumped → upright → gripping
seat → standing → at the doors), audible through breathing and murmurs.

**Sources (instant):** Rake charge +40 cabin-wide · Mimic reveal +50 within 3 rows · blackout +20 ·
scream +15 (chain) · Tailgater visible +5/s while watched · phone ringing after 00:00 +2/s while
ringing · Children knock +30 · possession walk +10/s cabin-wide.

**Decay:** −1/s under ALL of: steady interior light, speed within 10 of limit, no active event.
Nurse aura doubles decay in adjacency. Intercom calm script ("all good folks, just the weather"):
instant −15 cabin-wide, 90 s cooldown, ineffective during an active telegraph (can't talk over a
charge).

**Thresholds:**

- **50 — ALERT:** may stand, change seats (breaks your seating plan and witness lattice), ask you
  questions at the white line (they may cross it; humans always can).
- **75 — PANICKED:** may pull the stop-cord repeatedly, crowd the front door, **wave at anything
  outside that looks like help** (Hitcher, Children — this is how panic gets people taken), refuse
  fare on boarding.
- **100 — BREAK:** flees at the next door-opening regardless of location. If that's an unlit
  place, they are LOST the moment they leave the headlight wash (strike). If it's lit, they run to
  the pool's edge and survive — a mercy the player can steer toward (open doors ONLY in light).

## 5. Seating logic (the witness lattice)

Seat-selection AI on boarding, in priority order:

1. Window seats, front-to-middle, next to nobody (default loner spread — worst case for you).
2. Beside their own group (pairs always).
3. Never seat 7 if an intercom reservation was made this lap (calm passengers only).
4. Rear bench (row 7, beside the phone) chosen ONLY when: bus >70% full, or interior lights are
   off, or the boarder is panicked. **Design intent: a well-run bus never fills the back bench;
   a badly run one pressure-feeds the Mimic's phone-answer backdoor** (doc 02 E03).

**Witnessing (Law I):** an awake, non-headphones passenger witnesses all 8 surrounding seats.
Witnessed passengers cannot be swap-targeted. Driver mirror cones witness whatever they cover
while checked. The optimal play — herding boarders into clusters with the intercom ("plenty of
room up front, folks") — is also what a good bus driver would actually do. Simulation and
role-play align; this is the core of the passenger game.

**Driver seating tools:** intercom herd (front/middle/back suggestion, calm passengers comply),
seat 7 reservation call, "eyes forward folks" (cuts outside-watching panic feeds), light flash
for the headphones teen.

## 6. Wandering, sleep, and audits

- ALERT+ passengers and cold passengers (Hitcher aboard, cracked window row) re-seat themselves at
  will — every move degrades your mental map and your witness lattice. The audit rhythm (Rule 8:
  count after every stop) exists because the cabin *drifts*.
- Sleepers (Farmhand, Sleeper-aura victims) don't witness, don't answer, miss stops. Intercom
  wakes ordinary sleepers; nothing but error wakes the Sleeper.
- **The audit:** brass counter = real souls aboard (Law V). Heads you count = bodies present.
  `heads > counter` → a Mimic rides. `heads < counter` → someone is out of their seat (floor,
  crouched, or… the counter also counts the Regular; learn your own bus). Tickets and questions
  then localize the wrong seat; the logbook flag queues it for extraction.

## 7. Mimic replacement (passenger-side spec)

Full entity spec in doc 02 E03; the passenger-sim owns the *target selection*:

- Eligible target: `SEATED`, unwitnessed ≥6 s, not adjacent to awake witness, not within 2 seats
  of the Regular, during a swap window (flicker/blackout · stop dwell · dense fog).
- On swap: real passenger → TAKEN (strike, counter −1 silently — the *thunk* is the tell), Mimic
  inherits seat + sprite + a wrongness. The passenger manifest marks the name; the epilogue
  remembers it even if the player never notices. Quiet tragedies are canon: a perfect-information
  player loses nobody; a sloppy one finds out at dawn who wasn't delivered.

## 8. Fares & tickets

- Flat night fare: exact coins into the farebox at boarding; the *clink* is part of the boarding
  rhythm (and its absence — a boarder who mimes the coins — is a free early tell that the queue
  holds something wrong; the farebox stays silent for Mimics: Law V again, machines don't count them).
- The Regular pays buttons (accept; Rule 7). Panicked passengers may skip fare — let them
  (souls > coins; the logbook has a "fare owed" column that is pure flavor and dawn accounting).
- Tickets: boarders take a paper stub stamped with their destination. The Mimic's stub is always
  wrong (a return for a stop already passed). Checking a stub costs a mirror-glance + intercom
  question — attention you're budgeting against the Standing One during flickers. Everything in
  this game bills to the same currency: your eyes.
