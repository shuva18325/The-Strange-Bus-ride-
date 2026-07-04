# THE STRANGE BUS RIDE

*A 3D pixel-style horror simulation. Eight real-time hours. One rural night route.
You are not being hunted — the passengers are. You are only in danger if you break the rules.*

You are **Driver 21**, taking the 22:00–06:00 shift on **Route 7N** — a loop of liminal rural
roads, fog banks, an abandoned town, and two old gas stations. Drive the route. Serve the stops.
Take the fares. Count heads after every stop, because the brass counter is never wrong — you are.
Read the notes the last drivers left you. Cooperate with the Inspector. Keep seat 7 empty.

And never, ever answer the telephone.

---

## ▶ Play it now

**[Launch THE STRANGE BUS RIDE →](https://claude.ai/code/artifact/0625f0b5-c9c1-4ca2-98c8-ca0170a24d84)**

A self-contained, playable build of the core loop — first-person pixel driving, stops with a
board-or-refuse Mimic read, the brass-counter head-count audit, the Rake in Pinewood, fuel + the
Inspector at stations, the phone you must not answer, and full win/loss. The real design is a
literal 8-hour real-time shift; this build compresses it to a **~9-minute run** so the whole
night — learning, dread, crisis, dawn — is playable in one sitting.

- **Source:** [`game/the-strange-bus-ride.html`](game/the-strange-bus-ride.html) — one file, no
  dependencies. Open it directly in any browser, or host it (e.g. GitHub Pages).
- **Controls:** `↑↓` throttle/brake · `←→` steer · `E` doors · `Y`/`N` wave a boarder aboard or
  on · `Space` horn · `P` answer the phone (don't) · `L` read the driver notes.
- **Goal:** keep the route, protect the passengers, survive to 06:00, and park at the depot.
  Watch the mirror against the PAX counter — if the heads outnumber the brass, something got on.

> Scope note: this is a faithful vertical slice, not the entire blueprint below. The design docs
> remain the complete production spec (12 entities, the full permission ledger, real-time shift).

---

## Design documentation

The complete game design blueprint lives in [`design/`](design/). Read in order:

| Doc | Contents |
|---|---|
| [00 · Master Blueprint](design/00-blueprint.md) | High concept, pillars, core gameplay loop, player role, horror pacing (the eight hours), win/loss summary, art & audio direction |
| [01 · World Rules](design/01-world-rules.md) | The Five Laws (Attention, Invitation, Route, Light, Count), the Driver's Covenant, THE TWELVE (the visor card), canon facts, hard constraints |
| [02 · Entity Rulebook](design/02-entity-rulebook.md) | All 12 entities — the Passenger, the Rake, the Mimic, the Caller, the Inspector, the Hitcher, the Tailgater, the Regular (Seat 7), the Standing One, the Sleeper, the Broadcast, the Children — behaviors, triggers, hard rules, weaknesses |
| [03 · Passengers](design/03-passengers.md) | Archetypes, spawn tables, panic model, seating & the witness lattice, swap targeting, fares and tickets |
| [04 · Bus Systems](design/04-bus-systems.md) | Driving model, dashboard, lights & flicker, doors, mirrors, roof hatch, damage, the restart ritual, intercom, the red phone |
| [05 · Fuel & Route](design/05-fuel-and-route.md) | Route 7N stop-by-stop, schedule rules, fuel economy, refueling, stranding, the shift clock and end-of-shift sequence |
| [06 · Notes System](design/06-notes-system.md) | Sources & placement, *ink is true / pencil lies*, 18 canonical notes, the Driver 19 thread, discovery pacing |
| [07 · Inspection System](design/07-inspection-system.md) | The Inspector's sweep timeline, protocol, detections & extractions, contamination reads, the line-cut |
| [08 · Weather & Events](design/08-weather-and-events.md) | Weather cycle & states, power outage, detours real & false, strange lights, the Crossing, flickers, the Still Minute |
| [09 · Simulation Logic](design/09-simulation-logic.md) | The Director, the Permission Ledger (P1–P32), contamination tiers, sensory model, fairness invariants, allowed actions for player & entities, determinism |
| [10 · Run Endings](design/10-run-endings.md) | The Clean Handover, the secret "You'll Be Back", all seven losses with exact trigger chains, the recap card |

**Scope note:** essential systems only. There are no difficulty tiers — the rules ARE the
difficulty, and the night is the same night for everyone.
