# Entity Rulebook

> Document 02 · The complete catalog. Twelve entries. Each entity's **Hard rules** are physics —
> the simulation may never violate them (World Constraint 4). Permissions referenced here are
> defined in the Permission Matrix (doc 09 §4). "Strike" = one passenger lost (5 strikes ends the
> run, doc 10).
>
> Threat classes: **AMBIENT** (pressure, no direct harm) · **PREDATOR** (takes passengers) ·
> **APEX** (can end the run) · **NEUTRAL** (part of the route's order).

Template per entity: Classification · Appearance · Habitat & schedule · Behavior states ·
Triggers · Hard rules · Weaknesses & counterplay · Interactions · Consequences.

---

## E01 · THE PASSENGER — *the reason the route exists*

- **Class:** NEUTRAL (protected). Baseline agent; full behavior model in doc 03.
- **Appearance:** Ordinary pixel-art night people — coats, uniforms, grocery bags. Eight archetypes (doc 03 §2).
- **Habitat & schedule:** Spawn at marked stops per the hourly tables (doc 03 §3). Each carries a
  destination, a fare, and a panic meter.
- **Behavior states:** `WAITING → BOARDING → SEATED → (ALERT → PANICKED) → DEBOARDING`, plus
  terminal states `DELIVERED / LOST / TAKEN / POSSESSED`.
- **Triggers:** Panic from scratches, reveals, blackouts, screams, the phone's ring after midnight.
  Calmed by steady speed, interior light, intercom scripts, the Nurse archetype.
- **Hard rules:** Real passengers blink, answer simple questions plainly, freeze during the Still
  Minute, and are counted by the brass counter. They never board in the dark (Law IV — anything
  boarding from an unlit place is not a passenger).
- **Weaknesses:** Panic. A passenger at 100 panic flees at the next door opening — into whatever
  is outside (LOST, one strike, your fault).
- **Interactions:** They are the swap-targets of Mimics, the prey of the Children, the vessel the
  Caller wants, and the witnesses that *block* swaps: an awake real passenger adjacent to a target
  prevents replacement (Law I).
- **Consequences:** Protecting them is the win condition's texture: the epilogue names every soul
  delivered and every one lost.

---

## E02 · THE RAKE — *the thing in the treeline*

- **Class:** APEX (the only entity that can kill the driver outright — and only ever through the driver's own actions).
- **Appearance:** Canonical reference image 2 (trailcam): pale grey-white crouched humanoid, long
  forelimbs, face mostly eyes, retina-shine that blows out in headlights. Rendered at a lower
  framerate than the world, castless (no shadow) — it always looks like found footage that got in.
- **Habitat & schedule:** Pinewood Row segment every lap after 23:30; false-detour dead ends; any
  unlit stretch where the bus is stationary >10 s. Never inside town light, never at stations.
- **Behavior states:**
  - `DORMANT` → `STALK`: parallel sprint inside the treeline, visible as intermittent eyeshine.
  - `TEST`: crosses the road 80–150 m ahead, once per encounter, deliberately slow.
  - `PERCH`: stands at the road's edge, still, facing the bus. This is the stare-trap.
  - `CHARGE`: triggered only by permissions below. Strikes the bus flank — scratch damage
    (doc 04 §8), cabin-wide panic +40, then retreats to `STALK`.
  - `HOOD-PERCH` (heavy rain only): lands on the engine cowl facing the windshield. Blocks ~40%
    of the view. Departs at the next lit pool. **Do not meet its eyes.**
- **Triggers:** Gaze dwell ≥2.5 s cumulative within any 10 s window while it is in `PERCH`/`TEST`
  opens `CHARGE` (Law I). High beams double the dwell accumulation rate (it's brighter, you look
  longer — a designed temptation). Doors opened in its territory allow one `REACH` — it takes the
  passenger nearest the door (strike). A stationary bus in its territory escalates one state per
  20 s.
- **Hard rules:** Cannot step onto steadily lit asphalt. Cannot enter the bus. Cannot charge
  without an open permission. Cannot attack during its own telegraph (a dry double-knock of joints,
  plus eyeshine flaring to full) — 2 s minimum. Never appears the same lap as an active Children
  event (Apex slot, doc 09 §5).
- **Weaknesses & counterplay:** The **horn** breaks one `CHARGE` per encounter (it has never
  gotten used to the horn). Lit pools are absolute cover. Discipline beats it completely: glance
  in ≤2 s slices, keep rolling, never open up, never step out.
- **Interactions:** Scratches on one flank crack that window at 3 hits → cold/fog ingress and a
  swap-eligible row until taped at a station (doc 04 §8). Passengers who see it in `PERCH` gain
  panic +15/s of THEIR staring — announce "eyes forward, folks" on the intercom to cut this.
- **Consequences:** `CHARGE` = damage + panic. `REACH` = strike. Meeting `HOOD-PERCH` eyes ≥3 s,
  or leaving the bus in its territory = **driver taken. Run ends** ("Taken by the Rake", doc 10).

---

## E03 · THE MIMIC — *the passenger that isn't*

- **Class:** PREDATOR (the primary strike source).
- **Appearance:** In disguise — a perfect copy of a boarded passenger archetype, always *slightly*
  wrong (list below). Revealed — canonical reference image 1: tall thin black silhouette, too-long
  fingers, flat salmon-pink oval face, hollow eyes, wide carved smile. The reveal is a single-frame
  face swap under flicker.
- **Habitat & schedule:** Eligible from 23:00. Enters play only via **replacement** ("swap") of a
  seated real passenger, or by boarding among a queue when the driver isn't watching the door
  mirror (Law I inverted: unobserved boarding).
- **Behavior states:** `INFILTRATE → SIT → DRIFT (moves one row back per unobserved interval,
  toward the rear bench) → ANSWER (if it reaches the rear bench beside the phone, see below)` and
  the reactive `REVEAL`.
- **Swap eligibility (all required):** target seated passenger unobserved ≥6 s (not in the active
  mirror cone), no awake real passenger adjacent, and one of: interior blackout/flicker · stop
  dwell · dense fog. On swap: the real passenger is gone (**counter −1 at that instant** — the
  audit trail), the Mimic occupies the seat. The strike is already yours; extraction doesn't refund it.
- **The tells (fixed set — every Mimic exhibits ALL of them):**
  1. **Never blinks.** Ever. (Hard rule.)
  2. **Echo lag:** repeats fragments of your last intercom announcement ~1 s late, under its breath.
  3. **Wrong ticket:** holds a return ticket for a stop the bus already passed.
  4. **Counter mismatch:** heads ≠ brass counter (Law V — the counter refuses to count it).
  5. **Still Minute failure:** keeps moving at 03:00 while the world freezes (doc 08 §7).
  6. **Mirror lag:** its reflection in the interior mirror runs one frame behind. (Subtle; pixel-art readable.)
  7. **Leading questions:** answers "yes" to wrong facts ("Church Road's the next one, right?" —
     when it isn't). Real passengers correct you.
- **Hard rules:** Cannot blink. Cannot cross the white line. Cannot harm anyone while disguised.
  Cannot swap an observed or witnessed target. Cannot board through a closed door. Cannot resist
  the Inspector. Cannot speak above a murmur.
- **Weaknesses & counterplay:** Observation (Law I): seat passengers in clusters so they witness
  each other; watch boarders in the door mirror; run the audits (counter, tickets, questions).
  Flag the seat number in the logbook → the Inspector checks flagged seats first and extracts
  (doc 07). **Never confront one yourself.**
- **Interactions:** Confrontation (accusing aloud, leaving your seat toward it, grabbing) forces
  `REVEAL`: lights die 5 s, the pink face opens, the nearest passenger to it is gone when light
  returns (another strike), contamination +15, and it exits through a door that wasn't there.
  If a Mimic reaches the **rear bench** and sits one full lap beside the phone, it lifts the
  receiver from inside: **Caller Stage 1 begins without the player ever answering** (this is why
  Rule "keep the back bench empty" exists — doc 04 §5 seating pressure).
- **Consequences:** Each swap = 1 strike (already taken). Reveal = +1 strike + contamination.
  Undetected Mimics riding along raise contamination +1/min each.

---

## E04 · THE CALLER — *the temptation on the line*

- **Class:** APEX (temptation entity; the player must always opt in).
- **Appearance:** Canonical reference image 3 — the scuffed red 1900s rotary phone on the rear
  wall, cord running into the floor. No body, ever. Voice: different every call (old woman, child,
  your own voice one word behind, a former driver's).
- **Habitat & schedule:** The phone. First ring in Hour 2, then random intervals averaging ~70 min,
  more frequent during Strange Lights and at contamination ≥50. Ring lasts 45 s. While it rings,
  seated passengers slowly turn to look at *you* in the mirror (pressure, not danger). It cannot
  ring while the Inspector is aboard.
- **Behavior — the Stage ladder (each stage requires a new invitation, Law II):**
  - **Stage 0 — Ringing.** Fully safe if never answered. The whole entity is a will-you-won't-you.
  - **Stage 1 — Attached** (first answer, or a Mimic answers from inside): whispering between
    rings — your name, passenger names, the route, small true secrets to build trust.
  - **Stage 2 — Hallucination** (second answer): may inject false sensory data: phantom stop
    signs, a fuel-warning chime with a full tank, an extra head in the mirror that no seat holds.
    **May never falsify:** the brass counter, the engine sound, the Inspector (Constraint 6 anchors).
  - **Stage 3 — Possession** (third answer, or Stage 2 + a passenger at 100 panic touches the
    receiver): takes one passenger. At 03:00+ the vessel stands and does the **possession walk** —
    slow aisle approach, whispering in the Caller's voice. A possessed human may cross the white
    line (Law II loophole).
  - **Stage 4 — The Long Route** (the walk reaches your seat, or a fourth answer): run ends. The
    road stops having stops (doc 10 §3.2).
- **Hard rules:** No body, no touch, no entry except by invitation. Each stage needs its own
  invitation. Hanging up does not undo an answer (invitations don't revoke). Honest anchors are
  inviolable. It may not ring during the grace window (22:00–22:20) or during an Inspector sweep.
- **Weaknesses & counterplay:** Simply never answer — Stage 0 is a complete defense. Keep the rear
  bench empty (blocks the Mimic backdoor). The **Inspector's line-cut** (once per shift, doc 07
  §6) severs Stage 1–2 attachment — at a cost: he takes the logbook's newest page (your flags and
  latest notes go with it). Stage 3 counterplay: stop at the next **lit** marked stop, open the
  doors, announce the vessel's destination — the possessed deboards (that soul is LOST, 1 strike,
  bus saved), or hold out for the Inspector's line-cut with the vessel aboard (it fights: expect a
  pulled emergency brake in the dark, doc 04 §9).
- **Interactions:** Whispers reference true logbook names (it hears the cabin). During Stage 2 the
  counter is your compass: *if the mirror shows seven and the counter says six, believe the brass.*
- **Consequences:** Stage 4 = loss. Every answer also adds contamination +10.

---

## E05 · THE INSPECTOR — *the route's own antibody*

- **Class:** NEUTRAL (unsettling, absolutely safe for the driver). Full procedure in doc 07.
- **Appearance:** Too tall, long grey coat, hat. A brass token on a chain. His face never fully
  resolves — the dither never settles on it. His footsteps land a half-beat off from the sound.
- **Habitat & schedule:** Every gas station, both of them, every lap. Present on the canopy's edge
  as the bus pulls in. Boards when doors open; sweeps 60–90 s; two knuckle-taps on the farebox
  when done.
- **Behavior states:** `WAIT → BOARD → SWEEP (flagged seats first, then front-to-back, 3 s per
  passenger) → EXTRACT / LINE-CUT / READ → DISMOUNT`.
- **He checks passengers, never you:** Mimics (100% detection), the Hitcher, possession,
  contamination level, rule-residue on the bus. He *evaluates the driver silently* but acts on the
  driver only at contamination 100 (Route Closed, doc 10).
- **Extraction:** he stops at the impostor's seat, holds out the token, and opens a door in the
  bus side **that is not there**. They step out together. He returns alone. The seat is cold for
  the rest of the night (passengers refuse it).
- **Hard rules:** Never harms or touches the driver. Never speaks (the taps are his whole
  language). Never boards through a closed door — he will stand and face the bus until served or
  departed (departing unswept = contamination +20). Never lies, never misses, never takes a real
  passenger — except as the named toll of a line-cut consequence he *signals first* (doc 07 §6).
  No entity acts while he is aboard.
- **Weaknesses & counterplay:** None needed. Your protocol IS the interaction: full stop under the
  canopy, engine idling, both doors open, interior lights on, hands on the wheel, no speaking, no
  sustained eye contact, wait for the double tap. Protocol breaches abort the sweep (contamination
  stays and grows).
- **Interactions:** Flagged logbook seats are checked first (your detection work pays off through
  him). His presence suppresses every other entity — stations are the game's breathing room.
- **Consequences:** At contamination 100 he boards, reads the bus, and takes the wheel from you.
  Route Closed (loss). It is the politest ending in the game.

---

## E06 · THE HITCHER — *the reason for Rule 2*

- **Class:** PREDATOR (parasite pattern).
- **Appearance:** A figure at an unmarked bend, waving — coat, a gas can, sometimes what looks
  like an injured man, always *plausible*. Under any direct light its face is always exactly the
  same face, every time, all night. (World rule: real stranded people exist only in lit areas —
  Law IV. Nobody real waits in the dark.)
- **Habitat & schedule:** Unlit roadside, one appearance per lap maximum, from 01:00. Prefers the
  approach to Pinewood Row (so your headlights find it right before Rake territory).
- **Behavior states:** `WAVE → (if bus stops or doors open) BOARD → SIT (always the seat directly
  behind the driver) → LEECH → (removal) DEPART`.
- **Triggers:** Stopping beside it or opening any door within 15 m = invitation (Law II). It never
  forces; it only ever waves.
- **While aboard (`LEECH`):** cabin temperature falls (heater fights it, doc 04 §10), the radio
  dies to static, passengers go silent and stare ahead, and **no waiting passenger will board the
  bus at any stop** — the route stops trusting you. It whispers exactly one sentence per lap:
  *"You stopped. That's all I needed."*
- **Hard rules:** Cannot board uninvited. Cannot touch anyone. Cannot speak above that one
  sentence. Cannot refuse the Inspector. Cannot reappear this shift once removed.
- **Weaknesses & counterplay:** Never stop; it cannot cross into headlight-lit moving space.
  After passing, it stays visible in the left mirror for 11 s — **watching that mirror >3 s
  cumulative relocates it one bend closer next lap** (Law I). If aboard: complete one full lap
  breaking no other rule (it starves — it feeds on mistakes) or present it to the Inspector, who
  walks it out through the door that isn't there.
- **Interactions:** Its cold accelerates passenger seat-shuffling (audit chaos, doc 03 §6). The
  empty boarding queues can starve you toward the Five Souls loss if it rides too long.
- **Consequences:** No strikes directly — it is an economy attack and a discipline test. Boarding
  it also adds contamination +10.

---

## E07 · THE TAILGATER — *the mismatched headlights*

- **Class:** AMBIENT, escalating to PREDATOR only via repeated driver error.
- **Appearance:** A vehicle that never resolves — just two headlights, one yellow, one white, 40 m
  behind. High beams reveal no body between them. It has no engine sound; you hear your own,
  doubled, a half-second late.
- **Habitat & schedule:** Appears in heavy rain, or for one segment after any rule violation
  (a punctuation mark the night puts on your mistakes). Never within one segment of the Inspector.
- **Behavior states:** `FOLLOW (locks 40 m, matches speed exactly) → CLOSE (opens only via
  triggers) → ROOF (see below) → PEEL (departs at any lit pool)`.
- **Triggers:** Braking to a full stop on unlit road: its lights cut out — then **footsteps on the
  roof**, panic +25, one long scratch. A second full unlit stop in the same night: the roof hatch
  is tested — if unlatched (doc 04 §7), the rearmost passenger is taken (strike). Flashing high
  beams at it halves its following distance for the rest of the night (Law I — you looked back hard).
- **Hard rules:** Never overtakes. Never appears ahead. Never acts above 30 km/h. Cannot pass a
  lit pool (it peels off). Cannot touch the driver. Footsteps must precede any roof action by 3 s
  (telegraph).
- **Weaknesses & counterplay:** Keep ≥30 km/h until any lit zone; latch the roof hatch at stations;
  never stop dark, never flash back. It is entirely outrun by patience.
- **Interactions:** Rain synergy (doc 08 §3). Passengers who turn to look at it gain panic +5/s —
  intercom "eyes forward" cuts this.
- **Consequences:** Roof take = 1 strike. Otherwise pure pressure.

---

## E08 · THE REGULAR (SEAT 7) — *he's ridden this route longer than the company has owned it*

- **Class:** NEUTRAL-PROTECTIVE (territorial).
- **Appearance:** A small elderly silhouette at Old Main Street, 23:00 exactly, every night. Hat,
  cane, coat that smells of rain that hasn't fallen yet. His face is only ever seen in the
  interior mirror, never directly (rendering rule: head turns keep it grazing off-frame).
- **Habitat & schedule:** Boards 23:00 Old Main Street. Sits **seat 7** (row 2, aisle-right).
  Deboards 05:12 at Quarry Loop. Every night. Forever.
- **Behavior states:** `BOARD → PAY (buttons) → SIT → RIDE → (if seat taken) STAND-BESIDE →
  CLAIM → RIDE → DEBOARD`.
- **The fare:** He pays with old coat buttons, counted out slowly, exact change in a currency that
  isn't. **Accept them without comment** (farebox takes them; they register as valid). Charging
  him properly or refusing the buttons = `WITHDRAW-PROTECTION` for the night.
- **While seated (protection):** No Mimic may swap any passenger within 2 seats of seat 7 (locals
  know — notes hint that regulars cluster near him). The phone rings half as often. He is counted
  by the brass counter (he is, in whatever way matters, real).
- **If seat 7 is occupied at 23:00:** he stands beside it, silent, the whole lap. At the next
  flicker or blackout the occupant is **gone** (strike) and he is seated. This is preventable:
  intercom "seat seven's reserved, folks" before Old Main Street — calm passengers comply
  (panicked ones don't; calm the bus first).
- **Hard rules:** Never speaks. Never harms anyone except the seat-claim (which the driver can
  always prevent). Never reacts to other entities (they do not exist to him — or they know better).
  Never misses a night.
- **Weaknesses & counterplay:** None needed; he is a duty, not a threat. Keep the seat, take the
  buttons, tip your head when he deboards (optional; the notes say drivers who do have quieter nights — flavor only, no hidden buff).
- **Interactions:** His 2-seat aura is a strategic anchor for seating management (doc 03 §5).
- **Consequences:** Seat-claim = 1 strike + the cabin runs cold for an hour. Protection withdrawn =
  ring rate and swap eligibility revert; the night is simply harder.

---

## E09 · THE STANDING ONE — *only in the mirror, only in the flicker*

- **Class:** AMBIENT-APEX hybrid (cannot kill; can blind you at speed).
- **Appearance:** A woman-shaped absence standing in the aisle, hands at her sides, hair wrong for
  gravity. Exists **only in the interior mirror during light flicker**. The cabin behind you is
  always empty when you turn (turning is safe; she is not behind you; she is in the mirror).
- **Habitat & schedule:** Eligible from 00:00 during any interior flicker event; free-spawns at
  flickers when contamination ≥75. Passengers never see her — she is yours alone.
- **Behavior states:** `ABSENT → ROW 6 (first mirror check during a flicker) → ADVANCE (each
  additional check during the same flicker: one row closer) → ROW 0 (behind your seat) → TOUCH`.
- **`TOUCH` (at row 0):** a hand on your shoulder in the mirror only — then every light on the bus
  dies for 30 s (interior, dash, headlights). You drive on moon and memory. Then everything
  returns and she is spent for the night. Not lethal by itself — lethal in what it makes you do
  at 60 km/h in Rake territory.
- **Triggers:** Mirror checks during flicker (Law I: each check is attention; she advances on
  attention only). Zero checks = she was never there.
- **Hard rules:** Mirror-only; never physically present; never seen by passengers; cannot touch
  anyone but the driver's *reflection*; cannot exist under steady light or Inspector presence;
  advances only on mirror checks, exactly one row per check; the TOUCH blackout is her only card,
  once per night.
- **Weaknesses & counterplay:** Discipline: **one glance per flicker, maximum** (you need one to
  audit the cabin — the game makes you spend it wisely). Kill the flicker at the source: the
  breaker toggle on the dash resets interior lights in 2 s (doc 04 §4). Side mirrors are always
  safe (she lives only in the interior glass).
- **Interactions:** Flickers are also Mimic swap windows and reveal moments — the same seconds
  you're rationing mirror-checks for her are the seconds you want eyes on the cabin. She IS the
  mirror-discipline mechanic.
- **Consequences:** The 30 s blackout at speed near Pinewood or the Crossing is how she gets
  people killed without ever being allowed to hurt anyone.

---

## E10 · THE SLEEPER — *do not wake it*

- **Class:** AMBIENT (a live grenade you carry, not an aggressor).
- **Appearance:** Boards already asleep — a heavyset figure, scarf over the lower face, head
  against the window before it has finished sitting down. Breathing audible on the quiet: too
  slow, and it never varies. The brass counter counts it (it is not a Mimic; it is something old
  and tired that uses the route).
- **Habitat & schedule:** Boards at The Flats, 02:00+ laps only, at most once per night. Takes a
  rear window seat. Deboards **itself** at Last Light Services — walks behind the station
  building; is not there when you pull out.
- **Behavior states:** `BOARD-ASLEEP → SLEEP → (only if woken) OPEN-EYES → (self) DEBOARD`.
- **Sleep aura:** passengers within 2 seats fall asleep. Sleeping passengers miss their stops —
  wake THEM by intercom only ("Church Road, folks, Church Road"), never by shouting, never by touch
  near it, and **never the horn while it rides** (the horn counts as waking it).
- **`OPEN-EYES` (if woken — horn, hard braking >0.6 g, touching it, or naming its seat on the
  intercom):** it does nothing to anyone. It simply opens its eyes, and **every light dies** —
  interior, dash, headlights, and the streetlamps of the next segment — until the following
  segment boundary. Crawl at ≤15 km/h by lightning and moon. If that segment is Pinewood Row, you
  are driving blind through the Rake's territory.
- **Hard rules:** Never wakes on its own. Never moves while asleep. Never harms anyone even
  woken — the dark is not an attack, it is what its open eyes *are*. Counted as real. The
  Inspector tips his hat past it and does not check it.
- **Weaknesses & counterplay:** Smoothness. Brake early, take the rail crossing gently, use the
  intercom softly, skip the horn even for the Rake (this is the night the horn-counter is off the
  table — plan Pinewood accordingly). It leaves on its own; you only have to be gentle for ~20 minutes.
- **Interactions:** Its aura + the Hitcher's cold together can put half the cabin to sleep —
  an audit nightmare (sleeping heads are easy to miscount; the counter is your truth).
- **Consequences:** No strikes ever from it directly. Waking it is a self-inflicted world-state
  debuff at the worst possible time.

---

## E11 · THE BROADCAST — *the voice that isn't dispatch*

- **Class:** AMBIENT (misinformation; kills only by proxy).
- **Appearance:** None. It lives in the radio. Normal programming: 88.1 "Night Owl" (music, a
  drowsy host) and the CB dispatch channel. The hijack is subtle — same host voice, slightly
  closer to the microphone, no room tone behind it.
- **Habitat & schedule:** May hijack the radio from 01:00, not during Inspector sweeps, never
  while the phone is ringing (it will not share the air with the Caller — a mercy tell: if the
  phone rings mid-broadcast, the broadcast was real).
- **Behavior:** Issues plausible, fatal instructions in dispatch's cadence: *"skip Ashfield
  tonight, seven-n"*, *"new stop after the crossing, look for the waving man"*, *"your relief is
  early at the quarry, you're done at five."* Every one of them walks you into another entity's
  kill condition — the Broadcast owns no teeth; it borrows everyone else's (composition entity).
- **The protocol (Rule 9):** Real dispatch ALWAYS opens with your number twice: *"twenty-one,
  twenty-one —"* and ends with *"over."* The Broadcast **cannot say your number twice** (Law V —
  a doubled count is an oath it can't swear). It will do anything else: say it once, say it three
  times, say a different number twice.
- **Hard rules:** Cannot double your callsign. Cannot act physically. Cannot hijack a radio that
  is OFF. Cannot speak during rings or sweeps. Cannot imitate the Inspector (who never speaks).
- **Weaknesses & counterplay:** Verify format, always. On detecting a hijack, radio OFF for 3+
  minutes — it moves on (it hates dead air more than it hates you). Leaving a hijacked broadcast
  playing feeds it: contamination +1/min and passenger unease rises (they hear it too).
- **Interactions:** Its instructions cross-reference every other entity's triggers — it is the
  exam on the rulebook. Following one is never instant death: each false instruction leads to a
  scene with its own telegraphs and outs (Constraint 3).
- **Consequences:** None directly. Ever. Only what you drive into.

---

## E12 · THE CHILDREN — *the school stop that isn't served*

- **Class:** PREDATOR (the night's most dangerous invitation).
- **Appearance:** Five small figures in a row at the Ashfield school stop, holding hands, faces
  down. School clothes fifty years out of date. They raise their heads together as the bus nears —
  the pixel dither never gives them faces, only the suggestion of having been about to have them.
- **Habitat & schedule:** The Ashfield pass nearest 03:00 (whichever lap contains or first follows
  it). Present for that one pass only. The school stop is NOT a marked stop (Rule 2 — the game's
  cruelest test of it, because Ashfield Green, a real marked stop, is 400 m further on and you
  must open doors there with them still in your mirrors).
- **Behavior states:** `ASSEMBLE → RAISE (heads up as bus enters Ashfield) → KNOCK (if the bus
  stops at the school: rhythm on the flank — 2, then 3, then 5) → RELOCATE (if invited conditions
  missed, or if the bus speeds through Ashfield >40 km/h: they stand among the real waiting queue
  at the NEXT marked stop, utterly still) → BOARD (only if invited) → SIT (row 5, all five) →
  TAKE → GONE`.
- **Invitation (Law II — they cannot board without one):** eye contact through an **open** door
  (glass doesn't count), OR any passenger waving them aboard (panicked passengers wave at
  anything that looks like help — calm the bus BEFORE Ashfield), OR the driver opening doors at
  the school stop itself.
- **If they board:** they sit together in row 5, and they wait. At 03:33, at the next blink —
  the youngest-looking passenger aboard is gone (strike), the cabin runs cold for the rest of the
  night, and the five of them are simply not there anymore.
- **The dark gift (Law V):** as the bus passes the school stop, they count aloud — once,
  together, precisely: *"…eight."* **They never miscount and they cannot lie about numbers.**
  If their number ≠ your brass counter, the difference is your Mimic count, and on their second
  breath they whisper the seat number. The route's most dangerous entities are also its only
  free oracle — IF you roll past slowly enough to hear (≤25 km/h) without stopping.
- **Hard rules:** Cannot board uninvited. Cannot knock unless the bus stops at the school. Cannot
  take anyone before 03:33. Cannot lie about numbers. Cannot appear outside their window. Cannot
  touch the driver. The horn aimed at them is an *acknowledgment* (counts as attention — never
  horn in Ashfield).
- **Weaknesses & counterplay:** 25–40 km/h through Ashfield, doors closed at the school, interior
  lights on, passengers calmed before entry, eyes on the road while the count comes through the
  glass. Serve Ashfield Green with the door mirror only — no direct look down the queue.
- **Interactions:** Their oracle-count is the mid-game Mimic audit the player learns to *want*,
  turning the scariest pass of the night into a resource. (Horror pacing: dread → mastery → new
  dread when the count is wrong.)
- **Consequences:** Boarded Children = 1 guaranteed strike at 03:33 + permanent cold. Never
  lethal to the driver. Refusing them costs nothing — they were never waiting for the bus.

---

## Entity interaction quick-matrix

| Entity | May touch driver | May touch passengers | May enter bus | Suppressed by | Counter-tool |
|---|---|---|---|---|---|
| Passenger | grab (panic swerve) | — | invited by fare | — | intercom, lights |
| Rake | ONLY via stare/exit permissions | via open door (REACH) | never | lit pools, horn ×1 | gaze discipline |
| Mimic | never | swap/reveal-adjacent | via swap or unwatched queue | observation, Regular aura | audits + Inspector |
| Caller | never (proxies only) | possession | voice only | Inspector aboard | don't answer; line-cut |
| Inspector | never (protects) | extracts impostors | at stations | — | protocol |
| Hitcher | never | never | invited only | motion + light | don't stop; Inspector |
| Tailgater | never | roof-take (2nd dark stop) | never | lit pools, ≥30 km/h | keep moving; latch hatch |
| Regular | never | seat-claim only | nightly, fare of buttons | — | keep seat 7 empty |
| Standing One | reflection-touch only | never | mirror only | steady light, Inspector | one glance per flicker; breaker |
| Sleeper | never | never (aura only) | boards as passenger | — | smoothness; no horn |
| Broadcast | never | never | airwaves only | radio OFF, rings, sweeps | callsign protocol |
| Children | never | take (if invited) | invited only | their own window | speed band + closed doors |
