# FlightGear LittleNavMap Add-on (Unified Patched Edition) 🚀

This branch (`combined-fixes`) serves as a consolidated reference environment for this FlightGear add-on protocol. It resolves upstream merge conflicts and unites three critical telemetry and data-stream fixes into a single, functional codebase.

If you are looking for isolated implementations to review or merge individually, please refer to the standalone feature branches (`status-fix`, `plane-icao`, and `fuel`).

---

### 🛠️ Summary of Combined Fixes & Cross-Repo Collaboration

Achieving full telemetry tracking in Little Navmap (LNM) requires tight coordination between this XML network protocol emitter and the multi-threaded backend calculation layer inside the [fgconnect](https://github.com/jimishol/fgconnect/tree/combined-fixes) connector repository. This branch unifies the following enhancements:

1. **XML Protocol Typo & Ground Status Sync**
   * *The Problem:* Flight telemetry discrepancies locked the aircraft state to "on the ground," breaking LNM's profiling.
   * *The Fix:* Standardized syntax trees to ensure raw positional flags pass accurately down the pipeline to the connector loop.

2. **ICAO Aircraft Model Alignment**
   * *The Problem:* Mismatched or missing aircraft type designators caused LNM to render generic fallback models instead of the simulated airframe.
   * *The Fix:* Standardized string mapping configurations within the XML payload structure to deliver pristine ICAO companion data.

3. **Universal Fuel & Performance Telemetry (FDM-Independent)**
   * *The Problem:* Legacy fuel protocol mappings targeted FDM-specific property trees (like `/fdm/jsbsim/...`), leaving YASim or custom aircraft completely blind with zero fuel data tracking.
   * *The Fix:* Overhauled the entire generic XML data layer. It replaces global single nodes with a standardized, granular array structure capturing individual data blocks for up to 4 engines and 4 fuel tanks simultaneously. It now explicitly broadcasts individual tank levels (`level-gal_us`), tank selection states (`selected`), engine `running` states, and live fuel density (`density-ppg`) properties.

---

# About

LittleNavMap add-on for FlightGear Flight Simulator. Enables communication with
LittleNavMap software. Provides online information of player's aircraft to the
LittleNavMap (https://albar965.github.io/littlenavmap.html)

# Installation

- extract zip (if downloaded as a zip) to a given location. For example let's
  say we have /myfolder/addons/thisaddon with contents of this addon.
- run flightgear with --addon directive or add it in the Launcher application
  in 'Add-On' section.

Code:
```
    ./fgbin/bin/fgfs --fg-root=./fgdata --launcher --prop:/sim/fg-home=/myfolder/flightgear/fghome --addon="/myfolder/addons/thisaddon"
```

# Usage

Refer to the documentation in the 'doc' folder.

# History

- 0.0.1 - first public version on github

# Authors

- Slawek Mikula - source code

# Links

- https://albar965.github.io/littlenavmap.html - LitteNavMap site

# License

GNU General Public License version 2
