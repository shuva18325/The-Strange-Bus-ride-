# Weather & Environmental Event System

> Document 08 · The night's moods, and how entities wear them. Weather is never cosmetic: every
> state shifts visibility, audio masking, entity eligibility, and passenger mood. Events are the
> route's set-pieces, keyed to the clock.

---

## 1. Weather cycle

Block-scheduled per shift seed (deterministic per run, doc 09 §8); the Director may slide
boundaries ±20 min but never reorder:

```
22:00 clear-cold → 23:30 ground mist → 00:15 FOG BANK (Flats→Pinewood) → 01:30 HEAVY RAIN
→ 02:30 STORM PEAK (rain+lightning) → 03:30 rain tapering → 04:30 still, dripping, cold
→ 05:15 pre-dawn mist → 05:45 grey light → 06:00 dawn proper
```

Transitions are audible before visible (wind shift, first drops on the roof — the roof is the
game's best speaker). Passengers react: collars up, window seats abandoned in storm-lightning,
murmurs at fog walls. The bus interior is the dry warm heart of a world getting worse.

## 2. Weather states

| State | Visibility | Effects |
|---|---|---|
| **Clear-cold** | full | Baseline. Distant eyeshine readable at Pinewood (fair warning weather). |
| **Ground mist** | high | Knee-deep white; hides the road surface, not the world. Things may stand in it with no feet visible. Cosmetic-dread only. |
| **FOG BANK** | 15–25 m | **High beams FORBIDDEN** (the fog returns them as bright human-ish shapes 10 m out — false Perch silhouettes that spike stare-timers; an ink note warns). Speed discipline ≤35. Swap windows open under fog (doc 02 E03). The Flats stop appears out of nowhere — brake by schedule-memory, not sight. Windows must stay shut (fog ingress on a row = swap-eligible row). |
| **HEAVY RAIN** | 40 m + wiper rhythm | Entity confidence up: Tailgater eligible (doc 02 E07), Rake may HOOD-PERCH (doc 02 E02). Keep ≥30 km/h outside stops. Audio masking: the rain eats footstep/knock telegraphs — the game compensates with visual doubles (Constraint 3: telegraphs are always dual-channel). Passengers +5 baseline panic. |
| **STORM PEAK** | rain + lightning strobes | Lightning is free vision: full-scene flash-frames — and whatever is out there is *in* the frame, unmoving (the game's scheduled poster-shots of entities at distance). Thunder masks the counter *thunk* (audit by eye this hour). One scripted power flicker per storm peak (§4). |
| **Still-drip (04:00+)** | full, dark | The silence block. No weather noise = every real sound is signal. The Director schedules almost nothing here and lets the quiet do the work (doc 00 §6 Hour 7). |
| **Pre-dawn / dawn** | rising | Entity eligibility ends 05:30 (Constraint 10). The world un-tenses in visible stages; passengers chat; the first birdsong is the all-clear the player learns to wait for. |

## 3. Event catalog

Each event: trigger window · duration · what happens · correct protocol (always ink-taught first).

### 3.1 POWER OUTAGE (Millbrook town dark)
- **Window:** once, 00:30–02:00, 8–12 min. Storm-correlated.
- Town core lit pools DIE (Old Main St, Church Rd become dark stops). Waiting passengers stand in
  your headlight wash, spooked.
- **Protocol:** serve the stops anyway (Law III) — but boarding in darkness violates "nobody real
  waits in the dark"? No: *the stop is still marked*; the law bends the other way — idle IN the
  stop, high beams ON into the shelter, and board only who steps fully through the beam (the
  light test: real passengers cross light willingly; anything that circles the beam's edge to
  approach from the dark side is refused — doors shut, roll on, no fare is worth it).
- Mimic swap windows open at dark stops; run the audit hard after each. Streetlights return
  section by section with a sodium-orange stutter (flicker = contested, expect one Standing One
  eligibility on the way out of town).

### 3.2 ROAD DETOUR (real vs. false)
- **Window:** real detour once per night (roadworks barrier, 01:00+, lasts 2 laps). False detours:
  contamination ≥50, any time after.
- **Real:** reflective official barrier + amber lamps + **dispatch confirmation in protocol**
  ("twenty-one, twenty-one — quarry road's closed past the crossing, take Miller Lane, over").
  Miller Lane variant route is pre-authored (adds 4 min, one new dark bend, its own lit pool).
  Following a real detour is route-keeping (no violation).
- **False:** matte sign, no lamps, one letter wrong (MILLAR LANE), **no doubled callsign** — and
  it leads to a dead-end clearing where something is already waiting in PERCH. Protocol: verify
  before turning (radio check-back: real dispatch answers re-doubled; the Broadcast cannot).
  If you've already turned: the escape is authored and fair — three-point turn, headlights held
  on the treeline (stare-timer discipline while reversing), back out slow. Terrifying; survivable
  by the book.

### 3.3 STRANGE LIGHTS
- **Window:** once, 02:00–03:00, 90 s. Clear or mist only.
- Slow silent lights over the Flats — passenger watches stop dead (their alarms all ring at once
  at dawn, a grace-note); the radio sings one pure tone; **the phone rings the entire 90 s.**
  Passengers crowd the right-side windows (weight shift is audible; lattice drifts).
- **Protocol:** nothing. It is a test of nerve with zero teeth — the night's one pure spectacle.
  Drive. (Ink note: "the lights don't do anything. the lights are the only thing out here that
  doesn't do anything. enjoy the lights.") Pencil notes insist they're a landing signal — bait to
  stop in the dark Flats.

### 3.4 ABANDONED-TOWN AMBIENCE (Ashfield, every lap)
- Standing rules while inside Ashfield: 25 km/h limit · no horn · no high beams · serve the Green
  only. Persistent wrongness on rotation (curtains that closed since last lap, a porch light ON
  in a town with no power, the school bell at half-heard distance). The Children override at the
  03:00-adjacent pass (doc 02 E12). Ashfield is the lap's held breath even when nothing triggers.

### 3.5 THE CROSSING HOLD (rail crossing event)
- **Window:** 1–2 per night, any hour; gates down 90–240 s, bell, lights. Sometimes a train.
  Sometimes not.
- **The rules (ink, multiple sources):** NEVER cross while the gates are down — a "malfunction"
  with no train visible is the oldest trick it has; if you cross, there is always a train
  (instant run end, doc 10 §3.7 — the game's one absolute). And never count the cars ALOUD
  (Law V): a passenger who starts counting must be hushed via intercom before they finish ten,
  or the count restarts the gates.
- The train, when it comes: unlit windows, wrong-length cars, and it does not Doppler. Wait.
  Watch the road, not the windows (windows watched >5 s: the silhouettes inside stand up —
  panic event only, +20 cabin, no further teeth; some doors just want to be knocked on).

### 3.6 FLICKER EVENTS (interior)
- **Trigger:** contamination thresholds, entity proximity, storm peak (1 scripted), Standing One
  free-spawns at tier 75+.
- 6–20 s of strobing interior light: simultaneously a swap window (Mimic), an appearance window
  (Standing One, mirror), a reveal risk, and a breaker-fix opportunity (doc 04 §4). The flicker
  is the game's pressure-cooker moment: every system converges on the same seconds, and the
  player's ONE mirror glance must be spent like money.

### 3.7 THE STILL MINUTE (03:00:00–03:01:00)
- **Every night. Exactly 03:00. Sixty seconds.**
- Rain hangs mid-air. Passengers freeze mid-breath. The radio holds one sustained note. The
  engine drone continues (honest channel, always) and the bus still answers the wheel.
- **Protocol (ink, taught by three sources before Hour 6):** keep driving, normal speed. Do not
  stop. Do not speak. Do not sound the horn (a count of one, doc 04 §12). Anything in the cabin
  that MOVES during the minute is not a passenger (free, absolute Mimic detection — flag it, mouth
  shut). Anything on the ROAD during the minute is walking between raindrops — eyes down, two-
  second discipline, it cannot open a permission unless you give it one; nothing that happens in
  the Still Minute can touch a silent, moving, rule-keeping bus (hard guarantee, Constraint 8).
- Breaking the minute (stop/speak/horn): every currently-active entity gains +1 boldness tier for
  the rest of the night (doc 09 §5) and the minute *ends immediately* — the world snaps back with
  everything slightly closer than it was. One mistake, night-long price, never lethal by itself.

### 3.8 DAWN (06:00)
- Not an event — the win condition's weather. Grey, then gold. Every consequence still in motion
  resolves or dissolves. The relief walks out of the light with his thermos. Doc 10 takes it from here.
