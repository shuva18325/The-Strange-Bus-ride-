# Simulation Logic

> Document 09 · The machine under the night: what the AI running this world may and may not do.
> This is the implementation contract. Docs 01–08 describe the fiction; this doc makes it
> executable and FAIR.

---

## 1. Architecture overview

```
┌────────────────────────────────────────────────────────────┐
│ SHIFT CLOCK (real-time, 1:1, 22:00→06:00)                  │
├────────────────────────────────────────────────────────────┤
│ THE DIRECTOR (1 Hz) — pacing governor                      │
│   · dread budget · slots (1 Apex, 2 Ambient) · cooldowns   │
│   · schedules events from ELIGIBILITY, never invents them  │
├────────────────────────────────────────────────────────────┤
│ WORLD SIM (10 Hz)                                          │
│   · bus physics/systems · weather blocks · light volumes   │
│   · passenger agents · entity state machines               │
│   · PERMISSION LEDGER (§4) · contamination (§5)            │
├────────────────────────────────────────────────────────────┤
│ SENSORY MODEL (§6) — what entities/passengers can know     │
│ FAIRNESS INVARIANTS (§7) — asserted every tick, hard-fail  │
└────────────────────────────────────────────────────────────┘
```

Entities are finite state machines (states in doc 02) that may transition only when: (a) the
Director grants the slot, (b) eligibility conditions hold (time/place/weather/contamination), and
(c) any harm-capable transition finds its permission OPEN in the ledger.

## 2. The Director (pacing governor)

- **Dread budget:** 0–100, regenerates +1/min, spent to schedule: ambient beat 5 (ring, distant
  eyeshine, flicker) · minor event 12 (Hitcher wave, hijack, Crossing hold) · major event 25
  (Rake encounter, outage, detour) · jumpscare 40 (charge, reveal, hood-perch, TOUCH).
- **Hard cadence caps (override budget):** ≥8 min between majors · ≥20 min between jumpscares
  involving the same entity · 8-min ambient-only calm after ANY jumpscare · grace window
  22:00–22:20 (nothing schedules; phone silent until Hour 2) · Hour-7 quiet block (one minor max)
  · nothing new after 05:30 (Constraint 10).
- **Slots:** 1 **Apex** slot (Rake encounter · Standing One event · Children window · possession
  walk — mutually exclusive, always) and 2 **Ambient** slots (ring, hijack, Tailgater, weather
  onset, flicker). The Inspector and the Regular run OUTSIDE slots (they are schedule, not events).
- **Selection:** from the eligibility list, weighted by the pacing table (doc 00 §6) and note-
  relevance seeding (doc 06 §6). The Director may not create conditions — it only fires what the
  world state already permits. **No rubber-banding:** player skill never changes weights
  (Constraint 9); only contamination does, and the player owns contamination.

## 3. World & route logic

- Light volumes are authoritative regions tagged `LIT / FLICKER / DARK` (Law IV); entity
  eligibility queries them every transition. Carried light (headlights) illuminates but never
  re-tags a volume.
- Route topology is a directed loop; driving against it soft-fails (the next junction is always,
  quietly, a re-join — the world refuses to be traversed backwards rather than punishing it).
- Off-route surfaces (detour dead-ends, the school's forecourt) are authored pockets, not open
  world. The bus cannot leave road surfaces.
- Suspend/resume: full world-state serialization, legal only parked at station/depot, engine off.

## 4. THE PERMISSION LEDGER (the game's core law)

Default state of every permission: **CLOSED**. No harm-capable entity transition executes against
a CLOSED permission — the FSM simply cannot fire it. Player actions open permissions; time,
location change, or the Inspector closes them. **This table is exhaustive: if it isn't here, it
can't happen.**

| # | Player action (violation/invitation) | Permission opened | Holder | Closes when |
|---|---|---|---|---|
| P1 | Gaze ≥2.5 s (10 s window) on PERCH/TEST | `RAKE.CHARGE` | Rake | encounter ends |
| P2 | Gaze ≥3 s on HOOD-PERCH · or exit bus in territory | `RAKE.TAKE_DRIVER` | Rake | — (run end) |
| P3 | Any door open in Rake territory | `RAKE.REACH` (1 passenger) | Rake | door closes |
| P4 | Door open >20 s at a night stop | `MIMIC.SWAP_WINDOW` (rear, one target) | Mimic | door closes |
| P5 | Doors opened between stops | `HITCHER.BOARD` + P3 if in territory | Hitcher/Rake | doors close |
| P6 | Full stop >10 s in DARK volume | `TAILGATER.CLOSE` / `RAKE.ESCALATE` | both | speed ≥30 |
| P7 | Second full dark stop (same night) | `TAILGATER.ROOF_TAKE` (if hatch unlatched) | Tailgater | hatch latched / lit pool |
| P8 | High-beam flash at Tailgater | `TAILGATER.HALF_DISTANCE` | Tailgater | dawn |
| P9 | Phone answered (1st) | `CALLER.ATTACH` | Caller | line-cut |
| P10 | Phone answered (2nd) | `CALLER.HALLUCINATE` | Caller | line-cut |
| P11 | Phone answered (3rd) · or Stage-2 + panicked passenger reaches receiver · or Mimic rides rear bench 1 lap | `CALLER.POSSESS` | Caller | line-cut (once) / vessel released |
| P12 | Possession walk reaches driver seat · or 4th answer | `CALLER.LONG_ROUTE` | Caller | — (run end) |
| P13 | Stop at unmarked location beside a waving figure | `HITCHER.BOARD` | Hitcher | clean lap / Inspector |
| P14 | Mirror-watch receding Hitcher >3 s | `HITCHER.RELOCATE_CLOSER` | Hitcher | next lap |
| P15 | Marked stop skipped | `MIMIC.SWAP_FREE` (no witness/light checks) | Mimics | one full lap |
| P16 | Station skipped | contamination +20, no sweep | — | next station served |
| P17 | Inspector protocol breached | `SWEEP.ABORT` + station bubble OFF | all | departure |
| P18 | Seat 7 occupied at 23:00, uncorrected | `REGULAR.CLAIM` | Regular | next flicker (fires) |
| P19 | Regular's buttons refused / fare demanded | `REGULAR.WITHDRAW` | — | dawn |
| P20 | Mirror check during flicker (each) | `STANDING.ADVANCE` +1 row | Standing One | flicker ends / breaker |
| P21 | Standing One reaches row 0 | `STANDING.TOUCH` (30 s all-lights-out) | Standing One | fires once, spent for night |
| P22 | Sleeper woken (horn/brake >0.6 g/touch/seat-naming) | `SLEEPER.OPEN_EYES` (segment lights-out) | world | next segment boundary |
| P23 | Doors opened at the school stop · eye contact through open door · passenger wave | `CHILDREN.BOARD` | Children | Inspector (pre-03:33) |
| P24 | Children aboard at 03:33 | `CHILDREN.TAKE` (youngest-looking) | Children | — (fires) |
| P25 | Speeding >40 through Ashfield in their window | `CHILDREN.RELOCATE` (next stop queue) | Children | that stop served clean |
| P26 | Mimic confronted (accusation/approach/grab) | `MIMIC.REVEAL` (adjacent passenger lost) | Mimic | fires once |
| P27 | Still Minute broken (stop/speak/horn) | `ALL.BOLDNESS+1` (night-long) | all active | dawn |
| P28 | Gates crossed while down | `TRAIN` | — | — (run end, instant) |
| P29 | False detour followed | authored `AMBUSH` scene (P1/P2 live inside it) | Rake | scene exited by the book |
| P30 | Hijacked broadcast obeyed | whatever scene it steered into (its own Ps) | varies | that scene's rules |
| P31 | Driver leaves bus at night (non-station/depot) | `TERRITORY_OWNER.TAKE_DRIVER` after 10 s outside light | nearest | re-entry (if telegraph not complete) |
| P32 | Fuel = 0 in DARK volume | `STRANDED.CLOCK` (10 min) | world | starter-crawl to LIT / — (run end) |

**Ledger properties:** permissions are typed single-use or continuous (column "closes when");
all openings are logged with timestamp + cause (the death-screen recap quotes the exact rule
broken — doc 10 §4); the Inspector's sweep force-closes every continuous permission except P12,
P19, P27, P28's aftermath (some things even he doesn't reopen).

## 5. Contamination & boldness

- **Contamination** (bus-state, hidden, 0–100): the residue of rule-breaking. Sources: answered
  call +10 · door violations +5 · skipped stop +10 · skipped station +20 · aborted sweep +10 ·
  Hitcher boarded +10 · reveal +15 · undetected Mimic +1/min · hijacked radio left on +1/min ·
  late lap +5. Sinks: sweep −5 (−15 at tier 75+) · extraction removes per-impostor drains ·
  dawn zeroes it.
- **Tiers:** 0–24 quiet · 25–49 ring rate ×1.5, flickers begin · 50–74 swap eligibility widens
  (fog OR flicker OR stop, was AND-gated tighter), false detours eligible, pencil notes multiply ·
  75–99 Standing One free-spawns at flickers, Children window widens ±15 min, Inspector leaves
  his note · 100 **Route Closed** at next station (doc 10 §3.3).
- **Boldness** (+1 night-long via P27 only): entities telegraph 0.5 s shorter (never below the
  2 s floor — Invariant I3 clamps), idle closer to the road, and linger 20% longer. Boldness
  never unlocks new actions — only posture. The night gets ruder, not less fair.

## 6. Sensory model (what agents may know)

| Agent | May perceive | May NEVER perceive |
|---|---|---|
| Entities (general) | light volumes · door/window states · bus speed & position · sound events (horn, intercom, screams, ring) · **driver gaze vector & dwell** (Law I is real physics here) · Covenant/ledger state | logbook contents · flags · the player's screen/UI · the brass counter's reading · anything in another entity's exclusive scene |
| Mimics | seat adjacency & witness lattice · intercom content (they echo it) | whether the driver has *privately* deduced them (flags are invisible until the Inspector reads the book) |
| The Caller | cabin audio (names spoken aloud, panic states) · route position | ink note contents · anything during Inspector presence |
| Passengers | line-of-sight events · cabin mood · weather | entity true natures (they never metagame; the Quiet Man never explains) |
| The Inspector | everything aboard, perfectly, once boarded | — (he is the audit) |
| **The Director** | full world state | player intent — it schedules from state only, never from prediction (no "gotcha" timing off input-reading; Invariant I9) |

## 7. Fairness invariants (asserted continuously; a violation is a build-blocking bug)

- **I1 — No harm without an open permission.** Every harm-capable FSM transition checks the ledger.
- **I2 — Taught before lethal.** Every permission with a kill/strike outcome has its rule present
  in ≥2 ink sources reachable before the earliest tick it can first fire (doc 06 §6 guarantees placement).
- **I3 — Dual telegraph ≥2 s** (one audio + one visual) before any strike/kill, in all weather
  (rain masking compensated visually, doc 08 §2).
- **I4 — One Apex at a time.** Slot-enforced. Never two lethal pressures simultaneously.
- **I5 — Transitions off-screen only** (Constraint 5): spawn/despawn rides occlusion, flicker,
  fog, mirror edges, blinks.
- **I6 — Honest anchors:** brass counter, engine drone, glow-plug lamp, Inspector behavior, ink.
  No system may falsify them, including the Caller at any stage.
- **I7 — Legal out always exists:** at every moment of every authored scene, ≥1 action sequence
  available to the player avoids all harm (verified per scene: detour escape, restart ritual,
  possession release, starter-crawl…).
- **I8 — Proportionality & legibility:** same violation → same consequence class, every run.
- **I9 — No input-prediction:** the Director schedules from world state, never from reading the
  player's inputs-in-flight (no door-opens-exactly-when-you-glance cheats).
- **I10 — The Covenant is absolute:** zero code paths harm a seated, route-keeping,
  invitation-free driver. Not rare — absent.

## 8. Determinism & the shift seed

One seed fixes: passenger manifest (names/archetypes/stops), weather block boundaries, event
windows, note rotation, Mimic target preferences, ring schedule. All *outcomes* remain
player-caused (the seed schedules pressures, the ledger gates results). Two players on one seed
have the same night with different endings — runs are discussable, speedrunnable, and honest.
Seed shown at the dawn screen, enterable at shift start. (This is the whole difficulty system:
there isn't one. There is a night, and there is how you drove it.)

## 9. Allowed actions — PLAYER (exhaustive verb list)

**Seated / driving:** accelerate · brake · e-brake · steer · indicators · horn · headlights
low/high · interior lights · dash dim · breaker toggle · wipers · heater dial · radio (channel/
volume/OFF) · intercom scripts (announce · calm · herd · eyes-forward · seat-7 · windows-up ·
destination-question) · mirror glances (interior/left/right/door) · read dash & counter · front
door · rear door · logbook (flag seat / stamp / write) · read collected notes (at dwell) ·
farebox (accept fare/buttons) · glovebox.

**At stops (additionally):** watch boarding queue via door mirror · check tickets · deny boarding
(close doors — legal, costs that fare, never a violation against humans in lit pools) · release a
possessed passenger (announce destination + open doors at lit stop).

**At stations/depot (additionally):** engine OFF · refuel sequence · sign slip · latch roof hatch ·
read walls/slips · Inspector protocol (hands/lights/doors/silence) · suspend shift.

**Anywhere (the mistakes — allowed, therefore ownable):** answer the phone · hang up · leave the
seat · exit the bus · stare at anything · speak during the Still Minute · cross the gates ·
follow any sign or voice. The game never disables a button to save you. Rule-keeping is a choice
or it's nothing.

## 10. Allowed actions — ENTITIES (hard caps, mirrors doc 02)

Per-entity action whitelists; anything absent is impossible: Rake {stalk, test, perch, charge*,
reach*, hood-perch, take*} · Mimic {infiltrate*, sit, drift, echo, answer-phone*, reveal*} ·
Caller {ring, whisper*, hallucinate*, possess*, long-route*} · Inspector {board, sweep, extract,
line-cut, read, note, close-route} · Hitcher {wave, board*, sit, leech, one-sentence, depart} ·
Tailgater {follow, close*, roof*, peel} · Regular {board, pay, sit, stand-beside, claim*, ride,
deboard} · Standing One {appear-in-mirror*, advance*, touch*} · Sleeper {board, sleep, aura,
open-eyes*, self-deboard} · Broadcast {hijack, imitate, fall-silent} · Children {assemble, raise,
knock, count-true, relocate*, board*, take*} · Passenger {board, pay, sit, wander, panic, wave,
pull-cord, e-brake*, flee, cross-white-line}.

Asterisked actions are permission-gated in the ledger (§4). The unmarked ones are ambience —
free because they cannot harm.
