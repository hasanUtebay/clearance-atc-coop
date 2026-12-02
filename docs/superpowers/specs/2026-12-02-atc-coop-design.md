# Clearance: ATC Co-op — Game & Architecture Design Document

**Date:** 2026-12-02  
**Status:** APPROVED (Locked for Implementation Planning)  
**Official Title:** Clearance: ATC Co-op (`clearance-atc-coop`)  
**Target Platform:** Android (Primary), Windows/macOS Desktop (Co-op Development & Testing), iOS (Future-ready via Flutter)

---

## 1. Intent & The Why

Most mobile Air Traffic Control (ATC) games are either simplified arcade line-drawing games (*Flight Control*) or stripped-down single-role clones. True VATSIM-grade ATC simulations (EuroScope, vSTARS, vERAM) are desktop-only, steep to set up, and intimidating to play casually with friends.

This project brings **authentic, VATSIM-grade Air Traffic Control** to Android in a **touch-first, single-player and 4-player co-op** experience:
- Real-world airport layouts (runways, taxiways, gates, SIDs, STARs, waypoints, sectors) starting with **5 iconic global hubs**.
- **Live real-world METAR weather** driving active runways, wind components, altimeter (QNH), and visibility.
- **4 concentric ATC roles** (from innermost apron to outermost en-route airspace) connected by **one-tap radar handoffs**, with **AI controllers** seamlessly filling any empty seat so players can play solo or with 2, 3, or 4 friends.
- A **progressive, state-aware clearance builder** inspired by `twrctrl.com` that lets mobile players issue authentic ICAO phraseology without fighting a virtual keyboard.
- **Zero recurring cloud infrastructure cost**: multiplayer rooms and METAR caching run on the developer's own self-hosted VPS.

---

## 2. Goals, Non-Goals, and Anti-Goals

### Goals
- Deliver authentic VATSIM-level operational realism (IFR clearances, taxi routing, wake turbulence separation, ILS capture, SID/STAR adherence, RVSM vertical/lateral separation, real METAR effects).
- Make 2D professional radar scopes **razor-sharp, 60–120 FPS, and genuinely legible on a smartphone screen**.
- Support **solo play** (1 player in any role + 3 AI roles) and **co-op play** (up to 4 players via a **6-digit room code**).
- Keep v1 API & server costs at **\$0/month** using free open aviation data sources and a lightweight self-hosted VPS relay.
- Design the airport/navdata schema cleanly so paid navdata feeds (e.g., Navigraph / ARINC 424) and additional airports can be plugged in later as the app monetizes.

### Non-Goals (v1)
- 3D tower window views or 3D aircraft models.
- Live voice chat (VoIP) or speech-to-text voice recognition (text/phraseology-first in v1; audio is limited to subtle radio clicks/chimes/alerts).
- Dynamic generation of all 40,000+ global airports in v1 (v1 focuses on **5 curated, verified iconic airports**).
- Paid aviation data subscriptions at launch.
- Licensed airline brands or aircraft manufacturer trademarks ("Boeing", "Airbus", real airline logos).
- Seamless host migration if the host permanently drops mid-session (clean pause/end notification in v1).

### Anti-Goals (Failure Conditions Even If Code Works)
- **Arcade physics:** Aircraft snapping to headings instantly, ignoring wake turbulence, or clipping through each other without consequences.
- **Unreadable mobile radar:** Overlapping aircraft data tags, tiny un-tappable targets, or cluttered vector lines on a 6-inch screen.
- **Keyboard typing friction:** Requiring players to type callsigns or commands on a mobile soft keyboard under heavy traffic.
- **Multiplayer desync:** Two players disagreeing on runway occupancy, aircraft position, or who owns an aircraft during a handoff.
- **Google Play IP/trademark risk:** Using unlicensed manufacturer or airline trademarks that could trigger store takedowns.

---

## 3. Constraints

- **Budget / Infrastructure:** Zero paid third-party backend services. WebSocket relay and METAR cache run as a tiny static **Rust** binary (`~8 MB`, `< 20 MB RAM`) containerized via Docker on the developer's own Linux VPS.
- **IP & Trademark Safety:**
  - Aircraft types use standardized **ICAO Doc 8643 designators** (`B738`, `A320`, `B77W`, `A388`, `E190`, `C172`, etc.) and **ICAO Wake Turbulence Categories** (`L`, `M`, `H`, `J`).
  - No trademarked manufacturer names ("Boeing", "Airbus") or real airline logos/names in shipped assets.
  - Shipped traffic uses realistic fictional/regional 3-letter callsign prefixes (e.g., `BOS`, `EUR`, `ANA`, `GLF`, `ATL`, `MED`) with an extensible JSON callsign-pack format for future user customization.
- **First-Time Android Developer Ergonomics:** Toolchain and testing workflow must allow rapid iteration and multi-client co-op testing on Windows desktop before deploying APKs to Android devices.

---

## 4. Technical Approaches Considered & Selection

| Approach | Summary | Trade-offs | Verdict |
|---|---|---|---|
| **A. Flutter + Impeller 2D Canvas + Self-Hosted Rust WebSocket Relay & Rust Airport Pipeline** | Pure Dart simulation core (`sim_core`), Flutter Impeller GPU vector radar (`CustomPainter`), responsive touch UI, Dockerized **Rust (`axum`/`tokio`)** relay & METAR cache on user's VPS, and a **Rust CLI** airport data compiler. | Slightly larger APK (~25 MB) than Native Kotlin; requires Flutter + Rust toolchains. Huge win: 60–120 FPS vector radar + best mobile tactical UI + ultra-tiny/fast Rust VPS server (~10 MB RAM) + run 4 desktop windows side-by-side to test co-op + free future iOS path. | **SELECTED** |
| **B. Native Android (Kotlin + Jetpack Compose + Skia Canvas)** | Official Android stack, smallest APK (~12–15 MB), lowest memory/battery overhead, zero abstraction layer. | Permanently locked to Android (full rewrite for iOS); harder to run 4 simultaneous clients on PC during development (requires multiple emulators). | Strong runner-up |
| **C. Godot 4 (2D Engine + GDScript)** | Lightweight open-source game engine with visual editor and built-in shaders. | Complex mobile touch UI (dynamic wrapping phraseology chips, flight strips, safe-area responsiveness) is significantly clunkier than Flutter. | Dropped |
| **D. Unity 2D** | Full 3D/2D commercial engine. | Heavy APK (40–60 MB+), higher battery/heat, weak text-heavy responsive mobile UI, large editor footprint (~15 GB), commercial licensing constraints once revenue scales. | Dropped |

**Why Approach A Wins:** An authentic ATC simulator is **50% crisp 60–120 FPS vector radar rendering** and **50% ultra-fast tactical touch UI** (state-aware clearance chips, flight strips, METAR bar, lobby). Flutter's Impeller GPU renderer handles vector geometry and typography cleanly at any zoom level, its UI framework excels at complex touch layouts, pure Dart isolates deterministic simulation tests from UI, and desktop builds allow instant 4-window local co-op testing against the VPS relay.

---

## 5. Core Gameplay: 4 Concentric ATC Roles

Real-world aviation's 6 positions (`DEL`, `GND`, `TWR`, `DEP`, `APP`, `CTR`) are consolidated into **4 concentric operational rings** expanding outward from the terminal gates to high-altitude airways:

```text
┌──────────────────────────────────────────────────────────────────────┐
│ RING 4: CTR (En-Route / Area Control)       ~50–200 NM │ FL150–FL410 │
│ High-altitude airways, STAR entry descent, cruise climbs, overflights│
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ RING 3: APP / DEP (TRACON / TMA)         ~10–50 NM │ 3000–FL150│  │
│  │ SID departure climb (DEP) + STAR descent, vectoring, ILS (APP) │  │
│  │  ┌──────────────────────────────────────────────────────────┐  │  │
│  │  │ RING 2: TWR (Tower Control)           ~0–10 NM │ SFC–3000│  │  │
│  │  │ Active runways, line-up, takeoff/landing, go-around      │  │  │
│  │  │  ┌────────────────────────────────────────────────────┐  │  │  │
│  │  │  │ RING 1: GND (DEL + GND Combined)   Apron & Taxiways│  │  │  │
│  │  │  │ IFR clearance, pushback/start, taxi routing, gates │  │  │  │
│  │  │  └────────────────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### Role Details & Default Scopes

1. **`GND` — Ground & Clearance Delivery (DEL + GND Combined)**
   - **Scope View:** High-zoom **SMR (Surface Movement Radar)** showing terminals, numbered gates/stands, aprons, named taxiways (`A`, `B1`, `N`), holding points, and runway edges.
   - **Responsibilities:**
     - **IFR Clearance Delivery (`DEL`):** Approve flight plan (assign active departure runway, SID, initial climb altitude, squawk code, QNH).
     - **Pushback & Startup:** Approve pushback with facing direction (North/South/East/West or taxiway tail direction) while checking apron traffic conflicts.
     - **Outbound Taxi:** Route departing aircraft from apron to the active runway holding point via named taxiways.
     - **Inbound Taxi:** Accept vacated arrivals from `TWR` and route them cleanly to an appropriately sized free gate (`L/M/H/J` wingspan check).
   - **Active Runway Crossing Rule (VATSIM Temporary Handoff — User Confirmed):**
     - `GND` **never** clears an aircraft to cross an active runway unilaterally.
     - When a taxi route crosses an active runway, `GND` routes the aircraft to `HOLD SHORT RWY XX` and initiates a **temporary handoff to `TWR`**.
     - `TWR` accepts ownership, issues `CROSS RWY XX` when safe, and once the aircraft vacates the runway edge, `TWR` hands it back to `GND` to continue taxiing. (If `TWR` is covering `GND` top-down, the same player handles both seamlessly without a handoff delay.)
   - **Handoffs:** Outbound at departure holding point or active-runway crossing holding point → `TWR`. Inbound accepted from `TWR` upon runway vacation or crossing completion.

2. **`TWR` — Tower Control**
   - **Scope View:** **Aerodrome & Final Approach Radar** (~10 NM radius) showing active runways, extended centerlines, 4/8/10 NM final range rings, ILS glidepath indicators, runway exit points, and immediate holding points.
   - **Responsibilities:**
     - Strict exclusive authority over all active runways (only one aircraft may occupy a runway at a time).
     - Approve active runway crossings (`CROSS RWY XX`) for taxiing aircraft temporarily handed off by `GND`, then return them to `GND`.
     - Sequence departures (`Line Up and Wait`, `Cleared for Takeoff`) respecting **ICAO Wake Turbulence departure spacing** (e.g., 2 min behind Heavy, 3 min behind Super for lighter aircraft).
     - Issue `Cleared to Land` or `Go Around` (if runway is occupied, unstable, or wake spacing violated).
     - Clear vacated arrivals off the runway and hand off to `GND`; hand off airborne departures passing safe climb/airport boundary (~1,500–2,000 ft) to `APP/DEP`.

3. **`APP/DEP` — Approach & Departure Control (TRACON / TMA)**
   - **Scope View:** **Terminal Radar** (~10–50 NM radius) showing TMA boundary, SID/STAR routes, named waypoints with published altitude/speed constraints, holding stacks (e.g., Heathrow's BNN/LAM/BIG/OCK), minimum vectoring altitudes (MVA), and ILS localizer feathers.
   - **Responsibilities:**
     - **Departure (`DEP`):** Accept airborne departures from `TWR`, climb them cleanly via `CLIMB VIA SID` (full VNAV profile) or explicit radar vectors/altitude overrides, keep them separated from arrivals, and hand off to `CTR` approaching TMA ceiling (~FL150–FL190).
     - **Approach (`APP`):** Accept descending arrivals from `CTR`, sequence them using `DESCEND VIA STAR` (full VNAV adherence), speed control, altitude overrides, heading vectors, direct-to-fix, or holding patterns, align them onto the ILS localizer at ≤ 30° intercept angle below glideslope, issue `Cleared ILS RWY XX`, and hand off to `TWR` once established on final (~8–10 NM out).
   - **Separation Minima:** 3 NM lateral OR 1,000 ft vertical (plus Wake Turbulence final-approach distance minima: 4–8 NM depending on leader/follower category).

4. **`CTR` — En-Route / Area Control**
   - **Scope View:** **High-Altitude FIR Radar** (~50–200 NM radius) showing sector boundaries, high-altitude airways, entry/exit fixes, TMA perimeter ring, and top-of-descent markers.
   - **Responsibilities:**
     - **Inbounds:** Accept arrivals entering the FIR at cruise altitude (FL240–FL390), manage vertical/lateral spacing, clear them `DESCEND VIA STAR` or step-descend to meet STAR entry constraints, and hand off to `APP/DEP` before the TMA boundary.
     - **Outbounds:** Accept climbing departures from `APP/DEP`, clear them to requested cruise FL along airways/exit fixes, and release them at the FIR exit boundary.
     - **Overflights:** Manage high-altitude transiting aircraft crossing the sector without landing at the airport, ensuring conflict-free passage against climbing/descending hub traffic.
   - **Separation Minima:** 5 NM lateral OR 1,000 ft vertical (RVSM).

### IVAO / VATSIM Top-Down Coverage & AI Seat Delegation (User Confirmed)
Real-world **IVAO / VATSIM Top-Down Control** governs vacant lower positions along the hierarchy `CTR` > `APP/DEP` > `TWR` > `GND`:
- **Automatic Top-Down Coverage:** Whenever a lower seat has no human player assigned, the **nearest occupied higher human role** automatically covers it (e.g., if 2 friends join as `TWR` and `CTR`, `TWR` automatically covers `TWR + GND` and `CTR` covers `CTR + APP/DEP` — letting 2 players run the entire 4-ring airport without AI!).
- **AI Delegation for Vacant Upper (or Optional Lower) Seats:**
  - Any vacant seat **above** the highest human player (e.g., solo player choosing `TWR` → `APP/DEP` and `CTR` are vacant above) is automatically controlled by **AI Controllers**.
  - In the Lobby, the Host can also toggle any vacant **lower** seat between **`TOP-DOWN`** (default, covered by the higher human) and **`AI`** (if a player wants to focus strictly on `APP/DEP` or `CTR` alone without managing ground taxiways).
- **Mid-Session Scope Switching:** Any player covering multiple rings via Top-Down sees a compact **Scope Switcher Pill Bar** (`[GND] [TWR]`) in the top HUD with live unread/alert badges; tapping a pill instantly switches camera bounds, map layer presets, and clearance root actions while preserving each scope's last zoom/pan state.

### Aircraft Lifecycle Flows
- **Departure:** `Parked at Gate` (`GND`: IFR Clearance → Pushback → Taxi → Hold Short; if active runway crossing needed: temporary `GND` → `TWR` → `GND`) → **Handoff** → `TWR` (Line Up → Takeoff → Initial Climb) → **Handoff** → `APP/DEP` (Climb via SID / Vectors) → **Handoff** → `CTR` (Cruise Climb → Sector Exit).
- **Arrival:** `Sector Entry` (`CTR`: Descend via STAR / Descent to STAR entry) → **Handoff** → `APP/DEP` (STAR VNAV / Hold / Vectors / ILS Capture) → **Handoff** → `TWR` (Landing Clearance → Rollout → Vacate) → **Handoff** → `GND` (Taxi to Gate, using `TWR` temp handoff if crossing an active runway → Parked).
- **Overflight:** `Sector Entry` (`CTR`: Maintain/Change FL or Vector around conflicts → Sector Exit).

---

## 6. Progressive Clearance Builder (`twrctrl.com`-Inspired) & One-Tap Handoff

### State-Aware Tap-to-Chain Command Bar
Typing full commands on a mobile keyboard breaks flow. Instead, tapping any aircraft owned by the player selects it and opens the **Clearance Builder** docked at the bottom of the screen:

1. **Step 1 (Action Root):** Displays *only* legally valid actions for the aircraft's current state and the player's role.
2. **Step 2..N (Parameters):** Selecting an action advances to the next required/optional token (e.g., direction, taxiway sequence, runway, altitude, heading, speed, fix).
   - **Map-Tap Assist (Builder's Call):** Whenever a token expects a **Taxiway**, **Gate**, **Runway**, or **Waypoint/Fix**, the player can *either* tap the suggested chip in the bar **OR** tap the highlighted object directly on the radar/SMR map to append it!
3. **Live ICAO Phraseology Preview:** As tokens are chained, a single compact line shows the exact radio transmission (e.g., `BOS214, TAXI TO HOLDING POINT RWY 35R VIA A, B2`).
4. **Transmit (`SEND`):** Sends the structured command to the simulation. The pilot responds with a brief realistic **readback** in the radio log ticker (with a subtle radio-click cue) and executes the instruction.

#### Concrete Role Examples
- **`GND` (Parked, Requesting Clearance):** `[IFR CLEARANCE]` → `[RWY 35R]` → `[SID: VADEN 1E]` → `[INITIAL CLIMB 5000ft]` → `[SEND]` *(auto-attaches valid Squawk & live QNH)*.
- **`GND` (Cleared, Ready for Push):** `[PUSHBACK APPROVED]` → `[FACING NORTH | SOUTH | EAST | WEST]` → `[SEND]`.
- **`GND` (Ready to Taxi):** `[TAXI TO]` → `[RWY 35R]` → `[VIA: A -> B -> B2]` *(auto-suggested shortest path chip + manual override)* → `[HOLD SHORT RWY 35R]` *(or automatic stop short at any intersected active runway for `TWR` crossing handoff)* → `[SEND]`.
- **`TWR` (Holding Short for Crossing):** `[CROSS RWY 35L]` → `[SEND]` *(followed by `[HO → GND]` once vacated)*.
- **`TWR` (Holding Short for Departure):** `[LINE UP AND WAIT RWY 35R]` or `[CLEARED FOR TAKEOFF RWY 35R]` *(auto-includes live surface wind from METAR)*.
- **`TWR` (On Final):** `[CLEARED TO LAND RWY 35R]` or `[GO AROUND]`.
- **`APP/DEP` (Airborne — Full VNAV + Override Support):**
  - `[CLIMB VIA SID]` *(aircraft obeys published per-waypoint altitude/speed constraints automatically)*
  - `[DESCEND VIA STAR]` *(aircraft follows published STAR vertical/speed profile down to ILS transition)*
  - Explicit overrides (chainable in one transmission): `[TURN LEFT/RIGHT HDG 260]` + `[DESCEND 4000ft]` + `[REDUCE SPEED 180kt]` → `[SEND]`
  - `[DIRECT TO FIX]`, `[CLEARED ILS RWY 35R]`, `[HOLD AT BIG]`.
- **`CTR` (En-Route):** `[CLIMB / DESCEND FL240]`, `[DESCEND VIA STAR]`, `[DIRECT TO FIX]`, `[TURN HDG]`, `[SPEED MACH / KT]`, `[HANDOFF TO APP]`.

### One-Tap Radar Handoff Protocol & Edge Cases
- **Normal Flow:** When an aircraft approaches the next ring's boundary (or holds short of an active runway / vacates runway / establishes on final), a glowing **`[HO → TWR]`** (or `APP`, `CTR`, `GND`) pill appears on the selected aircraft's action bar and flight strip.
  - **Sender taps once:** Aircraft enters `HANDOFF_PENDING` (pulsing indicator on both scopes).
  - **Receiver (Human):** Sees a pulsing amber incoming badge + subtle chime, taps **`[ACCEPT]`** (single tap) → ownership transfers instantly, pilot checks in on frequency.
  - **Receiver (AI):** Validates readiness and accepts after a realistic 2–4 second delay.
- **Rejection (Design Call):** Either a human or AI receiver can tap **`[REJECT]`** with a one-tap reason (`TOO HIGH`, `NOT ESTABLISHED`, `HOLD / SPACING`, `RUNWAY BUSY`). Ownership returns immediately to the sender with a clear amber toast so they can correct (e.g., descend or vector) and re-initiate.
- **Missed / Overdue Handoffs (Design Call):**
  - If a sender forgets to hand off (or the receiver ignores a pulsing handoff) past the sector boundary, the **sender retains control** (no silent teleport/auto-steal), a flashing **`HANDOFF OVERDUE`** badge triggers, and penetrating > 3 NM (TMA) or > 10 NM (FIR) into the next sector logs a procedural handoff violation.
  - **AI Receiver Tolerance:** If a human sends a slightly early or imperfect handoff to AI `TWR`, AI accepts if safely salvageable; if the aircraft is unestablished or way too high/fast inside 5 NM, AI either rejects before 6 NM or commands an immediate realistic **Go-Around** and hands it back to `APP/DEP`.

### In-App One-Tap Quick Coordination (User Confirmed)
Because VoIP is excluded from v1, a compact, collapsible **Team Coordination Pill** sits in the top bar for instant inter-controller teamwork without clogging the radar:
- **Presets:** `[HOLD DEPARTURES]`, `[RESUME DEPARTURES]`, `[GO-AROUND INBOUND]`, `[EXPECT HOLDING / DELAY]`, `[CROSSING REQUESTED]`.
- **Target & Delivery:** One tap sends a non-blocking banner notification + subtle chime to the relevant neighboring controller(s) (with sender role badge & timestamp).
- **AI Integration:** AI controllers both **emit** relevant alerts (e.g., AI `TWR` triggers `GO-AROUND INBOUND` to human `APP/DEP`) and **obey** human alerts (e.g., tapping `HOLD DEPARTURES` makes AI `TWR`/`GND` pause takeoff releases until `RESUME DEPARTURES` is tapped!).

---

## 7. Real-World Airport Data Packs & Live METAR Weather

### Launch Airport Lineup (2 Simple Free-Selectable Starters + 5 Pro Mega-Hubs)
All 7 airports share the exact same `AirportPack v1` schema. Delivery starts with **`LTBJ`** (simple single-runway starter) + **`LTFM`** (complex multi-runway vertical slice proving active runway crossings & parallel ops), followed by the remaining 5 hubs:

| Tier | ICAO | Airport | Signature ATC Role & Challenge |
|---|---|---|---|
| **Free Starter** *(Free users pick from `LTBJ` or `EGKK`)* | **`LTBJ`** | İzmir Adnan Menderes (Turkey) | Clean, beginner-friendly layout ideal for learning all 4 rings (`GND`→`CTR`) without multi-runway overload. |
| **Free Starter** *(Free users pick from `LTBJ` or `EGKK`)* | **`EGKK`** | London Gatwick (UK) | World's most iconic single-runway international airport — crisp high-tempo sequencing on one active runway. |
| **Pro Mega-Hub** | **`LTFM`** | Istanbul Airport (Turkey) | Multi-parallel runway complex, massive taxiway network, active runway crossings, high simultaneous flow. |
| **Pro Mega-Hub** | **`EGLL`** | London Heathrow (UK) | Iconic dual-parallel runways + 4 famous holding stacks (`BNN`, `LAM`, `BIG`, `OCK`) under approach compression. |
| **Pro Mega-Hub** | **`KJFK`** | New York JFK (USA) | Intersecting + parallel runway geometry, complex runway crossings, heavy transatlantic mix. |
| **Pro Mega-Hub** | **`OMDB`** | Dubai International (UAE) | Extreme density + high `A388` Super wake-turbulence mix on dual parallel runways; hot/windy METAR conditions. |
| **Pro Mega-Hub** | **`EDDF`** | Frankfurt Airport (Germany) | 4 runways with strict real-world operational rules (dedicated landing runway `07L/25R`, departure-only `18`). |

### Airport Data Pack Schema & Free Sourcing Pipeline (Rust CLI)
To guarantee accuracy at zero API cost (and allow offline single-player), airport packs are compiled offline via a **Rust CLI workspace crate** (`tools/airport_pipeline/`) and bundled as versioned JSON assets (`assets/airports/<ICAO>.json`):
- **Hybrid Sourcing Strategy (Design Call):**
  - **Automated Extraction (Rust):** Fast, strongly-typed Rust CLI (`reqwest` + `csv` + `serde`) automatically pulls & normalizes **OurAirports (CSV)** (verified airport coordinates, elevation, runway dimensions, headings, frequencies) and **OpenStreetMap (Overpass API)** (real-world taxiway polylines, taxiway letter designations, aprons, and gate coordinates), building a validated **Taxiway Graph** (with automated connectivity & active-runway crossing node detection).
  - **Curated AIP Procedure Files (No Fragile PDF Scrapers in v1):** Real-world waypoints, ILS courses/glideslopes, SIDs/STARs (with per-waypoint VNAV altitude constraints `AT` / `AT_OR_ABOVE` / `AT_OR_BELOW` / `BETWEEN` and speed constraints), holding stacks, transition altitudes, sector boundaries, and **runway configuration profiles** (e.g., `North Ops` vs `South Ops`, arrival/departure runway assignments) are authored in clean, version-controlled **YAML/JSON source files** verified directly against official public AIPs (DHMİ, UK NATS, FAA CIFP, UAE GCAA, DFS). The Rust compiler merges and cross-validates both layers into a single compact `AirportPack v1` JSON.
- **Future Paid-API Readiness:** The `AirportPack v1` schema is strictly decoupled from data sourcing. Once the app generates revenue, a Rust ARINC 424 / Navigraph converter can generate the exact same `AirportPack` JSON with zero changes to `sim_core` or Flutter UI.

### Live METAR & 7-Day Rolling Average Weather Integration (Rust VPS + SQLite)
- **Source:** Free NOAA Aviation Weather Center API (`https://aviationweather.gov/api/data/metar?ids=LTBJ,EGKK,LTFM,EGLL,KJFK,OMDB,EDDF&format=json`).
- **Rust VPS Caching & 7-Day History:** The self-hosted Rust VPS polls NOAA METAR every 10 minutes per ICAO, caches the latest live METAR in memory, and archives hourly observations in a lightweight **SQLite** database (pruning records older than 7 days).
  - **`Clearance Pro` Sessions:** Receive **real-time live METAR** (actual current wind, gusts, QNH, visibility, LVP fog/storms) plus optional Host Custom Weather scenarios.
  - **`Clearance Basic` (Free) Sessions:** Do **not** receive live METAR; instead, the VPS serves a **7-day rolling historical average METAR** (circular vector mean wind direction, mean wind speed, mean QNH, mean temperature, prevailing visibility) computed from SQLite history! All players in a room still receive identical synchronized weather.
- **Runway Configuration & Mid-Session Wind Shifts (Design Call):**
  - Each `AirportPack` defines real-world **Runway Configuration Profiles** (mapping wind regimes to active arrival/departure runway roles, e.g., `LTFM North Ops: 34L/35R ARR, 34R/35L DEP`; `EDDF West Ops: 25R ARR-only, 18 DEP-only`).
  - At **session start**, the optimal configuration is **auto-selected from live METAR wind** (with optional Host override in the Lobby before starting).
  - **During an active session**, live METAR updates continuously refresh **surface/aloft wind vectors, QNH, visibility, and LVP status**, while **active runway assignments remain locked** for the duration of the session to avoid chaotic mid-shift taxiway deadlocks (manual mid-session runway flips are deferred to post-v1).
- **Simulation Effects of METAR:**
  - **Wind Direction & Speed (and Gusts):** Determines real ground speed vs. indicated airspeed (IAS/TAS) and crosswind/crab angle on final.
  - **QNH (Altimeter):** Included in IFR/approach clearances and drives pressure altitude realism.
  - **Visibility & Cloud Ceiling (IMC / LVP):** Triggers Low Visibility Procedures (LVP) when below minima (increased final approach spacing & stricter runway hold-short protection).
  - **Offline / Custom Fallback:** If playing offline or if the Host selects "Custom Weather" in the lobby, the Host can pick wind/visibility presets or keep the last cached real METAR.

---

## 8. Aircraft Catalog, Physics & AI Controllers

### Aircraft Performance & Visual Differentiation
Shipped catalog covers ~16 representative real ICAO types across all 4 wake categories:
- **`L` (Light):** `C172`, `BE20`, `C56X` (small GA / business jet)
- **`M` (Medium):** `AT76`, `DH8D`, `E190`, `A319`, `A320`, `A321`, `B738`, `B38M`
- **`H` (Heavy):** `B763`, `A333`, `B789`, `A359`, `B77W`, `B748`
- **`J` (Super):** `A388`

Each type defines realistic performance curves: taxi speed, rotation/takeoff roll distance, climb/descent rates by altitude band, cruise Mach/IAS, approach speed (`Vref`), bank/turn rate, wake category, gate wingspan class, and a distinct **vector top-down silhouette** (rendered to scale on `GND` SMR and as crisp class-coded radar targets with velocity vectors on `TWR`/`APP`/`CTR`).

### Physics & Realism Rules
- **Deterministic Fixed-Timestep Simulation (`10 Hz` logic tick in `sim_core`):**
  - Smooth heading turns (standard rate 3°/s, bank-limited), realistic acceleration/deceleration inertia, altitude capture smoothing, **full VNAV autopilot** for `CLIMB VIA SID` / `DESCEND VIA STAR` (computing top-of-descent / step-climb profiles to honor per-waypoint `AT`, `AT_OR_ABOVE`, `AT_OR_BELOW`, `BETWEEN` altitude and speed limits until explicitly overridden by ATC), true-airspeed/ground-speed conversion with live METAR wind vector, and taxiway graph path-following with nosewheel cornering slowdown, active-runway crossing hold-short stops, and queue spacing behind preceding aircraft.
- **Safety & Violation Detection:**
  - **STCA (Short-Term Conflict Alert):** Triggered when two airborne aircraft breach lateral + vertical separation (or projected within 60 seconds). Visual red flash + subtle alert tone.
  - **Wake Turbulence Violation:** Triggered on takeoff/final if spacing behind `H`/`J` aircraft is below ICAO minima.
  - **Runway Incursion:** Triggered if an aircraft enters an active runway without `TWR` clearance (`TAKEOFF` / `LINE UP` / `CROSS RWY`) or while another aircraft is rolling/landing.
  - **Missed Approach (Auto Go-Around):** Aircraft automatically executes a realistic go-around if un-cleared to land by decision altitude (~500 ft AGL), not established on localizer, or if the runway is occupied.
- **Session Mode (Design Call for User Confirmation):** Host selects between **Realistic Shift Mode** (continuous play with live safety score, delay metrics, and incident log — no sudden arcade game over) or **Strict Exam Mode** (session ends after N critical separation/incursion violations).

### AI Controllers (Single-Player & Partial Co-op)
- Any of the 4 roles **not** occupied by a human player and **not** covered via IVAO/VATSIM Top-Down by a higher human player is run by a dedicated **AI Controller** inside `sim_core`.
- AI Controllers issue the **exact same `ClearanceCommand`, `HandoffCommand`, and `CoordAlert` objects** as human players (no hidden cheating shortcuts):
  - **AI `GND`:** Issues IFR clearances, manages conflict-free pushbacks, computes A* taxi paths on the taxiway graph, halts short of active runways and hands off to `TWR` for runway crossings, accepts returned aircraft to finish taxi, and routes vacated arrivals to free gates.
  - **AI `TWR`:** Manages active runway crossings (`CROSS RWY` → hand back to `GND`), sequences departures/arrivals with wake spacing, respects `HOLD DEPARTURES` coordination alerts, issues takeoff/landing clearances (or rejects/go-arounds unsafe finals), hands off departures to `APP/DEP` and vacated arrivals to `GND`.
  - **AI `APP/DEP`:** Climbs departures via SID VNAV to TMA ceiling and hands off to `CTR`; manages STAR VNAV arrivals, sequences onto ILS localizer with 3 NM+ / wake spacing, and hands off to `TWR`.
  - **AI `CTR`:** Descends arrivals via STAR to entry fixes and hands off to `APP/DEP`; climbs departures to cruise FL and clears them out; separates overflights vertically/laterally.
- **Hot-Swap Support:** If a teammate disconnects mid-game, AI (or the nearest higher human via Top-Down if preferred) seamlessly assumes their seat after a short grace period; when they reconnect, control returns cleanly.

---

## 9. Multiplayer Architecture & Self-Hosted Rust VPS Relay

### Host-Authoritative Topology
- **Simulation Authority:** The **Host player's device** runs `sim_core` (all aircraft physics, VNAV, conflict detection, Top-Down ownership resolution, and AI for delegated vacant roles).
- **Self-Hosted VPS (`server/relay/` — Rust):** A lean, high-concurrency **Rust (`axum` + `tokio` + `tokio-tungstenite` + `reqwest` + `serde`)** server compiled as a static binary (~6–8 MB, ~10–15 MB RAM at runtime) and deployed via multi-stage Docker (`scratch`/`distroless`) behind TLS (`wss://` via Caddy or Nginx on the user's VPS).
  - Generates unique **6-digit numeric room codes** (e.g., `482915`, easy to read aloud or message on WhatsApp/Discord).
  - Maintains lock-free / `DashMap` in-memory room registry (room code, host socket, up to 3 guest sockets, seat assignments + vacant-seat Top-Down/AI mode map, lobby settings).
  - Routes client clearance/handoff/coordination requests → Host for authoritative validation & execution.
  - Broadcasts Host state deltas → all connected clients.
  - Serves cached live METAR via HTTP/WS (`GET /metar/:icao` and room sync payload) with a shared 10-min TTL cache.
  - Future-ready endpoint stub (`POST /entitlements/verify`) for Google Play subscription receipt verification when monetization goes live.

### Network Protocol (`v1` JSON over WSS)
- **Lobby Messages:** `CREATE_ROOM`, `JOIN_ROOM(code, playerName)`, `CLAIM_ROLE(role)`, `SET_VACANT_SEAT_MODE(role, TOP_DOWN | AI)`, `UPDATE_LOBBY_CONFIG(airport, runwayConfigOverride, density, arrDepRatio, weatherMode, shiftMode)`, `START_SESSION`.
- **Gameplay Messages:**
  - Client → Host: `ISSUE_CLEARANCE(aircraftId, commandPayload)`, `INITIATE_HANDOFF(aircraftId, targetRole)`, `ACCEPT_HANDOFF(aircraftId)`, `REJECT_HANDOFF(aircraftId, reasonCode)`, `SEND_COORD_ALERT(targetRole, alertPreset)`.
  - Host → Clients:
    - `STATE_SNAPSHOT`: Full authoritative state sent on session start and client reconnect (includes effective role-coverage map for Top-Down HUD pills).
    - `STATE_DELTA` (**2 Hz** compact payload — position, heading, altitude, speed, vertical speed, VNAV state, ownerRole, handoffState for active aircraft). Clients interpolate smoothly at **60–120 FPS** between ticks!
    - `EVENT_BROADCAST` (instant): Clearances, pilot readbacks, handoff pings/rejections, coordination alerts, STCA alerts, METAR updates.
- **Bandwidth Estimate:** ~5–15 KB/sec per client even at Rush Hour (60 active aircraft) — works effortlessly on mobile 4G/5G and negligible VPS bandwidth.
- **Disconnect Handling:**
  - *Guest drops:* Seat marked `RECONNECTING` for 60s (AI covers seat immediately so traffic doesn't crash); client can auto-rejoin with the same room code and session token.
  - *Host drops:* Room stays alive briefly (15s) for host reconnect; if host doesn't return, session ends cleanly with a summary screen.

---

## 10. Mobile 2D Radar UX & Visual Design

### Visual Identity (VATSIM-Authentic + Mobile-Legible)
- **Palette (Zero Purple, Dark Aviation Radar):**
  - Background: Deep radar slate/charcoal (`#0B1117`), muted sector polygons (`#131D27`), subtle range rings (`#1E2D3D`).
  - Owned Traffic: Crisp aviation cyan (`#38BDF8`) or phosphor emerald (`#34D399`).
  - Incoming Handoff / Crossing Request: Pulsing amber (`#FBBF24`).
  - Other-Sector Traffic (situational awareness): Dimmed steel gray (`#64748B`).
  - Conflict Alert (STCA) / Incursion / Overdue Handoff: High-visibility signal red (`#F43F5E`).
- **Typography:** Monospace tabular figures (`JetBrains Mono` / `Roboto Mono`) so altitudes (`FL240`, `045`), speeds (`250`), and callsigns align cleanly without jitter.

### Mobile Ergonomics & Screen Layout (Design Call: Landscape-Primary)
Phones are held in **Landscape orientation** during active radar sessions (giving proper horizontal airspace room + thumb reach at bottom & sides):

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ [LTFM] [GND•1][TWR*] │ 35012KT Q1015 RWY 35R/35L │ [COORD] │ ROOM:482915│
├─────────────────────────────────────────────────────┬───────────────────┤
│                                                     │ FLIGHT STRIPS     │
│                                                     │ ┌───────────────┐ │
│              2D IMPELLER VECTOR RADAR               │ │▲ BOS214 B738/M│ │
│         (Pinch-Zoom / Pan / Tap-to-Select)          │ │  RWY35R  HLD  │ │
│                                                     │ └───────────────┘ │
│            ● BOS214                                 │ ┌───────────────┐ │
│              B738 030↑ 190                          │ │▼ EUR408 A359/H│ │
│                                                     │ │  ILS35L  8NM  │ │
│                                                     │ └───────────────┘ │
├─────────────────────────────────────────────────────┴───────────────────┤
│ BOS214 │ [CLEARED TAKEOFF] [LINE UP] [CROSS] │ [HO → APP] │  [ SEND ]   │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Top-Down Scope Switcher:** When a player covers multiple rings (e.g., `TWR` covering `GND` top-down), compact scope pills (`[GND•1][TWR*]`) show unread alerts/handoffs on sibling rings and switch scopes in 1 tap while preserving each scope's camera zoom/pan.
- **Quick Coordination Pill (`[COORD]`):** Expands a compact overlay row of one-tap presets (`HOLD DEP`, `RESUME DEP`, `GO-AROUND`, `EXPECT DELAY`) without obscuring the radar center.
- **Smart Label De-confliction:** Leader lines automatically fan out in 8 compass directions around targets so data blocks never pile on top of each other.
- **Generous Touch Hitboxes:** Minimum `48x48 dp` invisible touch target around every aircraft and clickable map fix/taxiway.
- **Collapsible Strip Drawer:** Players on smaller phones can collapse the right-hand Flight Strip panel to a thin tab for 100% fullscreen radar, expanding with one swipe.
- **Role-Tailored Layer Presets:** Each role automatically enables only relevant map detail (e.g., `GND` shows gate numbers & taxiway centerlines; `APP/DEP` shows SID/STAR lines, VNAV constraint labels & ILS feathers; `CTR` shows high-altitude airways & sector rings) with quick toggle buttons for optional overlays (labels, velocity predictor lines 1/2/3 min, range rings).

---

## 11. Monetization (Single-App Subscription) & ATC Career Rank System

### Single-App Free vs. `Clearance Pro` Subscription
There is **one** app (`Clearance: ATC Co-op`) on Google Play with **Free (`Clearance Basic`)** and **Subscription (`Clearance Pro` — Monthly / Yearly + 7-Day Free Trial)** tiers:

| Feature | `Clearance Basic` (Free) | `Clearance Pro` (Subscription) |
|---|---|---|
| **Co-op Player Limit** | Max **2 players total** (`Host + 1`) | Full **4-player co-op** (`GND + TWR + APP/DEP + CTR`) |
| **Airports** | **1 selectable simple starter** (player chooses **`LTBJ`** or **`EGKK`**) | **All 7 launch airports** (`LTBJ`, `EGKK`, `LTFM`, `EGLL`, `KJFK`, `OMDB`, `EDDF`) + future hubs |
| **Ads** | **1 pre-session ad** before radar opens *(zero mid-shift interruptions)* | **100% Ad-Free** |
| **METAR / Weather** | **7-day rolling historical METAR average** (from Rust VPS SQLite; no live METAR) | **Real-Time Live METAR** + custom storm/fog/LVP scenarios |
| **Traffic Density** | Low / Medium | High / **Rush Hour / Ultra** + custom Arr/Dep ratio |
| **Runway Config & Speed** | Auto runway selection, `1x` speed | Host **Runway Ops override** (`North/South Ops`), `1x / 2x` solo speed |
| **Radar Themes** | Standard Dark Radar | *EuroScope Classic*, *vSTARS Blue*, *Amber Phosphor* |
| **Emergencies (v2)** | Standard ops | *Mayday / Pan-Pan* (engine failure, medical priority, hydraulic fault) |
| **Career & Leaderboards** | Rank progression `OBS → S1 → S2` + last 3 shift summaries | Full `OBS → C3` career, advanced checkrides, full history & **Global Leaderboards** |

- **Host-Shares-Pro Viral Rule:** When a `Clearance Pro` subscriber hosts a room, up to 3 guests (including Free users) can join that 4-player Pro session for free.
- **v1 Architecture Hook:** `EntitlementService` (`Free` vs `Pro`) + compile-time `devUnlockAll` flag during development/closed beta; Google Play Billing (`in_app_purchase`) + Google Mobile Ads (pre-session interstitial for Free) + Rust VPS receipt verification wired cleanly in Phase 4.

### VATSIM/IVAO-Inspired ATC Career Rank & Checkride System
Players build a persistent ATC career backed by lightweight **SQLite** on the self-hosted Rust VPS (zero external DB cost):
1. **`OBS` (Trainee):** Starting rating.
2. **`S1` (Ground Controller):** Earned via clean `GND` (`DEL+GND`) ops (zero pushback/taxiway deadlocks or runway incursions).
3. **`S2` (Tower Controller):** Earned via `TWR` ops + passing a short **Practical Checkride** (Strict Exam shift with zero critical violations).
4. **`S3` (Approach Controller):** Earned via `APP/DEP` VNAV SID/STAR + ILS sequencing + Practical Checkride *(Pro)*.
5. **`C1` (Center Controller):** Earned via `CTR` + **Top-Down** mastery + high-density Practical Checkride *(Pro)*.
6. **`C3` (Senior Controller):** Top-tier rating earned via high safety scores under LVP/storm conditions and co-op teamwork *(Pro)*.

- **XP & Safety Scoring (`sim_core`):** Each completed shift awards ATC XP based on **Safety Score (0–100)**, **Aircraft Handled**, **Average Delay**, and **Co-op Team Bonus**; STCA separation breaches, Wake Turbulence violations, Runway Incursions, and Overdue Handoffs deduct points.
- **Lobby & HUD Visibility:** Every player's rank badge (`[S1]`, `[S2]`, `[C1]`) displays next to their callsign/name in Co-op Lobbies and the top radar bar.

---

## 12. Repository Structure & Phased Delivery

Project slug: **`clearance-atc-coop`** (Flutter package: `clearance_atc_coop`; Rust Cargo workspace at root).

```text
clearance-atc-coop/
├── Cargo.toml                 # Rust workspace (server/relay + tools/airport_pipeline)
├── packages/
│   └── sim_core/              # Pure Dart deterministic ATC simulation, VNAV physics, AI, Top-Down engine & unit tests
├── apps/
│   └── clearance_client/      # Flutter app (`clearance_atc_coop`: Android primary + Desktop co-op testing)
│       ├── assets/airports/   # Verified LTBJ, EGKK, LTFM, EGLL, KJFK, OMDB, EDDF JSON data packs
│       └── lib/               # Radar Canvas (CustomPainter), Clearance Builder UI, Flight Strips, Lobby, WS Client, Entitlements
├── server/
│   └── relay/                 # Rust (axum + tokio + SQLite) WebSocket Relay, Live & 7-Day Avg METAR, Ranks & Multi-Stage Dockerfile
├── tools/
│   └── airport_pipeline/      # Rust CLI: OSM/OurAirports extraction + curated AIP YAML compiler & validator
└── docs/
    └── superpowers/specs/     # Design specs and implementation plans
```

### Delivery Phases (4 Sub-Plans)
1. **Phase 1 — Simulation Core & Starter Data Packs (`LTBJ` + `LTFM`):** Build Rust `airport_pipeline` (automated OSM/OurAirports + curated AIP YAML), generate validated `LTBJ.json` & `LTFM.json`, implement pure Dart `sim_core` (VNAV physics, 4-role clearance state machine, VATSIM active runway crossing temp handoffs, IVAO/VATSIM Top-Down coverage, separation/wake rules, AI controllers, ATC Rank/XP scoring) with full unit tests.
2. **Phase 2 — Single-Player Flutter Client (`LTBJ` + `LTFM` Playable Vertical Slice):** Build 60–120 FPS 2D Impeller radar renderer, mobile label de-confliction, `twrctrl.com`-style clearance builder + map-tap assist, flight strips, one-tap handoffs (accept/reject), top-down scope switcher, quick coordination pills, rank/debrief UI, and solo lobby.
3. **Phase 3 — Self-Hosted Rust VPS Relay, Live + 7-Day Avg METAR, Ranks & 4-Player Co-op:** Build & Dockerize Rust `server/relay` + SQLite (6-digit room codes, Free 2-player / Pro 4-player limits, delta sync, reconnects, NOAA live + 7-day average METAR, persistent Ranks & Leaderboards, coordination broadcast), connect Flutter client, and verify 4-player co-op.
4. **Phase 4 — Remaining 5 Airports, `Clearance Pro` Billing/Ads & Android Release Polish:** Compile & verify `EGKK`, `EGLL`, `KJFK`, `OMDB`, `EDDF` packs, wire Google Play Subscriptions + pre-session Free ad + Pro themes + audio/haptics + signed Android APK/AAB release.

---

## 13. Approved Design Calls & Items Left to the Builder

### Approved Design Calls
1. **Landscape-Primary Orientation:** Active radar gameplay defaults to Landscape on phones/tablets for maximum radar readability + flight strip drawer + bottom clearance chip bar.
2. **Map-Tap Token Assist:** In addition to tapping phraseology chips, tapping a taxiway, gate, runway, or waypoint directly on the map auto-fills the active parameter in the clearance builder.
3. **Active Runway Lock-at-Start + Live Wind/QNH:** Active runway configuration is auto-selected from session weather at start (with Pro Host lobby override) and stays locked during the session while wind, QNH, and visibility update live (mid-session runway flips deferred to post-v1).
4. **Hybrid Rust Airport Pipeline (No Fragile PDF Scrapers):** Automated Rust CLI extraction for OurAirports + OSM Overpass taxiways/gates, merged with clean version-controlled AIP-verified YAML procedure files (SID/STAR VNAV, ILS, holds, sectors) compiled into `AirportPack v1` JSON.
5. **Handoff Rejection & Overdue Rules:** Receivers (human or AI) can reject bad handoffs with one-tap reason tags (`TOO HIGH`, `NOT ESTABLISHED`, `HOLD`); forgotten handoffs keep ownership on the sender with flashing overdue alerts and procedural violation logging (no silent teleport).
6. **Top-Down + Optional Lower-Seat AI Toggle:** Vacant lower seats default to real IVAO/VATSIM Top-Down coverage by the nearest higher human, with a per-seat Lobby toggle to hand any lower seat to AI if a player wants to focus on a single ring.
7. **Session Mode Toggle:** Host chooses between *Realistic Shift* (continuous scoring & incident log) and *Strict Exam* (Checkride / ends after N critical violations).
8. **Numeric 6-Digit Room Codes & Time Scale:** Pure 6-digit numeric codes (`482915`); solo supports `1x` (Free) / `1x–2x` (Pro), co-op locks to `1x`.
9. **Host Disconnect Policy (v1):** 15-second host reconnect grace window, otherwise clean session end (full host migration deferred to post-v1).
10. **Live + 7-Day Average METAR & Ranks on Rust VPS (SQLite):** VPS polls NOAA METAR every 10 min, archives hourly readings in SQLite for 7 days (serving 7-day rolling averages to Free sessions and live METAR to Pro sessions), and persists player ATC Ranks (`OBS → C3`) & leaderboards at zero extra cloud cost.
11. **Single-App Free vs. `Clearance Pro` Subscription:** Free allows max 2 co-op players, 1 selectable simple starter (`LTBJ` or `EGKK`), 1 pre-session ad, 7-day average METAR, Low/Med traffic, and ranks up to `S2`. Pro unlocks 4-player co-op (Host-Shares-Pro), all 7+ airports, ad-free play, live/custom METAR, Rush Hour traffic, themes, and full `OBS → C3` career + Global Leaderboards.

### Left to the Builder (Implementation Details)
- Exact Flutter state management library (e.g., Riverpod vs ChangeNotifier/Bloc).
- Exact spatial index structure (quadtree / uniform grid) for radar hit-testing & label de-confliction.
- Exact serialization details for delta compression (compact JSON keys vs MessagePack) as long as protocol versioning and bandwidth targets (< 20 KB/s) are met.
- Exact visual icon/path coordinates for the 4–5 aircraft silhouette classes and subtle synthesized radio click/chime audio assets.
- Reverse proxy configuration specifics (Caddy vs Nginx) on the user's VPS beyond providing a clean Dockerized HTTP/WS port and healthcheck endpoint.
