# Fuel, Route & Shift System

> Document 05 · The clockwork the night hangs on: where the bus goes, when, and what it burns.

---

## 1. Route 7N — the lap

~30 km loop, scheduled at 48 minutes. Ten laps, 22:00–06:00. Schedule times are *departure*
minutes from lap start.

| # | Stop | Min | Zone | Character |
|---|---|---|---|---|
| — | **Depot Gate** | :00 | lit | Lap marker. No service mid-shift (nobody boards at a bus depot at 3 a.m. — anything waiting there isn't waiting for the bus). |
| 1 | Old Main Street | :05 | lit (town core) | Busiest stop. The Regular, 23:00. |
| 2 | Church Road | :10 | lit pool | Nurse's stop. Lych-gate visible in headlights. |
| 3 | The Crossing | :14 | half-lit | Rail crossing event site (doc 08 §6). Gates, bell, no schedule. |
| G1 | **Red Rooster Fuel** | :19 (+3 dwell) | lit canopy | Station: pump, attendant window, Inspector, restroom wall notes. |
| 4 | Pinewood Row | :26 | lit pool in dark forest | Rake territory either side. The Quiet Man walks into the trees here. |
| 5 | Ashfield Green | :31 | flickering pool | The abandoned town's one served stop. School stop (UNMARKED) 400 m before it. 25 km/h town limit. |
| 6 | The Flats | :37 | lit pool in open dark | Wind, fog origin, Sleeper's boarding ground (02:00+). |
| G2 | **Last Light Services** | :41 (+3 dwell) | lit canopy | Station #2. The Sleeper deboards itself here. |
| 7 | Quarry Loop | :45 | lit pool | Turnaround. The Regular deboards 05:12. |
| — | Depot Gate | :48 | lit | Lap complete. |

**Segments between lit pools are the game.** The route alternates: town comfort → crossing dread →
station relief → forest fear → Ashfield wrongness → flats emptiness → station relief → home.
The lap is a designed tension curve, repeated ten times while the night deepens around it.

## 2. Schedule rules

- **Late is forgiven, early is forbidden.** Departing a stop >2 min early strands spawned
  passengers (they walk; walked passengers are the route's grudge — that stop spawns nothing next
  lap). Chronic lateness (arriving Depot Gate >10 min behind) = contamination +5 per occurrence
  (the route feels neglected). Between stops, speed is yours; the schedule pressure is gentle by
  design — enough to forbid hiding in a lit pool all night, never so hard it forces recklessness.
- **Order is absolute (Rule 1/Law III):** stops served in sequence. A skipped marked stop = the
  Mimics swap freely for one full lap (no witness/light requirements) + contamination +10. A
  skipped station = no sweep + contamination +20. The route driven backwards is not the route —
  it is not drivable backwards; the turns stop agreeing with the map (soft wall, doc 09 §3).
- The full 10-lap card lives on the dash clipboard; the wind-up clock and stop plates are the
  player's only timekeeping. No HUD timers.

## 3. Fuel system

- Tank 100 units. Burn: 0.9/min at route speed · +15% high beams · +25% >60 km/h · 0.15/min idle.
  A clean lap ≈ 42–46 units. **Effective range ≈ 2 laps; the design intent is a refuel roughly
  every other station visit, alternating pumps so both stations stay in rotation.**
- Reserve lamp at 20 (honest; Stage-2 fake warnings jitter the needle — the lamp never lies, only
  the needle can). At 0: the stall (doc 04 §9) wherever you are (fuel doesn't wait for a good
  spot; that's the point).
- Refueling procedure (pump lane, ~90 s): stop at pump → engine OFF (the only sanctioned mid-
  route engine-off) → fuel cap → pump latch → watch the dial roll → cap → sign the attendant's
  slip (sometimes there's a note under the clip, doc 06) → glow-plug ritual → out. The Inspector
  sweeps during this window; the attendant tapes cracked glass during it. The station dwell is
  the game's parasympathetic beat: bright, procedural, safe — and 40 seconds of it is spent with
  your back to your own bus.

## 4. Stranding (fuel/engine death outside a lit pool)

1. Stall → cabin murmur, telegraphs begin (treeline quiet, one distant knock of joints).
2. Restart attempts: flooding lockouts apply; with fuel >0 a stall is always recoverable by
   ritual (Constraint 3).
3. Fuel = 0 in the dark: a 10-minute grace clock begins (unspoken; paced by escalating exterior
   sounds — footsteps circling at minute 3, roofline creak at 6, the phone ringing continuously
   from 8). One designed out exists: the **starter-crawl** — cranking in gear drags the bus at
   5 km/h on the battery, once per night, ~200 m of range. If a lit pool is within reach, crawl
   into it, doors shut, and wait for the attendant's jerry can (§4.4). If no pool is reachable,
   nothing outside the bus gets kinder: when the grace expires the run ends as **Stranded**
   (doc 10 §3.5). The rule the notes teach is prevention: **never let it hit zero in the dark.**
4. Fuel = 0 rolling INTO a lit pool or station approach: coast in, safe, refuel/wait for the
   attendant's jerry can at the next Inspector visit (one per night mercy — an ink note says he'll
   do it once and remember it forever).

## 5. Shift clock & progression

- 22:00–06:00 real time, 1:1 (Constraint 1). Suspend/resume only parked at a station or the
  depot, engine off; the world freezes with you (no offline simulation — the night waits).
- **Entity/passenger/weather cycles are keyed to the clock, not the lap count** (doc 00 §6 pacing
  table; doc 08 weather blocks; doc 03 §3 spawn tables). Falling behind schedule shifts which
  *lap* meets which *hour* — Ashfield-near-03:00 finds you wherever you are (the Children bend to
  the clock, doc 02 E12).
- **End-of-shift sequence (05:12–06:00+):** Regular deboards Quarry Loop 05:12 → 05:30 entity
  spawn eligibility ends (Constraint 10) → 05:40 final passenger spawn → deliver all remaining
  souls on the last partial lap → park Depot Gate → 06:00 the relief walks out of the dawn →
  handover protocol (doc 10 §1). Arriving at the depot with undelivered passengers aboard: the
  relief waits, engine idling, until you finish one final delivery run — the night is over but
  the JOB isn't; the epilogue notes drivers who made the relief wait to save a soul.
