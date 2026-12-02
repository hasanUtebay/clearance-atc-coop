# Phase 1: Simulation Core & Starter Airport Packs Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the offline Rust `airport_pipeline` compiler (producing verified `LTBJ` and `LTFM` `AirportPack v1` JSON assets) and the complete, deterministically tested pure-Dart `sim_core` ATC simulation engine covering all 4 concentric roles, Full VNAV, VATSIM runway-crossing handoffs, IVAO/VATSIM Top-Down coverage, AI controllers, and Career Rank scoring.

**Architecture:** A polyglot monorepo pairing a **Rust Cargo workspace** (`tools/airport_pipeline`, and `server/relay` in Phase 3) with a pure-**Dart** simulation package (`packages/sim_core`, zero Flutter/UI dependencies). `airport_pipeline` merges OurAirports/OSM geometry with curated AIP YAML procedure files into validated `AirportPack v1` JSON; `sim_core` loads those packs and runs a fixed `10 Hz` deterministic simulation loop where human and AI controllers emit identical structured commands.

**Tech Stack:** Rust (`cargo`, `serde`, `serde_json`, `serde_yaml`, `reqwest`, `csv`, `clap`), Dart 3 (`test`, `collection`, `meta`), Git.

**Spec:** `docs/superpowers/specs/2026-12-02-atc-coop-design.md`

> **Roadmap Note (4 Sub-Plans):** This plan covers **Phase 1** (independently testable via `cargo test` and `dart test`). Subsequent plans will build Phase 2 (Flutter 2D Impeller client on `LTBJ` + `LTFM`), Phase 3 (Rust VPS WebSocket relay, live + 7-day average METAR, SQLite Ranks & 4-player co-op), and Phase 4 (remaining 5 airports `EGKK`/`EGLL`/`KJFK`/`OMDB`/`EDDF`, `Clearance Pro` billing/ads & Android release).

## Global Constraints

- **Stack boundary:** Rust + Dart/Flutter only — zero Python and zero Node.js/TypeScript anywhere in the repo.
- **Project naming:** Official title `Clearance: ATC Co-op`, workspace slug `clearance-atc-coop`, simulation package `sim_core`.
- **IP / Trademark safety:** Aircraft types use strictly standardized ICAO Doc 8643 codes (`B738`, `A320`, `A388`, etc.) + Wake Turbulence categories (`L`, `M`, `H`, `J`). Zero manufacturer names ("Boeing", "Airbus") or trademarked airline names/logos in code or assets; use fictional 3-letter callsign prefixes (`BOS`, `EUR`, `ANA`, `GLF`, `ATL`, `MED`).
- **Fixed timestep:** Deterministic `10 Hz` (`dt = 0.1s`) simulation tick in `sim_core`.
- **4 Concentric Roles:** `GND` (`DEL+GND`), `TWR`, `APP/DEP` (TRACON/TMA), `CTR` (En-Route/FIR), with IVAO/VATSIM Top-Down hierarchy `CTR > APP/DEP > TWR > GND`.
- **Active runway crossings:** Strict VATSIM temporary handoff (`GND` holds short → hands off to `TWR` → `TWR` clears `CROSS RWY` → hands back to `GND`).
- **SID/STAR VNAV:** Full VNAV support (`CLIMB VIA SID` / `DESCEND VIA STAR`) honoring per-waypoint altitude (`AT`, `AT_OR_ABOVE`, `AT_OR_BELOW`, `BETWEEN`) and speed constraints, cleanly overridable by explicit controller commands.
- **ICAO Separation Minima:** `3.0 NM` lateral OR `1,000 ft` vertical in TMA (`APP/DEP`); `5.0 NM` lateral OR `1,000 ft` vertical in En-Route (`CTR`); ICAO Wake Turbulence separation (`J`/`H`/`M`/`L`) on takeoff and final approach.
- **Starter Packs for Phase 1:** `LTBJ` (İzmir Adnan Menderes — Free simple starter) and `LTFM` (Istanbul Airport — Pro multi-runway mega-hub with active runway crossings).

## Review Focus

1. **Circular heading & wind wrap-around across 360°/000°:** Turning from `355°` to `005°` must rotate clockwise `+10°` (never counter-clockwise `-350°`), and headwind calculation for wind `350°` on runway `01` (`010°`) must compute `cos(20°)` headwind, not `cos(340°)` sign error. *(Pinned in Tasks 3 & 5)*
2. **Active runway crossing deadlock & incursion timing:** A taxiing aircraft whose path crosses an active runway must automatically stop at the crossing hold-short node awaiting `GND → TWR` temporary handoff; if `TWR` issues `CROSS RWY` while another aircraft is rolling or on short final inside the protected zone, `RUNWAY_INCURSION` must fire cleanly without corrupting ownership. *(Pinned in Tasks 6 & 9)*
3. **VNAV multi-constraint transitions & ATC override stability:** When a STAR has consecutive constraints (`BETWEEN 8000..11000` → `AT 6000` + `MAX 220 KT`), aircraft must descend smoothly to satisfy both; issuing an explicit `DESCEND 9000` must disengage VNAV altitude tracking cleanly without snapping back to the STAR profile. *(Pinned in Task 5)*
4. **Top-Down authority transitions & mid-handoff disconnect fallback:** In 2-player Top-Down (`TWR` + `CTR` active, `GND` + `APP/DEP` vacant), `TWR` must be authorized to issue `GND` clearances directly without handoff rejection; toggling `GND` to `AI` or disconnecting a human mid-handoff must transfer seat ownership to AI without stranding aircraft. *(Pinned in Tasks 7 & 10)*
5. **Broken airport pack geometry / orphan AIP references:** `airport_pipeline` must reject any input pack with an unreachable gate-to-runway taxi path, an active runway crossing edge lacking a hold-short node, or a SID/STAR leg referencing an undefined waypoint ID before emitting JSON. *(Pinned in Task 2)*

---

## File Structure

```text
clearance-atc-coop/
├── .gitignore
├── Cargo.toml                                        # Rust workspace (members: tools/airport_pipeline)
├── tools/
│   └── airport_pipeline/
│       ├── Cargo.toml
│       ├── data/
│       │   ├── aip/
│       │   │   ├── LTBJ.yaml                         # Verified real AIP procedures, sectors, runway configs
│       │   │   └── LTFM.yaml                         # Verified real AIP procedures, sectors, runway configs
│       │   └── fixtures/
│       │       ├── LTBJ_osm_sample.json              # Offline cached OSM/OurAirports snapshot for deterministic builds
│       │       └── LTFM_osm_sample.json              # Offline cached OSM/OurAirports snapshot for deterministic builds
│       └── src/
│           ├── main.rs                               # CLI: fetch / compile / validate
│           ├── lib.rs
│           ├── schema.rs                             # AirportPack v1 structs (serde)
│           ├── osm_graph.rs                          # OurAirports CSV + OSM Overpass → TaxiwayGraph builder
│           ├── compiler.rs                           # Merges geometry + AIP YAML into AirportPack v1
│           └── validator.rs                          # Strict graph connectivity, crossing & waypoint validator
├── assets/
│   └── airports/
│       ├── LTBJ.json                                 # Compiled & validated output (committed)
│       └── LTFM.json                                 # Compiled & validated output (committed)
└── packages/
    └── sim_core/
        ├── pubspec.yaml
        ├── lib/
        │   ├── sim_core.dart                         # Barrel export
        │   ├── models/
        │   │   ├── airport_pack.dart                 # Dart AirportPack v1 JSON parser & immutable models
        │   │   ├── aircraft.dart                     # Aircraft state, VNAV state, flight plan, FlightPhase
        │   │   ├── aircraft_catalog.dart             # 18 ICAO Doc 8643 performance specs + WakeCategory
        │   │   ├── atc_role.dart                     # AtcRole enum, hierarchy, Top-Down seat config
        │   │   ├── weather.dart                      # WeatherState, METAR parser, active runway selector
        │   │   └── coord_alert.dart                  # Quick coordination alert types & events
        │   ├── engine/
        │   │   ├── geo_math.dart                     # Great-circle/local ENU projection, circular angle math
        │   │   ├── physics_engine.dart               # 10 Hz flight kinematics, wind vector, ILS, VNAV autopilot
        │   │   ├── taxi_router.dart                  # A* taxiway pathfinder, wingspan filter, crossing stops
        │   │   ├── ownership_manager.dart            # Top-Down resolver, Handoff (accept/reject/overdue), temp crossing
        │   │   ├── clearance_grammar.dart            # twrctrl.com-style progressive token builder + ICAO phraseology
        │   │   ├── clearance_executor.dart           # Applies validated ClearanceCommand to Aircraft + pilot readback
        │   │   ├── safety_monitor.dart               # STCA (3NM/5NM/1000ft), Wake matrix, Runway Incursion, Go-Around
        │   │   ├── traffic_spawner.dart              # Configurable arrivals, departures, overflights generator
        │   │   ├── shift_scorer.dart                 # Safety score, XP, ATC Career Ranks (OBS→C3), Checkride rules
        │   │   └── simulation_engine.dart            # Main 10 Hz SimulationEngine orchestrating all subsystems
        │   └── ai/
        │       ├── ai_controller.dart                # Base interface emitting identical commands to humans
        │       ├── ai_ground.dart                    # AI GND (DEL+GND, temp crossing handoffs, gate assignment)
        │       ├── ai_tower.dart                     # AI TWR (crossings, wake takeoff spacing, landing/go-around)
        │       ├── ai_app_dep.dart                   # AI APP/DEP (SID VNAV, STAR sequencing, ILS vectoring)
        │       └── ai_center.dart                    # AI CTR (STAR descent handoffs, cruise climbs, overflights)
        └── test/
            ├── airport_pack_and_weather_test.dart
            ├── aircraft_catalog_test.dart
            ├── physics_and_vnav_test.dart
            ├── taxi_router_test.dart
            ├── ownership_and_handoff_test.dart
            ├── clearance_builder_test.dart
            ├── safety_monitor_test.dart
            ├── ai_controllers_test.dart
            └── simulation_integration_test.dart
```

---

### Task 1: Workspace Bootstrap, Rust Cargo Workspace & `sim_core` Dart Package Scaffold

**Files:**
- Create: `.gitignore`
- Create: `Cargo.toml`
- Create: `tools/airport_pipeline/Cargo.toml`
- Create: `tools/airport_pipeline/src/lib.rs`
- Create: `tools/airport_pipeline/src/main.rs`
- Create: `packages/sim_core/pubspec.yaml`
- Create: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/smoke_test.dart`

**Interfaces:**
- Consumes: None (repo bootstrap).
- Produces: Working Rust workspace (`cargo test`) and pure-Dart `sim_core` package (`dart test`) with Git initialized.

- [ ] **Step 1: Verify local toolchains (`git`, `cargo`/`rustc`, `dart`/`flutter`)**

Run: `git --version; cargo --version; dart --version`
Expected: All three commands print version numbers. If `cargo` is missing, install via `winget install Rustlang.Rustup` (or `rustup-init.exe`) and reopen shell; if `dart` is missing, install Flutter SDK (includes Dart) via `winget install Google.Flutter` or official archive and add `flutter/bin` to `PATH`.

- [ ] **Step 2: Initialize Git repo and create `.gitignore`**

Initialize git (`git init`) if `.git` does not exist. Create `.gitignore` ignoring `/target/`, `**/.dart_tool/`, `**/build/`, `**/.pub-cache/`, `*.iml`, `.DS_Store`.

- [ ] **Step 3: Create Rust workspace `Cargo.toml` and `tools/airport_pipeline` crate**

Create root `Cargo.toml` (`[workspace] members = ["tools/airport_pipeline"]`, `resolver = "2"`).
Create `tools/airport_pipeline/Cargo.toml` with dependencies: `serde = { version = "1", features = ["derive"] }`, `serde_json = "1"`, `serde_yaml = "0.9"`, `csv = "1"`, `clap = { version = "4", features = ["derive"] }`, `thiserror = "2"`, `reqwest = { version = "0.12", features = ["blocking", "json"] }`.
Add minimal `src/lib.rs` (with a `#[test] fn workspace_smoke_test()`) and `src/main.rs`.

- [ ] **Step 4: Create `packages/sim_core` Dart package & smoke test**

Create `packages/sim_core/pubspec.yaml` (`name: sim_core`, `environment: sdk: ^3.5.0`, `dependencies: { collection: ^1.18.0, meta: ^1.15.0 }`, `dev_dependencies: { test: ^1.25.0, lints: ^4.0.0 }`), empty barrel `lib/sim_core.dart`, and `test/smoke_test.dart`:

```dart
import 'package:test/test.dart';

void main() {
  test('sim_core package boots cleanly', () {
    expect(1 + 1, equals(2));
  });
}
```

- [ ] **Step 5: Run both Rust and Dart verification commands**

Run: `cargo test --workspace`
Expected: PASS (`1 passed; 0 failed`)

Run: `cd packages/sim_core && dart pub get && dart test`
Expected: PASS (`All tests passed!`)

- [ ] **Step 6: Commit**

```bash
git add .gitignore Cargo.toml tools/airport_pipeline packages/sim_core
git commit -m "chore: bootstrap Rust workspace and pure Dart sim_core package"
```

---

### Task 2: Rust `airport_pipeline` — `AirportPack v1` Schema, OSM/OurAirports Graph Builder & Strict Validator

**Files:**
- Create: `tools/airport_pipeline/src/schema.rs`
- Create: `tools/airport_pipeline/src/osm_graph.rs`
- Create: `tools/airport_pipeline/src/validator.rs`
- Create: `tools/airport_pipeline/src/compiler.rs`
- Modify: `tools/airport_pipeline/src/lib.rs`
- Modify: `tools/airport_pipeline/src/main.rs`
- Test: `tools/airport_pipeline/tests/validator_test.rs`

**Interfaces:**
- Consumes: Task 1 Rust workspace.
- Produces:
  - `AirportPack` JSON schema v1 (`schema_version: 1`, `icao`, `iata`, `name`, `tier`, `lat`, `lon`, `elevation_ft`, `mag_var_deg`, `transition_alt_ft`, `frequencies`, `runways`, `runway_configs`, `taxiway_graph`, `waypoints`, `sids`, `stars`, `holds`, `airways`, `sectors`).
  - `pub fn build_taxiway_graph(osm_json: &str, runways: &[Runway]) -> Result<TaxiwayGraph, PipelineError>`
  - `pub fn compile_airport(raw_geometry: RawGeometry, aip_yaml: &str) -> Result<AirportPack, PipelineError>`
  - `pub fn validate_airport_pack(pack: &AirportPack) -> Result<(), Vec<ValidationError>>`
  - CLI: `cargo run -p airport_pipeline -- compile --geometry <path> --aip <path> --out <path>` and `-- validate --pack <path>`.

- [ ] **Step 1: Write failing validator & graph builder tests (including Review Focus #5)**

Create `tools/airport_pipeline/tests/validator_test.rs` covering:
1. `test_rejects_unreachable_gate_to_runway_hold_short`: Gate `G1` is disconnected from runway `34` holding point → `validate_airport_pack` returns `Err` containing `ValidationError::UnreachableGate { gate_id: "G1", .. }`.
2. `test_rejects_unknown_waypoint_in_sid_or_star`: A SID leg references `"NOFIX"` not present in `pack.waypoints` → returns `Err` containing `ValidationError::UnknownWaypoint("NOFIX")`.
3. `test_rejects_active_runway_crossing_without_hold_short_node`: A taxiway edge flagged `crosses_runway: Some("35L")` whose entry node lacks `NodeKind::RunwayCrossingHoldShort` → returns `Err` containing `ValidationError::MissingCrossingHoldShort`.
4. `test_osm_graph_builder_tags_runway_crossing_edges`: Given an OSM sample with taxiway `"A"` intersecting runway `"35L"` centerline, `build_taxiway_graph` creates hold-short nodes on both sides of the runway and marks the crossing edge with `crosses_runway: Some("35L")`.
5. `test_valid_minimal_airport_pack_compiles_and_passes_validation`: Minimal single-runway airport compiles cleanly and round-trips through `serde_json`.

- [ ] **Step 2: Run tests to verify they fail**

Run: `cargo test -p airport_pipeline --test validator_test`
Expected: FAIL (modules/functions not defined).

- [ ] **Step 3: Implement `schema.rs`, `osm_graph.rs`, `validator.rs`, `compiler.rs`, and CLI `main.rs`**

- `schema.rs`: Define all `AirportPack v1` structs with `#[serde(rename_all = "camelCase")]` so JSON maps cleanly to Dart:
  - `AltitudeConstraint` enum: `At(i32)`, `AtOrAbove(i32)`, `AtOrBelow(i32)`, `Between { min_ft: i32, max_ft: i32 }`.
  - `ProcedureLeg`: `waypoint_id: String`, `altitude: Option<AltitudeConstraint>`, `max_speed_kt: Option<u16>`.
  - `TaxiNode`: `id`, `lat`, `lon`, `kind` (`Taxiway`, `Gate`, `Pushback`, `HoldShort`, `RunwayCrossingHoldShort`, `RunwayEntry`, `RunwayExit`), `runway_ref: Option<String>`, `gate_name: Option<String>`, `max_wake: Option<WakeCategory>`.
  - `TaxiEdge`: `from`, `to`, `taxiway_name`, `length_m`, `max_wake`, `crosses_runway: Option<String>`, `bidirectional: bool`.
  - `RunwayConfig`: `id` (e.g. `"NORTH_OPS"`), `wind_min_deg`, `wind_max_deg`, `arrival_runways: Vec<String>`, `departure_runways: Vec<String>`.
- `osm_graph.rs`: Parse Overpass JSON (`nodes` + `ways` with `aeroway=taxiway|parking_position|holding_position`) and detect geometric intersections with runway rectangles to insert `RunwayCrossingHoldShort` nodes automatically.
- `validator.rs`: Run BFS/DFS from every `Gate` to every departure runway `HoldShort` (and from every arrival `RunwayExit` to at least one `Gate`), check every SID/STAR/Hold/Airway waypoint ID exists, check every `crosses_runway` edge is flanked by `RunwayCrossingHoldShort` nodes, and check no trademarked manufacturer strings exist.
- `compiler.rs` & `main.rs`: Wire `clap` subcommands `fetch-osm`, `compile`, and `validate`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `cargo test -p airport_pipeline`
Expected: PASS (all 5 integration tests + unit tests pass).

- [ ] **Step 5: Commit**

```bash
git add tools/airport_pipeline
git commit -m "feat(pipeline): implement Rust AirportPack v1 schema, OSM graph builder, and strict validator"
```

---

### Task 3: Curated `LTBJ` & `LTFM` Data Packs + Dart `AirportPack` Loader & METAR Runway Selector

**Files:**
- Create: `tools/airport_pipeline/data/aip/LTBJ.yaml`
- Create: `tools/airport_pipeline/data/aip/LTFM.yaml`
- Create: `tools/airport_pipeline/data/fixtures/LTBJ_osm_sample.json`
- Create: `tools/airport_pipeline/data/fixtures/LTFM_osm_sample.json`
- Create: `assets/airports/LTBJ.json` (compiled output)
- Create: `assets/airports/LTFM.json` (compiled output)
- Create: `packages/sim_core/lib/models/airport_pack.dart`
- Create: `packages/sim_core/lib/models/weather.dart`
- Create: `packages/sim_core/lib/engine/geo_math.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/airport_pack_and_weather_test.dart`

**Interfaces:**
- Consumes: Task 2 `airport_pipeline` CLI & `AirportPack v1` JSON schema.
- Produces:
  - Verified `assets/airports/LTBJ.json` (Free simple starter: RWY `16R/34L`, clean taxiways `A`, `B`, `C`, gates `G1–G12`, real İzmir waypoints/SIDs/STARs/ILS/TMA/FIR) and `assets/airports/LTFM.json` (Pro mega-hub: parallel runways `34L/16R`, `34R/16L`, `35L/17R`, `35R/17L`, named taxiways with explicit active runway crossings, gates across concourses, real Istanbul SIDs/STARs with VNAV constraints, ILS, TMA/FIR).
  - Dart `AirportPack.fromJson(Map<String, dynamic> json)`
  - Dart `WeatherState.fromMetarString(String rawMetar, {required WeatherSource source})` and `WeatherState.selectRunwayConfig(AirportPack pack)`
  - Dart `GeoMath` (`shortestAngleDeltaDeg(double from, double to)`, `normalizeHeading(double deg)`, `latLonToNm(LatLon origin, LatLon target)`, `distanceNm(LatLon a, LatLon b)`, `bearingDeg(LatLon from, LatLon to)`, `headwindComponentKt(double runwayHdg, double windDir, double windSpd)`).

- [ ] **Step 1: Author AIP YAML & geometry fixtures for `LTBJ` and `LTFM`, and compile them with Rust CLI**

Author realistic verified AIP YAML files (`LTBJ.yaml`, `LTFM.yaml`) containing real coordinates, magnetic variation (`+6°E`), transition altitude (`10,000 ft`), frequencies (`GND`, `TWR`, `APP`, `CTR`), runways (with ILS courses/glideslopes), `RunwayConfig` profiles (`NORTH_OPS` / `SOUTH_OPS`), waypoints, VNAV SIDs/STARs (with `At`, `AtOrAbove`, `Between`, `maxSpeedKt`), holding fixes, and concentric sector rings. Compile both:

Run: `cargo run -p airport_pipeline -- compile --geometry tools/airport_pipeline/data/fixtures/LTBJ_osm_sample.json --aip tools/airport_pipeline/data/aip/LTBJ.yaml --out assets/airports/LTBJ.json`
Run: `cargo run -p airport_pipeline -- compile --geometry tools/airport_pipeline/data/fixtures/LTFM_osm_sample.json --aip tools/airport_pipeline/data/aip/LTFM.yaml --out assets/airports/LTFM.json`
Expected: Both exit `0` and pass `validate` with zero errors.

- [ ] **Step 2: Write failing Dart tests for `AirportPack`, `GeoMath`, and METAR Runway Selection (including Review Focus #1)**

Create `packages/sim_core/test/airport_pack_and_weather_test.dart`:
- `loads LTBJ.json and LTFM.json with valid runways, taxiway graphs, and VNAV procedures`
- `LTFM taxiway graph contains active runway crossing edges flanked by crossing hold-short nodes`
- `GeoMath shortestAngleDeltaDeg wraps cleanly across 360/000 (355 -> 005 is +10, 005 -> 355 is -10)` *(Review Focus #1)*
- `headwindComponentKt handles 350 deg wind on runway 010 deg as positive headwind (~18.8 kt for 20 kt wind)` *(Review Focus #1)*
- `parses live METAR string (LTFM 021220Z 35012G20KT 9999 SCT030 18/10 Q1015) and auto-selects NORTH_OPS`
- `flags lowVisibilityProcedures when visibility < 1500m or ceiling < 200ft`

- [ ] **Step 3: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/airport_pack_and_weather_test.dart`
Expected: FAIL (files not created).

- [ ] **Step 4: Implement `geo_math.dart`, `airport_pack.dart`, and `weather.dart`**

Implement flat-earth local tangent NM projection (`1° lat = 60.0 NM`, `lon` scaled by `cos(originLat)`), circular heading wrap math, full `AirportPack` JSON deserialization matching `schema.rs`, and regex-based METAR parser + headwind runway config selector.

- [ ] **Step 5: Run tests to verify they pass**

Run: `cd packages/sim_core && dart test test/airport_pack_and_weather_test.dart`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
git add tools/airport_pipeline/data assets/airports packages/sim_core
git commit -m "feat(airports): compile validated LTBJ and LTFM packs and implement Dart loader + METAR weather"
```

---

### Task 4: Aircraft Performance Catalog (ICAO Doc 8643) & Core Simulation Models

**Files:**
- Create: `packages/sim_core/lib/models/atc_role.dart`
- Create: `packages/sim_core/lib/models/aircraft_catalog.dart`
- Create: `packages/sim_core/lib/models/aircraft.dart`
- Create: `packages/sim_core/lib/models/coord_alert.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/aircraft_catalog_test.dart`

**Interfaces:**
- Consumes: Task 3 (`LatLon`, `AirportPack`).
- Produces:
  - `enum AtcRole { gnd, twr, appDep, ctr }` with `int get rank` (`gnd=0, twr=1, appDep=2, ctr=3`) and `AtcRole? nextOutward` / `AtcRole? nextInward`.
  - `enum WakeCategory { light, medium, heavy, superHeavy }` (`L`, `M`, `H`, `J`).
  - `enum SilhouetteClass { lightProp, regionalTurboprop, narrowbody, widebody, superDoubleDeck }`.
  - `AircraftCatalog.byIcao(String code)` returning `AircraftTypeSpec` for 18 ICAO types (`C172`, `BE20`, `C56X`, `AT76`, `DH8D`, `E190`, `A319`, `A320`, `A321`, `B738`, `B38M`, `B763`, `A333`, `B789`, `A359`, `B77W`, `B748`, `A388`) with climb/descent fpm, vref, cruise IAS/Mach, turn rate, takeoff roll, and wingspan class.
  - `enum FlightPhase { parked, ifrCleared, pushingBack, taxiOut, holdingShortCrossing, crossingRunway, holdingShortDeparture, liningUp, takeoffRoll, initialClimb, sidClimb, enroute, starDescent, holdingPattern, vectoring, ilsApproach, finalApproach, landingRoll, vacatingRunway, taxiIn, missedApproach, exited }`.
  - `class Aircraft` (immutable-friendly `copyWith` + `toDeltaJson()` / `toSnapshotJson()`).
  - `enum CoordAlertType { holdDepartures, resumeDepartures, goAroundInbound, expectDelay, crossingRequested }`.

- [ ] **Step 1: Write failing unit tests for catalog, trademark safety, and aircraft serialization**

Create `packages/sim_core/test/aircraft_catalog_test.dart`:
- `contains all 18 ICAO Doc 8643 types spanning L, M, H, J wake categories`
- `contains zero trademarked manufacturer strings (Boeing, Airbus, Embraer, Cessna) in any catalog display field`
- `A388 has WakeCategory.superHeavy and SilhouetteClass.superDoubleDeck; B738 has WakeCategory.medium and SilhouetteClass.narrowbody`
- `AtcRole hierarchy strictly orders ctr > appDep > twr > gnd`
- `Aircraft toDeltaJson round-trips essential kinematic and ownership fields`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/aircraft_catalog_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `atc_role.dart`, `aircraft_catalog.dart`, `aircraft.dart`, and `coord_alert.dart`**

Include realistic ICAO performance numbers per type and clean `VnavProfile` / `ClearanceTarget` fields on `Aircraft`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/aircraft_catalog_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): add 18-type ICAO Doc 8643 aircraft catalog and core simulation models"
```

---

### Task 5: Deterministic 10 Hz Flight Physics, Wind Vector & Full VNAV Autopilot

**Files:**
- Create: `packages/sim_core/lib/engine/physics_engine.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/physics_and_vnav_test.dart`

**Interfaces:**
- Consumes: Task 3 (`GeoMath`, `AirportPack`, `WeatherState`), Task 4 (`Aircraft`, `AircraftTypeSpec`).
- Produces:
  - `class PhysicsEngine`
  - `Aircraft stepAirborne(Aircraft ac, AirportPack pack, WeatherState weather, double dtSec)`
  - `Aircraft stepRunwayRoll(Aircraft ac, AirportPack pack, WeatherState weather, double dtSec)`
  - `bool canCaptureIls(Aircraft ac, Runway rwy)` (requires intercept angle ≤ `30°`, within localizer capture band, and at or below glideslope).

- [ ] **Step 1: Write failing tests for 10 Hz physics, wind drift, ILS capture & Full VNAV (including Review Focus #1 & #3)**

Create `packages/sim_core/test/physics_and_vnav_test.dart`:
- `turns clockwise across 360 boundary from 355 to 005 at standard 3 deg/s rate` *(Review Focus #1)*
- `headwind reduces ground speed relative to TAS while tailwind increases it`
- `VNAV DESCEND VIA STAR respects consecutive BETWEEN 8000..11000 then AT 6000 and MAX 220 KT constraints` *(Review Focus #3)*
- `explicit ATC DESCEND 9000 cleanly overrides VNAV altitude without reverting to STAR target` *(Review Focus #3)*
- `VNAV CLIMB VIA SID respects AT_OR_BELOW 6000 then climbs to cleared altitude after passing fix`
- `ILS capture succeeds at 25 deg intercept below glideslope and rejects 45 deg intercept`
- `takeoff roll accelerates to Vr, rotates cleanly into initialClimb, and climbs along runway heading`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/physics_and_vnav_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `physics_engine.dart`**

Implement fixed-step (`dtSec = 0.1`) turn rate limiting, TAS approximation (`IAS * (1 + 0.02 * altFt / 1000)`), wind vector addition for ground track/speed, waypoint sequencing with fly-by turn anticipation, VNAV top-of-descent / step-climb calculation (`distanceToFixNm * 300 ft/NM` target slope clamped by aircraft descent rate), explicit altitude/speed override flags (`vnavAltActive`, `vnavSpeedActive`), holding pattern racetrack geometry, and ILS localizer/3° glideslope tracking.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/physics_and_vnav_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): implement 10Hz flight physics, wind vectors, ILS capture, and Full VNAV autopilot"
```

---

### Task 6: Taxiway Graph A* Pathfinder, Pushback & Active Runway Crossing Stop-Short Engine

**Files:**
- Create: `packages/sim_core/lib/engine/taxi_router.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/taxi_router_test.dart`

**Interfaces:**
- Consumes: Task 3 (`AirportPack`, `TaxiwayGraph`, `GeoMath`), Task 4 (`Aircraft`, `WakeCategory`).
- Produces:
  - `class TaxiRouter`
  - `TaxiRoute? findRoute(TaxiwayGraph graph, String fromNodeId, String toNodeId, {required WakeCategory wake, List<String> viaTaxiways = const []})`
  - `Aircraft stepGroundMovement(Aircraft ac, List<Aircraft> otherAircraft, AirportPack pack, Set<String> activeRunways, double dtSec)`
  - `String? findAvailableGate(AirportPack pack, WakeCategory wake, Set<String> occupiedGateIds)`

- [ ] **Step 1: Write failing tests for A* taxi routing, wake limits, queueing & active runway crossing stops (including Review Focus #2)**

Create `packages/sim_core/test/taxi_router_test.dart`:
- `finds shortest valid taxi route on LTBJ from gate to active runway holding point`
- `blocks A388 Super from using Medium-only taxiway edges and gates`
- `automatically stops aircraft at RunwayCrossingHoldShort node when taxi route crosses an active runway on LTFM and sets phase to holdingShortCrossing` *(Review Focus #2)*
- `resumes crossing across active runway only after crossingClearanceRunway matches and clears back to taxiOut after vacating`
- `trailing taxiing aircraft slows and holds safe nose-to-tail spacing behind leading aircraft`
- `pushback transitions parked aircraft onto apron node with requested cardinal facing direction`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/taxi_router_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `taxi_router.dart`**

Implement weighted A* over `TaxiwayGraph` (respecting `maxWake` and `bidirectional`), pushback reverse kinematic arc to `Pushback` node with cardinal heading, cornering speed reduction (`15 kt` straight, `7 kt` turns), ground spacing check (`~80–120m` depending on wake category), and strict automatic hold at any `RunwayCrossingHoldShort` bordering a runway in `activeRunways` unless `ac.clearedToCrossRunway == edge.crossesRunway`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/taxi_router_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): add A* taxiway router, pushback physics, and active runway crossing hold-short logic"
```

---

### Task 7: IVAO/VATSIM Top-Down Ownership Engine, Handoffs (Accept/Reject/Overdue) & Quick Coordination

**Files:**
- Create: `packages/sim_core/lib/engine/ownership_manager.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/ownership_and_handoff_test.dart`

**Interfaces:**
- Consumes: Task 4 (`AtcRole`, `Aircraft`, `CoordAlertType`).
- Produces:
  - `sealed class ControllerAction` with concrete subtypes `IssueClearanceAction`, `InitiateHandoffAction`, `AcceptHandoffAction`, `RejectHandoffAction`, `SendCoordAlertAction` (shared by humans, AI, and `SimulationEngine`).
  - `sealed class ResolvedController` (`HumanController(String playerId)` | `AiController(AtcRole ring)`).
  - `class SeatAssignment` (`Map<AtcRole, String?> humanPlayerByRole`, `Set<AtcRole> aiDelegatedVacantRoles`)
  - `class RoleCoverageResolver`:
    - `ResolvedController resolveController(AtcRole ring, SeatAssignment seats)` → returns `HumanController(playerId)` via IVAO/VATSIM Top-Down (`CTR > APP/DEP > TWR > GND`) OR `AiController(ring)` if no higher human exists or lower ring is toggled to AI.
    - `Set<AtcRole> coveredRingsForPlayer(String playerId, SeatAssignment seats)`
    - `bool canPlayerControlAircraft(String playerId, Aircraft ac, SeatAssignment seats)`
  - `enum HandoffRejectReason { tooHigh, notEstablished, holdSpacing, runwayBusy }`
  - `class HandoffManager`:
    - `HandoffResult initiateHandoff(Aircraft ac, AtcRole targetRole, String? senderPlayerId, SeatAssignment seats)` (supports both normal progression and temporary `GND → TWR → GND` crossing handoff!)
    - `HandoffResult acceptHandoff(Aircraft ac, String? receiverPlayerId, SeatAssignment seats)`
    - `HandoffResult rejectHandoff(Aircraft ac, HandoffRejectReason reason, String? receiverPlayerId, SeatAssignment seats)`
    - `List<OverdueHandoffEvent> checkOverdueHandoffs(List<Aircraft> aircraft, AirportPack pack, double simTimeSec)`
  - `class CoordAlertBus` (`sendAlert`, `activeDeparturesHeld`, `recentAlerts`).

- [ ] **Step 1: Write failing tests for Top-Down coverage, handoff accept/reject/overdue & temp crossings (including Review Focus #4)**

Create `packages/sim_core/test/ownership_and_handoff_test.dart`:
- `2-player Top-Down (TWR + CTR human, GND + APP vacant): TWR covers {gnd, twr} and CTR covers {appDep, ctr}` *(Review Focus #4)*
- `toggling vacant GND to AI while TWR is human delegates GND to AI without stranding aircraft` *(Review Focus #4)*
- `solo player on TWR covers {gnd, twr} top-down while APP/DEP and CTR resolve to AI`
- `temporary active runway crossing handoff transfers GND -> TWR and cleanly permits return TWR -> GND`
- `rejectHandoff returns ownership to sender with reason tag and clears handoffPending`
- `overdue handoff retains ownership on sender (no silent teleport) and emits OverdueHandoffEvent when aircraft penetrates > 3 NM into TMA or > 10 NM into FIR`
- `CoordAlertBus sets departuresHeld=true on HOLD_DEPARTURES and clears on RESUME_DEPARTURES`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/ownership_and_handoff_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `ownership_manager.dart`**

Implement deterministic Top-Down upward scan (`for ring upwards to ctr: if human assigned, return human unless ring is explicitly in aiDelegatedVacantRoles`), handoff state transitions, return-to-ground crossing handoff tracking (`isTemporaryCrossingHandoff`), overdue boundary distance checks, and coordination state flags.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/ownership_and_handoff_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): implement IVAO/VATSIM Top-Down resolver, handoff accept/reject/overdue, and coord bus"
```

---

### Task 8: `twrctrl.com`-Style Progressive Clearance Builder Grammar & Command Executor

**Files:**
- Create: `packages/sim_core/lib/engine/clearance_grammar.dart`
- Create: `packages/sim_core/lib/engine/clearance_executor.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/clearance_builder_test.dart`

**Interfaces:**
- Consumes: Task 3 (`AirportPack`, `WeatherState`), Task 4 (`Aircraft`, `AtcRole`, `FlightPhase`), Task 6 (`TaxiRouter`), Task 7 (`RoleCoverageResolver`).
- Produces:
  - `class ClearanceToken` (`id`, `label`, `kind`, `value`, `mapSelectableKind` for map-tap assist).
  - `class ClearanceGrammar`:
    - `List<ClearanceToken> nextTokens(Aircraft ac, AtcRole activeRole, List<ClearanceToken> selectedSoFar, AirportPack pack, WeatherState weather)`
    - `bool isSubmittable(List<ClearanceToken> selectedSoFar)`
    - `String formatPhraseology(Aircraft ac, List<ClearanceToken> tokens, WeatherState weather)`
    - `ClearanceCommand? compileCommand(Aircraft ac, List<ClearanceToken> tokens)`
  - `class ClearanceExecutor`:
    - `ExecutionResult execute(Aircraft ac, ClearanceCommand cmd, AirportPack pack, WeatherState weather)` → returns updated `Aircraft` + authentic pilot readback text (`String readback`).

- [ ] **Step 1: Write failing tests for state-aware progressive tokens, ICAO phraseology & execution across all 4 roles**

Create `packages/sim_core/test/clearance_builder_test.dart`:
- `parked aircraft on GND offers IFR_CLEARANCE only; selecting it offers active departure runways then valid SIDs then initial climb`
- `ifrCleared aircraft on GND offers PUSHBACK_APPROVED -> cardinal facing options (N/S/E/W)`
- `holdingShortCrossing aircraft on TWR offers CROSS_RWY for that specific runway (never takeoff)`
- `holdingShortDeparture aircraft on TWR offers LINE_UP_AND_WAIT and CLEARED_TAKEOFF; phraseology includes live METAR wind`
- `airborne arrival on APP/DEP supports chaining TURN_HDG + DESCEND_ALT + SPEED or single DESCEND_VIA_STAR or CLEARED_ILS`
- `formatPhraseology produces authentic ICAO string and ClearanceExecutor updates Aircraft targets + returns realistic pilot readback`
- `rejects illegal command for wrong role or phase (e.g. GND attempting CLEARED_TAKEOFF)`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/clearance_builder_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `clearance_grammar.dart` and `clearance_executor.dart`**

Implement the exact finite-state token grammar per `(AtcRole, FlightPhase)` with `mapSelectableKind` metadata (`taxiway`, `gate`, `runway`, `waypoint`) so Phase 2 UI can wire map-tap token assist directly to the grammar without duplicating logic.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/clearance_builder_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): implement progressive state-aware clearance builder grammar and executor"
```

---

### Task 9: Safety Monitor — STCA Separation, ICAO Wake Turbulence Matrix, Runway Incursion & Auto Go-Around

**Files:**
- Create: `packages/sim_core/lib/engine/safety_monitor.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/safety_monitor_test.dart`

**Interfaces:**
- Consumes: Task 3 (`AirportPack`, `GeoMath`), Task 4 (`Aircraft`, `WakeCategory`).
- Produces:
  - `enum ViolationType { stcaSeparation, wakeTurbulence, runwayIncursion, overdueHandoff, missedApproachUnsafe }`
  - `class SafetyReport` (`List<SafetyIncident> newIncidents`, `Set<String> stcaFlashingAircraftIds`, `List<String> autoGoAroundAircraftIds`)
  - `class SafetyMonitor`:
    - `double requiredFinalWakeNm(WakeCategory leader, WakeCategory follower)` (ICAO matrix: `J→H: 6`, `J→M: 7`, `J→L: 8`; `H→H: 4`, `H→M: 5`, `H→L: 6`; `M→L: 5`; else `3.0`)
    - `double requiredDepartureWakeSec(WakeCategory leader, WakeCategory follower)` (`J→H/M/L: 120/180/180s`, `H→M/L: 120s`, else `60s`)
    - `SafetyReport evaluate(List<Aircraft> aircraft, AirportPack pack, Map<String, RunwayOccupancyRecord> lastTakeoffs, double simTimeSec)`

- [ ] **Step 1: Write failing tests for STCA, Wake Matrix, Runway Incursion & Auto Go-Around (including Review Focus #2)**

Create `packages/sim_core/test/safety_monitor_test.dart`:
- `triggers STCA in TMA when two aircraft are < 3.0 NM laterally AND < 1000 ft vertically, and stays clear at 1000 ft vertical separation`
- `triggers STCA in CTR when two aircraft are < 5.0 NM laterally AND < 1000 ft vertically`
- `enforces ICAO wake matrix (A388 Super followed by B738 Medium on final at 5.5 NM triggers wakeTurbulence violation; at 7.2 NM is safe)`
- `triggers runwayIncursion when an aircraft enters an active runway while another aircraft is rolling for takeoff or on short final (< 1.5 NM)` *(Review Focus #2)*
- `triggers autoGoAround when landing aircraft reaches 500 ft AGL without landing clearance or while runway is occupied`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/safety_monitor_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `safety_monitor.dart`**

Implement pairwise separation checks (including 60-second linear velocity vector projection for predictive STCA), exact ICAO wake distance/time lookup tables, runway polygon occupancy checks, and decision-altitude auto go-around trigger.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/safety_monitor_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): implement STCA, ICAO wake turbulence matrix, runway incursion, and auto go-around monitor"
```

---

### Task 10: Autonomous AI Controllers (All 4 Rings) & Traffic Spawner

**Files:**
- Create: `packages/sim_core/lib/ai/ai_controller.dart`
- Create: `packages/sim_core/lib/ai/ai_ground.dart`
- Create: `packages/sim_core/lib/ai/ai_tower.dart`
- Create: `packages/sim_core/lib/ai/ai_app_dep.dart`
- Create: `packages/sim_core/lib/ai/ai_center.dart`
- Create: `packages/sim_core/lib/engine/traffic_spawner.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/ai_controllers_test.dart`

**Interfaces:**
- Consumes: Tasks 3–9 (`AirportPack`, `TaxiRouter`, `OwnershipManager`, `ClearanceGrammar`, `ClearanceExecutor`, `SafetyMonitor`).
- Produces:
  - `abstract class AiRoleController`: `List<ControllerAction> decide(SimulationSnapshot state, double simTimeSec)` — emits the exact same `IssueClearanceAction`, `InitiateHandoffAction`, `AcceptHandoffAction`, `RejectHandoffAction`, and `SendCoordAlertAction` types used by humans.
  - `AiGroundController`, `AiTowerController`, `AiAppDepController`, `AiCenterController`.
  - `enum TrafficDensity { low, medium, high, rushHour }`
  - `class TrafficSpawner`: spawns realistic departures (at free compatible gates), arrivals (at FIR entry fixes), and overflights using fictional callsigns (`BOS`, `EUR`, `ANA`, `GLF`, `ATL`, `MED`).

- [ ] **Step 1: Write failing tests for all 4 AI controllers, crossing coordination, unsafe-final rejection & disconnect fallback (including Review Focus #4)**

Create `packages/sim_core/test/ai_controllers_test.dart`:
- `AI GND issues IFR clearance, pushback, taxi route, stops short at LTFM active runway crossing, and initiates temp handoff to TWR`
- `AI TWR accepts temp crossing handoff when runway is clear, issues CROSS_RWY, and hands aircraft back to GND after vacating`
- `AI TWR pauses takeoff releases while CoordAlertType.holdDepartures is active`
- `AI TWR rejects incoming handoff from human APP/DEP if aircraft is 2000 ft too high inside 6 NM`
- `AI APP/DEP vectors/clears STAR arrival onto ILS and hands off to TWR once established`
- `AI CTR descends inbound to STAR entry and separates conflicting overflights vertically by 1000 ft`
- `when human disconnects mid-handoff, AI takes over seat cleanly after grace window and accepts pending handoff` *(Review Focus #4)*

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/ai_controllers_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement all 4 AI controllers and `traffic_spawner.dart`**

Ensure AI controllers respect realistic 2–4s reaction cadence (deterministic via `simTimeSec`), never mutate `Aircraft` directly (only return `ControllerAction`s routed through the same validator/executor as humans), and enforce wake spacing before takeoff/ILS handoffs.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd packages/sim_core && dart test test/ai_controllers_test.dart`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): implement 4-ring AI controllers and configurable traffic spawner"
```

---

### Task 11: Shift Scoring, ATC Career Ranks (`OBS → C3`), Checkrides & Full `SimulationEngine` Integration

**Files:**
- Create: `packages/sim_core/lib/engine/shift_scorer.dart`
- Create: `packages/sim_core/lib/engine/simulation_engine.dart`
- Modify: `packages/sim_core/lib/sim_core.dart`
- Test: `packages/sim_core/test/simulation_integration_test.dart`

**Interfaces:**
- Consumes: Tasks 3–10 (all `sim_core` subsystems).
- Produces:
  - `enum AtcRank { obs, s1, s2, s3, c1, c3 }`
  - `enum SessionMode { realisticShift, strictExam }`
  - `class ShiftSummary` (`safetyScore`, `aircraftHandled`, `avgDelaySec`, `incidents`, `xpEarned`, `checkridePassed`, `nextEligibleRank`).
  - `class ShiftScorer` (`computeSummary`, `evaluateRankPromotion`).
  - `class SimulationEngine`:
    - Constructor: `SimulationEngine({required AirportPack airport, required WeatherState initialWeather, required SeatAssignment seats, required SessionMode mode, required TrafficDensity density, String? runwayConfigOverride, int randomSeed = 42})`
    - `void tick()` (advances exactly `0.1s`)
    - `ActionResult applyPlayerAction(String playerId, ControllerAction action)`
    - `void updateLiveWeather(WeatherState newWeather)` *(updates wind/QNH/visibility live while keeping active runway configuration locked per spec!)*
    - `SimulationSnapshot exportSnapshot()` & `SimulationDelta exportDelta()`
    - `ShiftSummary finishShift()`.

- [ ] **Step 1: Write failing end-to-end integration tests for `LTBJ` and `LTFM` + Rank/Checkride scoring**

Create `packages/sim_core/test/simulation_integration_test.dart`:
- `runs 30 simulated minutes (18,000 ticks) on LTBJ with 4 AI controllers: completes both full Departure (gate -> exit) and full Arrival (entry -> gate) lifecycles with safetyScore >= 90 and zero runway incursions`
- `runs 30 simulated minutes on LTFM with active runway crossings: executes at least one temporary GND -> TWR -> GND runway crossing with zero runway incursions`
- `updateLiveWeather mid-session updates QNH and wind vectors while keeping activeRunwayConfig locked`
- `strictExam checkride fails immediately when critical violation limit is exceeded and passes cleanly with zero violations for S2 promotion`
- `SimulationEngine is strictly deterministic: two engines with identical seed and inputs produce identical snapshots after 3,000 ticks`

- [ ] **Step 2: Run test to verify it fails**

Run: `cd packages/sim_core && dart test test/simulation_integration_test.dart`
Expected: FAIL.

- [ ] **Step 3: Implement `shift_scorer.dart` and `simulation_engine.dart`**

Wire all subsystems cleanly in fixed-order tick loop (`spawner → AI decisions → ground/airborne physics → safety monitor → overdue handoff check → event queue → strictExam termination check`) and implement deterministic seeded RNG (`math.Random(randomSeed)`).

- [ ] **Step 4: Run complete test suites across both Rust and Dart**

Run: `cargo test --workspace`
Expected: PASS (0 failures).

Run: `cd packages/sim_core && dart analyze && dart test`
Expected: PASS (0 analyzer issues, all unit & integration tests pass).

- [ ] **Step 5: Commit**

```bash
git add packages/sim_core
git commit -m "feat(sim-core): add ATC Career Rank scorer and full deterministic SimulationEngine with LTBJ/LTFM integration tests"
```
