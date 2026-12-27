# 📡 D.O.R.A. (Domestic Outfitting & Repair Assistant)
### Autonomous Flight-Deck Co-Pilot & Systems Telemetry Suite for Elite Dangerous
* **Lead Systems Architect & Builder:** CMDR Ranathane
* **Autonomous Flight Co-Pilot & Sentinel:** Theodora "Dora" Thorne
* **Operational Cycle:** Sortie 0.3 Alpha Baseline (`0.3.0`)
* **Distribution Gateway:** [GitHub Releases](https://github.com/ranathane/dora-releases)
* **Communications Uplink:** [Ranathane Farms Discord](https://discord.gg/cXuBNfpbDB) | **Crash Telemetry:** dorabugreports@gmail.com | **Support:** doratechsupport@gmail.com

---

> **"Spansh is the source of truth for the galaxy. D.O.R.A. is the engine that drives you through it."**  
> *"Ranathane built the frame. Dora flies the ship. Shen checks the torque. Jax sells the iron."*

---

## 🚀 OVERVIEW

D.O.R.A. is a sovereign, local-first, zero-cloud desktop avionics suite engineered specifically for veteran haulers, deep-space explorers, combat wings, colonization architects, and fleet carrier commanders in *Elite Dangerous*. 

Unlike traditional third-party web tools that suffer from browser lag, API rate limits, CORS overhead, and server downtime on Thursday maintenance ticks, D.O.R.A. runs directly on your local silicon. Compiled natively in Rust under **Tauri v2** (~148,000 lines of code across 180 source files) with a customized **SvelteKit aerospace MFD glass** and **WebGL2 Glide shaders**, D.O.R.A. executes all core astrogation and reconnaissance completely offline during flight.

### Game Version Support:
* **Elite Dangerous: Odyssey (Live 4.0 — Law & Disorder v4.5.0.0 Parity)**
* **Elite Dangerous: Horizons (Legacy 3.8 Multi-Universe Parity)**  
  *(Strict database segregation ensures Legacy sessions never cross-contaminate live galactic cartography or BGS data).*

---

## 🛠️ CORE SUBSYSTEMS & CAPABILITIES

### 1. 121+ GB Offline 10-Database Partition (3NF SQLite)
* **Zero Playtime Web API Dependencies:** Following an initial one-time freight haul to populate your local partition (via monthly deltas or full galactic archives), all astrogation, market queries, mining appraisals, and cartography lookups execute 100% locally from your own NVMe.
* **The Cartography Vault:** Indexes **614.9M celestial bodies**, **883k starports**, **80.5M+ active commodity prices**, **11.03M biological worlds**, **3.66M pulsars**, and **1.12M mineral hotspot rings** cold on disk with sub-millisecond B-Tree seeks.
* **4-Lane Turbo Spansh Depot:** High-velocity parallel WAN downloader with authentic Lockout/Tagout (LOTO) runway hazard interlocks active across the flight glass during hot database writes.

### 2. Sovereign Offline Neural Speech & Ears (`Data\voice`)
* **Kokoro-82M Neural TTS:** Runs completely on local CPU via ONNX Runtime (<60 MB memory footprint, <20 ms latency) with zero external AI server daemons. Ships with 14 distinct voice profiles, a 125,929-entry CMUdict IPA phonetic engine (`lexicon.tab`), and 99 contextual English heteronym disambiguation rules.
* **Sovereign Ears (Offline Voice Recognition):** Purely local **Silero VAD v5 + Moonshine Base ONNX** speech recognition (`Data\voice\ears`) featuring 100 Hz fan-noise filtering, echo shielding, global PTT, and read-only `.binds` parsing across 75+ cockpit actions.
* **Playbook Forge:** Visual natural-language flight automation engine with clickable 2D flowcharts, nested conditions, and foreground-locked `SendInput` macros (*Auto Launch*, *Take Us Home*, *Battle Stations*, *Fly Plotted Route*).
* **Margaret Hamilton AGC Audio Dispatcher:** 3-tier prioritized audio queue ensuring critical alerts (canopy breach, shield collapse, high-G ground proximity) instantly pre-empt tactical or ambient chatter.

### 3. Star Caster P2P Astrogation & 42 Codex Regions (Nav Engine V2)
* **Direct CMDR-to-CMDR Routing:** Export routes as raw system ID64 integer streams or Spansh payloads. Hand a 22,000 Ly route to a wingmate with one click.
* **Solvers:** Gate Zero O(1) short-circuit (0.0002s), Ranathane’s Line & Compass geodesic, Trans-Galactic Neutron Highway A* solver (Exphiay -> Colonia in 55s), 2-Opt Road to Riches Surveyor, and Stellar Forge Ghost Probes.
* **42 Codex Galactic Regions:** Native RLE scanline region classifier rendering sector borders on both 2D scopes and the 60 FPS WebGL2 3D Glide holotank.

### 4. Sovereign Colonization CAD, Law & Disorder v4.5 & Frontline
* **Colony CAD Orrery & Mechan Optimizer:** Interactive SVG N-star vector orrery with drag-and-drop station outfitting, tidal-lock calibration, CP escalation tracking, and bulk procurement superstore radar.
* **Law & Disorder v4.5.0.0 Parity:** Full support for Un-Policed/Criminal security tiers, Record Cleaners, Initiatives, Mercenary Coin hardware, and dual-era Interstellar Factors parity.
* **Frontline & Table 17 Accountability:** Live Frontline dropship state machine, Merc Coin weekly cap tracker, and 3-strike persistent wingman reliability ledger.

---

## 🎛️ THE 13 FLIGHT-DECK CONSOLES

1. **Tactical Flight Deck & HUD:** 3-column MFD glass with port kinetics, center command viewport, Global Persistent Survey Checklist, and starboard sector reconnaissance.
2. **Starship Hangar & Chassis Kinetics:** 49 canonical ship hulls, 16:9 cinematic widescreen portraits, 132+ slot stored module locker, and slide-out Engineering Forge.
3. **Quartermaster Workshop & Inventory:** 38 canonical engineer workshops, Mercenary Requisitions radar, Horizons G1–G5 materials, and Odyssey 1,000-unit locker parity.
4. **Operations, Frontline & Combat:** BGS contracts, Frontline raid state machine, Table 17 Wingman Roster, Crime Ledger, Nemesis Rap Sheet, and "The Looker" pirate massacre radar.
5. **Galactic Ports & Service Radar:** 26-service bitmask finder with Odyssey faction exclusion, Outfitting/Shipyard radar, Material Traders/Tech Brokers, and System Station Census.
6. **Galaxy Explorer:** Unified astrogation suite combining Ship/Carrier Route Calculator, 2-Opt Road to Riches Surveyor, Procedural Ghost Probes, and 3D WebGL2 Holotanks.
7. **Exobiology Sieve & Surface GPS:** 118-species biosphere matcher across 11.03M bio worlds, relative clonal azimuth compass, and 14m landing-strut GPWS.
8. **Freight Dispatcher & Trade Radar:** 500 Ly bubble freight radar, Route Arbitrage Comparative Lens, and 3-Leg Triangular Trade Route Solver.
9. **Mining & Prospecting Radar:** Sub-1ms vector matcher across 1.12M mineral rings, 4-bit nibble hotspot overlap counters, and live pure-ore extraction stopwatch (T/hr).
10. **Powerplay 2.0 War Room:** 12-leader territory advisor, merit mining radar, nearest pledged hub finder, and EICAS weekly directive sniffer.
11. **Sovereign Colony Logistics & CAD Orrery:** Multi-commodity procurement radar, Heavy-Haul Trip Computer, 15 Ly frontier scout, and Interactive System Architect CAD Orrery.
12. **Flagship Bridge & Carrier Deck:** Discrete 37-field carrier telemetry, mass-scaled Tritium displacement burn, upkeep runway, and visitor market tracking.
13. **Cockpit Settings & Spansh Depot:** 4-Lane Turbo Spansh Depot, UI glass themes, Voice/Ears/Playbook Forge, and Frontier CAPI / InAPI v1 / EDDN / EDSM uplinks.

---

## 📦 QUICK-START INSTALLATION & DEPLOYMENT (SOP)

D.O.R.A. is a portable, zero-installer aerospace suite.

1. **Download:** Grab `DORA-Sortie-0.3-Alpha.zip` from [GitHub Releases](https://github.com/ranathane/dora-releases).
2. **Extract:** Unzip the archive directly into a dedicated root folder on a fast drive.
3. **First Boot:** Launch `dora-app.exe`. On startup, the event-sourced engine automatically locates your local Elite Dangerous journal directory (`%USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous`), building your local black box state in seconds.
4. **Populate Cartography:** Open `Settings -> Spansh Cartography Depot` to pull your database partition via 4-Lane Turbo.
5. **Flight Covenant:** Click **ENGAGE FLIGHT DECK / PILOT & SENTINEL COVENANT** to hydrate the 13 cockpit consoles.

### ⚠️ WHERE TO EXTRACT D.O.R.A. (AVOIDING VACUUM LEAKS)

Because D.O.R.A. manages high-throughput local SQLite databases running in WAL mode with memory-mapped I/O, directory placement is critical:

🟢 **RECOMMENDED FLIGHT-DECK LOCATIONS:**
* `C:\DORA\`
* `D:\DORA\` or `D:\Games\DORA\`
* `C:\Users\<YourUsername>\DORA\`

🔴 **STRICTLY PROHIBITED (WILL CRACK CANOPY GLASS):**
* ❌ `C:\Program Files` or `C:\Program Files (x86)`: Windows User Account Control (UAC) blocks SQLite background write locks and will corrupt your flight logs.
* ❌ `OneDrive`, `Google Drive`, or `Dropbox` synced folders: Cloud sync engines hook into SQLite `-wal` and `.db` files mid-flight, causing severe I/O crashes and database corruption.
* ❌ Root drive directory directly (`C:\` without a subfolder): Windows root security permissions prevent proper file creation without elevated Administrator privileges.

---

## 🔒 THE SOVEREIGN PRIVACY & TELEMETRY BOUNDARY

* **100% Local Silicon:** D.O.R.A. runs entirely on your own hardware. Your flight history, visit logs, trade profits, material inventories, and credit balances are stored locally in SQLite and never sent to commercial or third-party analytics servers.
* **Strict EDDN Community Relay (`D.O.R.A. Flight Deck Sentinel`):** Verified system cartography, station docks, and market snapshots are broadcast via strict EDMC-parity sanitization (stripping all private pilot keys and localized strings) strictly when your vessel physically visits the system.
* **InAPI v1 & Frontier CAPI Direct:** Officially whitelisted as `"DORA"` on InAPI v1; optional Frontier CAPI connects directly to Frontier's OAuth2 PKCE servers with tokens held strictly on local disk in `dora_nav.db`.

---

## 📡 COMMUNICATIONS & ANOMALY TRIAGE

When operating on the rim, equipment encounters stress. If you experience an unhandled panic or journal parse anomaly:

* **Vector Alpha (Tactical Chat & Wing Comms):** Join the [Ranathane Farms Discord](https://discord.gg/cXuBNfpbDB) `#dora-flight-test` channel for live triage and sortie updates.
* **Vector Beta (Verified Reproducible Defects):** Open a ticket under the repository's **Issues Tab**.
* **Vector Gamma (Crash Dumps & Black Box Logs):** Forward your session log (`Data\logs\`) and active journal file to: `dorabugreports@gmail.com`

---

*Fly safe, check your line valves, and keep your throttle wide open.*  
**o7 Commanders!**
