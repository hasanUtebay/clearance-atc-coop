# Project Memory - Clearance: ATC Co-op

## Status
- **Official Game Name:** `Clearance: ATC Co-op` (project slug: `clearance-atc-coop`)
- **Stage:** Design Doc APPROVED; creating Phase 1 Implementation Plan (`writing-plans`).
- **Platform:** Android (Primary), Windows Desktop (Co-op Testing), iOS-ready
- **Workspace:** `c:\Users\hasan.utebay\Desktop\clearance-atc-coop` (renamed by user from `atc-coop`)

## Confirmed User Requirements
- **Realism Level:** VATSIM-grade realistic ATC simulation.
- **Visual Style:** 2D real ATC radar scopes (SMR / Tower / TRACON / En-Route), adapted to be ultra-legible and finger-friendly on mobile screens.
- **4 Concentric ATC Roles (Innermost → Outermost):**
  1. **GND (Delivery + Ground Combined):** IFR flight plan clearance (`DEL`), pushback/startup, taxi routing on aprons/taxiways, gate assignment (SMR scope).
  2. **TWR (Tower Control):** Active runways, line-up & wait, takeoff/landing clearances, go-arounds, immediate aerodrome CTR (~5–10 NM, SFC–3,000 ft).
  3. **APP/DEP (Approach & Departure / TRACON Combined):** Post-takeoff climb & SID (`DEP`), STAR descent, speed/altitude separation, vectoring & ILS final alignment (`APP`) (~10–50 NM, 3,000 ft–FL150/190).
  4. **CTR (En-Route / Area Control):** High-altitude airways, inbound descent handoff to APP, outbound climb to cruise FL, and overflights (~50–200+ NM, FL150–FL410).
- **Starter Iconic Airports (5):**
  1. `LTFM` — Istanbul Airport
  2. `EGLL` — London Heathrow
  3. `KJFK` — New York JFK
  4. `OMDB` — Dubai International
  5. `EDDF` — Frankfurt Airport
- **Modes & Unfilled Roles (IVAO / VATSIM Top-Down + AI):**
  - Hierarchy: `CTR` > `APP/DEP` > `TWR` > `GND`.
  - Vacant lower roles default to **IVAO/VATSIM Top-Down** coverage by the nearest higher human role (with a Lobby toggle to delegate any lower vacant role to AI).
  - Vacant upper roles above the highest human are automatically controlled by AI.
  - Multi-ring players switch scopes via a 1-tap Scope Switcher pill bar in the top HUD.
- **Active Runway Crossing (`GND` ↔ `TWR`):** VATSIM-style temporary handoff (`GND` holds short → hands off to `TWR` → `TWR` issues `CROSS RWY` → hands back to `GND`).
- **SID/STAR VNAV:** Full VNAV support (`CLIMB VIA SID` / `DESCEND VIA STAR` respecting per-waypoint altitude/speed constraints, overridable by explicit ATC commands).
- **In-App Quick Coordination:** Non-blocking one-tap coordination alerts between controllers (e.g., `Hold Departures`, `Go-Around Inbound`, `Expect Delay`) with AI reactivity.
- **Design Document:** [2026-12-02-atc-coop-design.md](file:///c:/Users/hasan.utebay/Desktop/atc-coop/docs/superpowers/specs/2026-12-02-atc-coop-design.md) — passed independent builder-check, awaiting user approval before `writing-plans`.
- **Multiplayer & Lobby:**
  - Host creates a room and shares a **6-digit room code** to invite teammates.
  - **Self-hosted on user's own VPS:** Lightweight Node.js/TypeScript WebSocket Relay + METAR cache (zero external cloud costs).
  - Host-authoritative simulation (host phone runs physics/AI; VPS relays room state/commands & caches METAR).
  - Host configures airport traffic density and session parameters.
  - **One-tap handoff** over the radar between controllers.
- **Aircraft Communication (Clearance Builder):**
  - Inspired by `twrctrl.com` — progressive, state-aware tap-to-chain phraseology builder based on the aircraft's current phase.
- **Real-World Airport Data & Weather:**
  - Accurate, real-world data for iconic starter airports (expandable to paid APIs/navdata as the app monetizes).
  - Live **METAR** weather (wind, QNH, visibility, clouds, active runway selection).
- **Aircraft Models & Visuals:**
  - ICAO type designators (`B738`, `A320`, `B77W`, `A388`, etc.) + Wake Turbulence Categories (`L/M/H/J`) + distinct silhouettes by aircraft class/size.
- **Naming:** To be finalized after core game design is locked in.
- **Developer Background:** First Android project; prioritizing **performance, crisp visuals, and fluidity**.

## Environment Recon (Local Machine)
- Installed: `Docker`, `Git` (plus Node/Python, not used in final stack).
- To install during Phase 0 setup: `Rust (rustup / cargo)`, `Flutter SDK (Dart)`, `Android Command-Line Tools / JDK 17` (for Android APK builds).

## Locked-In Technical Architecture
- **Official Title & Slug:** `Clearance: ATC Co-op` (`clearance-atc-coop`, Flutter package `clearance_atc_coop`).
- **Client Stack:** Flutter (Dart) with Impeller GPU-accelerated 2D vector radar (`CustomPainter`) + responsive touch UI (Android primary target, Windows desktop multi-window co-op testing, future iOS ready).
- **Backend / Relay Stack (Rust):** Self-hosted on user's VPS — **Rust (`axum` + `tokio` + `tokio-tungstenite` + `reqwest`)** WebSocket Relay + shared NOAA live METAR cache + multi-stage Docker binary (~6–8 MB, ~10–15 MB RAM). Zero cloud hosting fees.
- **Airport Pipeline (Rust CLI):** `tools/airport_pipeline` Rust crate in root Cargo workspace pulling OurAirports + OSM Overpass and merging AIP-verified YAML procedure files into `AirportPack v1` JSON.
- **Simulation Authority:** Host-authoritative deterministic simulation (`packages/sim_core` pure Dart package) running on host device (or solo device).
- **Launch Airports (7 total — 2 Simple Free-Selectable Starters + 5 Pro Mega-Hubs):**
  - Free Starters (Free users choose between `LTBJ` or `EGKK`): `LTBJ` (İzmir Adnan Menderes), `EGKK` (London Gatwick).
  - Pro Mega-Hubs: `LTFM` (Istanbul), `EGLL` (Heathrow), `KJFK` (New York JFK), `OMDB` (Dubai), `EDDF` (Frankfurt).
- **Monetization & Career Ranks (Single App):**
  - **Free (`Clearance Basic`):** Max 2 players co-op, 1 selectable simple airport (`LTBJ` or `EGKK`), 1 pre-session ad (zero mid-shift ads), **7-day rolling METAR average** (from Rust VPS SQLite; no live METAR), Low/Med density, `1x` speed, rank progression up to `S2`.
  - **`Clearance Pro` (Subscription):** Full 4-player co-op (Host-Shares-Pro allows free guests), all 7+ airports, 100% ad-free, real-time live METAR + custom weather, Rush Hour/Ultra density, Host runway override, `1x/2x` solo, Pro radar themes, `OBS → S1 → S2 → S3 → C1 → C3` full career + Practical Checkrides + Global Leaderboards.
- **Stage:** Phase 1 Implementation Plan APPROVED by user ([2026-12-02-phase1-sim-core-and-airports.md](file:///c:/Users/hasan.utebay/Desktop/clearance-atc-coop/docs/superpowers/plans/2026-12-02-phase1-sim-core-and-airports.md)).
- **Approved Execution Mode:** `subagent-driven-development` (user confirmed "Şuanlık böyle ilerleyelim").
- **Next Immediate Action (in new workspace session):** Start `subagent-driven-development` on `docs/superpowers/plans/2026-12-02-phase1-sim-core-and-airports.md` from Task 1 (install/verify Rust & Dart toolchains, bootstrap Cargo workspace + `sim_core`).
