# Items 16, 17, 20 & 21 CAD Working Drawings Guide: MEP, Auxiliaries, Wayfinding & Electrical

> **Panel Revision Items Covered:**
> * **Item 16:** Security system (CCTV) & FDAS (smoke detectors, manual pull stations, horn/strobes, FACP, fire extinguishers, emergency lights)
> * **Item 17:** Convenience outlets — floor pop-up receptacles & perimeter wall/column outlets *(Sir Herb `[20:27–21:22]`)*
> * **Item 20:** Wayfinding signage (exits, restrooms, hall zones) & illuminated exit signs *(Sir Herb `[21:24–22:00]`, `[22:53–23:44]`)*
> * **Item 21:** Built-in internal speakers (Bosch-type conference/PA) + electrical considerations *(Sir Herb `[22:00–22:47]`)*
>
> **Code Basis:** RA 9514 (Fire Code), NFPA 10 & NFPA 72, PEC 2017 (Philippine Electrical Code), BP 344 (Accessibility), RA 10173 (Data Privacy — CCTV), and RA 10350 (Interior Design Scope).  
> **Coordinate Sync:** All placements are compartmentalized across your **Grid Line D operable wall (`X = 17.980 m`)** and clear of all **12 LG AC cassettes (`+4,215 mm`)** and **48 Main Hall pendent sprinklers (`+4,685 mm`)**.

---

## 1. At-a-Glance Sheet Map (Which Drawing Gets What)

| CAD Drawing Sheet *(Phase 3)* | Symbols & Elements to Plot |
| :--- | :--- |
| **Floor Plan / Wayfinding & Life-Safety Plan** *(Session 3A)* | Fire Extinguishers (`FE`), Wayfinding Signage (`W1–W4`), Illuminated Exit Signs (`EX`), Manual Call Points (`MCP`) & FACP |
| **Reflected Ceiling Plan (RCP) & Auxiliary Plan** *(Session 3B)* | FDAS Smoke Detectors (`SD`), Horn/Strobes (`HS`), Emergency Lights (`EM`), CCTV Cameras (`CAM`), Built-In Speakers (`SPK`) |
| **Power / Electrical Layout Plan** *(Session 3B)* | Floor Pop-Up Outlets (`FPO`), Wall/Column Convenience Outlets (`CO`), Isolated-Ground AV Circuit (`IG`), Stage Power Sub-Panel |

---

## 2. Life-Safety & FDAS (Item 16 — RA 9514, NFPA 10 & NFPA 72)

### A. Portable Fire Extinguishers (`FE` — 6 Units Total)
* **Standard:** RA 9514 / NFPA 10 Light Hazard (`≤ 15 m` max travel distance; `≤ 279 m²/unit`). 6 units guarantee `≤ 14 m` travel even with the Grid Line D operable wall closed (`140 m²/unit`).
* **Mounting:** Wall bracket / slim cabinet on **exposed column faces** (never behind drapery; outside `2,000 mm` exit door openings & Column 1D/4D wall pockets). Top height **`+1,200–1,400 mm` AFFL** (`≤ 1,500 mm` max), bottom **`≥ 100 mm` AFFL**, with photoluminescent **"FIRE EXTINGUISHER"** sign at **`+1,800–2,000 mm` AFFL** and `≥ 900 mm` clear floor in front.

| Zone | Qty | Exact Placement | Spec |
| :--- | :---: | :--- | :--- |
| **Lobby (`129 m²`)** | **2** | Solid piers at **Columns 1B (North)** & **4B (South)** | 10 lb ABC Dry Chemical (`min. 2-A:10-B:C`) |
| **Rear Hall (`B–D`)** | **2** | **Columns 1C (North)** & **4C (South)** beside exit doors | 10 lb ABC Dry Chemical (`min. 2-A:10-B:C`) |
| **Front Hall (`D–E/F`)** | **2** | **Column 1E (North)** beside exit; **Grid 4D–4E (South)** by AV Hub / Elec. Room | North: 10 lb ABC<br>South (AV/Elec): **10 lb Clean Agent (HCFC-123) or CO₂** |

### B. FDAS Smoke Detectors, Pull Stations & Alarm (`SD`, `MCP`, `HS`, `FACP`)
* **Smoke Detector High-Ceiling Rule (NFPA 72):** Because the Main Hall ceiling is `+5,390 mm`, reduce spacing to **`≤ 7.2 m` O.C.** (`≤ 3.6 m` from walls & both sides of Grid D). Mount addressable **Photoelectric Smoke Detectors** at the **`+5,390 mm` deck** (where smoke rises first) in open baffle gaps, keeping **`≥ 900 mm` horizontally clear** of all 12 AC cassette louvers.

| Device | Symbol | Qty | Exact CAD Placement & Mounting Height |
| :--- | :---: | :---: | :--- |
| **Photoelectric Smoke Detectors** | `SD` | **21** | • **Lobby (`3`):** `+3,000 mm` flat ceiling at `X = 2.95 m`; `Y = 3.50, 10.575, 17.65 m`<br>• **Rear Hall (`9`):** `+5,390 mm` deck at `X = 2.25, 9.00, 15.75 m` × `Y = 3.50, 10.575, 17.65 m` (`≥ 1.77 m` clear of AC)<br>• **Front Hall (`9`):** `+5,390 mm` deck at `X = 20.25, 25.75, 31.25 m` × `Y = 3.50, 10.575, 17.65 m` (`≥ 1.52 m` clear of AC) |
| **Manual Call Points (Pull Stations)** | `MCP` | **6** | Wall-mounted at **`+1,200 mm` AFFL** (BP 344) beside exit doors: **Grid 1A & 4A (Lobby)**, **1C & 4C (Rear)**, **1E & 4E (Front)** |
| **Audio-Visual Horn/Strobes** | `HS` | **6** | Wall-mounted at **`+2,100–2,400 mm` AFFL** directly above each of the 6 `MCP` stations |
| **Fire Alarm Control Panel** | `FACP` | **1** | **Lobby Admin/Security Desk wall** (or Elec. Room entry w/ Lobby remote annunciator) at **`+1,500 mm` AFFL** |

### C. Illuminated Exit Signs (`EX`) & Emergency Lights (`EM`)
* **Exit Signs (`EX` — 10 Units):** Photoluminescent / edge-lit green LED **"EXIT"** signs with **90-minute battery backup**, mounted at **`+2,150–2,400 mm` AFFL** directly over door headers (never blocked by curtains):
  * `2` over Main Lobby exterior doors (Grid A)
  * `2` over Grid Line B Main Hall → Lobby exit portals
  * `4` over North & South Main Hall sliding exit doors (`2 Rear + 2 Front`)
  * `2` over the **two Grid Line D integrated pass doors** (`900 × 2,100 mm`) / directional aisle pointers
* **Emergency Lights (`EM` — 12 Units):** Twin-head LED fixtures with **90-minute battery backup** (`≥ 10 lux` floor path per RA 9514), wall/column-mounted at **`+2,400–2,700 mm` AFFL** on an unswitched emergency circuit:
  * `2` in Lobby (**Columns 1B & 4B** aimed at concourse & Grid A doors)
  * `4` in Rear Hall (**Columns 1B, 4B, 1C, 4C**) + `4` in Front Hall (**Columns 1D, 4D, 1E, 4E**)
  * `2` flanking **Stage / Backstage & Restroom corridors (Grid E–F)** *(resolves dark backstage cable-tripping hazard)*

---

## 3. CCTV Security System (Item 16 — 10 IP PoE Cameras)

* **Spec:** `4MP` Wide-Angle (`2.8 mm` lens) IP PoE Dome Cameras with IR night vision, wired via Cat6 PoE to a lockable **16-Channel NVR Rack** inside the **AV/Security Control Hub (`Grid 4D–4E`)**.
* **Privacy Compliance (RA 10173):** Post **"CCTV IN OPERATION"** notices at Main Entry (Grid A) & Grid 4 loading entrance; zero cameras aimed into restrooms.

| Zone | Qty | Exact Corner Placements & Height | Coverage Focus |
| :--- | :---: | :--- | :--- |
| **Lobby (`129 m²`)** | **2** | Opposite ceiling corners **`Grid 1A`** & **`Grid 4B`** (`+2,900 mm`) | Main entry doors, registration desk, concessionaires, Lobby→Hall portals |
| **Rear Hall (`B–D`)** | **4** | Perimeter soffit corners **`1B, 4B, 1D-West, 4D-West`** (`+4,685 mm`) | All Rear side exits, full Rear floor, West face of closed Grid D wall |
| **Front Hall (`D–E/F`)** | **4** | Perimeter soffit corners **`1D-East, 4D-East, 1F, 4F`** (`+4,685 mm`) | Front exits, modular stage apron, AV Hub (`4D–4E`), East face of Grid D wall |

---

## 4. Wayfinding Signage Plan (Item 20 — BP 344 & Choke-Point Fix)

* **Design Language:** High-contrast matte warm-bronze / off-white signage harmonizing with the Samar neutral palette, with **universal pictograms + raised tactile letters & Grade 2 Braille** on all door/wall plaques (BP 344).

| Code | Sign Type | Qty | Exact Locations & Mounting Height | Purpose |
| :---: | :--- | :---: | :--- | :--- |
| **`W1`** | **Overhead Directional Signs** | **6** | **`+2,400 mm` min. headroom:** `2` in Lobby (`Grid A–B` center); `4` along Main Hall side aisles (`1C, 4C, 1E, 4E`) | Directs traffic to *"MAIN HALL / RESTROOMS / EXITS"* along side aisles so guests stop cutting across the active stage |
| **`W2`** | **Restroom ID & Directional Plaques** | **4** | **`+1,400–1,600 mm` AFFL** (latch side of door): `2` at BOH Restroom access portals (`Grid E–F`); `2` at Lobby exterior exit toward outdoor restrooms | Eliminates the baseline zero-restroom-signage disorientation |
| **`W3`** | **Zone & Max Capacity Plaques** | **4** | **`+1,500 mm` AFFL** beside Grid B Hall portals (`2`) & Grid D pass doors (`2`) | Labels *"ZONE A (FRONT) / ZONE B (REAR)"* + posted max pax per layout *(supports Item 19)* |
| **`W4`** | **Evacuation & "You Are Here" Maps** | **2** | **`+1,400 mm` AFFL** at Lobby entry (`Grid B`) & South service/exit entry (`Grid 4C`) | Instant emergency orientation to nearest unobstructed exits & `FE` units |

---

## 5. Built-In Internal Speakers & Audio Electrical (Item 21 — Bosch Rigged Box-Speaker Array, Main Hall Only)

> **Solves Sir Herb's Critique (`[22:00–22:47]`):** Provides permanent, built-in **matte-black Bosch PA box speakers** rigged directly onto the flush matte-black Unistrut overhead rigging grid inside the `+5,390 mm` flat-black central ceiling well for routine LGU meetings, seminars, and small-to-full gatherings (`50–500 pax`)—eliminating the need to rent giant external floor sound stacks while keeping the `+4,685 mm` perimeter dropped soffits and mirrored waterfall baffles visually clean. *(No built-in speakers in the `129 m²` Lobby; extra overhead hoist pick points remain available for outsourced concert/gala rigs.)*

### A. Speaker Placement (`8` Main Hall Box Speakers = `4` Stacked 2-Box Flown Clusters — 2 Independent Zones; None in Lobby)
* **Spec:** **`8` × Bosch `LB20-PC90-8`** (`90W`, 8" 2-way 100V/8Ω commercial cabinet speakers, **matte black**, `250 mm H × 400 mm W × 246 mm D` mounted horizontally; `~8.4 kg`/box → `~20 kg` per 2-box cluster incl. matte-black steel flying yoke + secondary steel safety tether).
* **Rigging & Vertical Splay (`+4,200 mm` Bottom Edge — NFPA 13 Clash-Free):** Each cluster stacks **2 horizontal cabinets vertically** (`2 × 250 mm + ~40 mm` yoke = `~540 mm` tall; top at `+4,740 mm`, bottom at **`+4,200 mm` AFFL**), suspended via `~610 mm` matte-black steel Unistrut drop-rods + flying yoke + secondary steel safety tether from the `+5,349 mm` Unistrut spine (`Upper Box` tilted `-10°` for far-field throw + `Lower Box` tilted `-30°` for near-field fill). Bottom edge sits **`485 mm` BELOW** the `+4,685 mm` pendent sprinkler line—aligned visually with your **`+4,215 mm` LG AC cassettes** (`15 mm` difference) and **`350 mm` BELOW** the `+4,550 mm` `L1` pendant cylinders—while maintaining **`≥ 1,313–1,450 mm` clear edge-to-edge horizontal clearance** from every pendent sprinkler (**passes NFPA 13 Three Times Rule `≥ 1,200 mm` for `400 mm`-wide enclosures ✓**).
* **Exact Column-Grid Coordinates (Bolted on Unistrut Spines `#4` [`Y = 7.575 m`] & `#9` [`Y = 13.575 m`] inside Bay 2–3):**

| Cluster Tag | Zone & Role | Qty | Column-Grid Placement | Exact CAD Coordinates (`X`, `Y`, Bottom `Z`) | Aim & DSP Zoning |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **`SPK-F1`** | **Front Main Left (North)** *(Zone 2: Front Hall D–E/F)* | **2** stacked boxes | **Bay D–E, `0.97 m` West of Column Grid Line E** (forward of stage lip, mid-span between sprinklers); Bay 2–3, `3.00 m` North of Hall CL | `X = 26.000 m`<br>`Y = 7.575 m`<br>`Z = +4,200 mm` | Aimed **West** (`-10°` upper / `-30°` lower); covers Front Zone `E → D` (`8.0 m` throw) w/ stage mics behind speakers (zero feedback) |
| **`SPK-F2`** | **Front Main Right (South)** *(Zone 2: Front Hall D–E/F)* | **2** stacked boxes | **Bay D–E, `0.97 m` West of Column Grid Line E** (forward of stage lip, mid-span between sprinklers); Bay 2–3, `3.00 m` South of Hall CL | `X = 26.000 m`<br>`Y = 13.575 m`<br>`Z = +4,200 mm` | Symmetrical mirror of `SPK-F1`; runs independently when Grid Line D operable wall closes |
| **`SPK-R1`** | **Rear Delay / Sub-Main Left (North)** *(Zone 1: Rear Hall B–D)* | **2** stacked boxes | **Bay C–D, `1.18 m` West of Column Grid Line D** (`0.93 m` clear of Grid D bulkhead); Bay 2–3, `3.00 m` North of Hall CL | `X = 16.800 m`<br>`Y = 7.575 m`<br>`Z = +4,200 mm` | Aimed **West** (`-10°` upper / `-30°` lower); covers Rear Zone `D → B` (`16.8 m` throw). Auto **`26.8 ms` DSP delay** when full hall is open, or independent Zone 1 when Grid D closes |
| **`SPK-R2`** | **Rear Delay / Sub-Main Right (South)** *(Zone 1: Rear Hall B–D)* | **2** stacked boxes | **Bay C–D, `1.18 m` West of Column Grid Line D** (`0.93 m` clear of Grid D bulkhead); Bay 2–3, `3.00 m` South of Hall CL | `X = 16.800 m`<br>`Y = 13.575 m`<br>`Z = +4,200 mm` | Symmetrical mirror of `SPK-R1`; zero feedback during independent Rear Hall events |

* **Horizontal Clearances Verified:** **`≥ 1,513–1,650 mm` center-to-center (`≥ 1,313–1,450 mm` edge-to-edge)** clear of all pendent sprinklers (`≥ 1,200 mm` NFPA 13 Three Times Rule ✓), **`≥ 1,095 mm`** clear of all `L1` cylinders (`+4,550 mm`), and **`≥ 3,000 mm`** clear of all `12` LG AC cassettes and `18` smoke detectors.
* **Lobby (`129 m²`):** **No built-in speakers** (keeps pre-function concourse quiet for guest arrival, registration, and lobby exhibitions; aligns with Scenario 4D).

### B. Audio Electrical & Conduit Provisions (PEC 2017 — Label on Electrical Plan)
- [ ] **AV Control Hub (`Grid 4D–4E`, beside Electrical Room):** Wall-mounted **Bosch 2-Zone Commercial Amplifier + DSP Matrix Rack** (`e.g., Bosch PLENA Matrix PLM-8M8 DSP + PLM-4P220` or 2-zone 100V/8Ω DSP mixer-amp providing `26.8 ms` full-hall delay alignment & independent Rear/Front Grid D zoning) fed by a **dedicated `20A / 230V` Isolated-Ground (IG) clean-power circuit** (separate from HVAC/lighting dimmers to eliminate 60 Hz hum) + **`1.5 kVA` Online UPS**.
- [ ] **Dedicated Heavy-Event Power Feeder (`Grid 4E` / Stage):** Annotate one **`60A–100A` 3-Phase auxiliary disconnect / camlock panel** near Stage South for outsourced concert/LED-wall rigs.
- [ ] **Signal Conduit Separation:** Route `14–16 AWG` shielded speaker cables and Cat6/XLR audio lines in **dedicated matte-black EMT steel conduits along the `+5,390 mm` deck `≥ 300 mm` separated** from 230V AC power feeders.

---

## 6. Convenience Outlets — Floor Pop-Up & Wall Receptacles (Item 17 — PEC 2017)

> **Solves Sir Herb's Critique (`[20:27–21:22]`):** Gives laptops, conference tables, and expo booths clean floor power right where people sit—working alongside your overhead retractable reels to eliminate 100% of taped floor extension cords.

* **Flush Heavy-Duty Pop-Up Floor Boxes (`FPO` — `12` Boxes in Main Hall: `6 Rear + 6 Front`):**
  * **Spec:** Commercial **IP44/IP54 splash-resistant brushed stainless-steel / brass flush pop-up floor boxes** (100% flat & BP 344 trip-free when closed; cart-load rated), each containing **2 × Universal Duplex `20A / 230V` GFCI outlets + 2 × RJ45 Cat6 data ports**.
  * **Exact Grid (`2` rows × `6` stations — positioned inside North & South seating/booth zones, completely clear of the `1,500 mm` central walking aisle):**
    * **Lateral `Y` Rows (`2`):** `Y = 5.20 m` (North seating block) & `Y = 15.95 m` (South seating block)
    * **Longitudinal `X` Stations (`6`):** **Rear (`6` boxes):** `X = 3.50, 9.00, 14.50 m` · **Front (`6` boxes):** `X = 20.50, 25.00, 29.50 m`
    * *Result:* Every seminar cluster or expo stall sits within `≤ 3.0 m` of floor power.
* **Wall & Column Convenience Outlets (`CO` — `16` Duplex Units):**
  * **Main Hall Columns (`8` units):** `20A / 230V` GFCI duplex outlets at **`+300 mm` AFFL** on inner faces of **Columns 1B–1E & 4B–4E** (strictly clear of door buffers & Column 1D/4D wall pockets).
  * **Stage Apron / Backdrop Wall (`4` units):** `20A / 230V` duplex outlets at **`+300 mm` AFFL** along Grid F stage wall (`2` stage-left, `2` stage-right).
  * **Lobby (`4` units):** `2` at **`+300 mm` AFFL** (perimeter seating) + `2` at **`+1,100 mm` AFFL** (registration counter & concession zone, GFCI-protected).
* **Electrical Circuit Rule (PEC 2017):** Group max `6–8` duplex outlets per `20A` branch circuit (`3.5 mm²` THHN in concealed underfloor/wall PVC/EMT conduit), **GFCI-protected** across all floor boxes for wet-mopping safety.

---

## 7. Copy-Paste CAD General Note (Drop Onto Auxiliary & Electrical Plans)

> **AUXILIARY, LIFE-SAFETY & ELECTRICAL COORDINATION NOTE (RA 9514 / NFPA 10 & 72 / PEC 2017 / BP 344 / RA 10350):**  
> 1. **Life-Safety & FDAS:** `6` wall-mounted 10 lb fire extinguishers (`≤ 15 m` travel; Clean Agent/CO₂ at Grid 4D–4E AV hub), `21` addressable photoelectric smoke detectors (`≤ 7.2 m` high-ceiling grid, `≥ 900 mm` clear of AC louvers), `6` MCP + Horn/Strobe stations, `10` illuminated 90-min EXIT signs, and `12` twin-head 90-min emergency lights are compartmentalized across Grid Line D per RA 9514 & NFPA 10/72.  
> 2. **Security, Wayfinding & Audio:** `10` IP PoE CCTV cameras (`NVR` at `4D–4E`, RA 10173 signage at entries), BP 344 tactile/overhead wayfinding (`W1–W4`), and `8` permanent matte-black Bosch `LB20-PC90-8` (`90W`) PA box speakers rigged as **`4` horizontally stacked 2-box flown clusters** (`SPK-F1/F2` at `X = 26.00 m` [`0.97 m` West of Grid E] + `SPK-R1/R2` at `X = 16.80 m` [`1.18 m` West of Grid D]; `Y = 7.575 & 13.575 m`; bottom edge **`+4,200 mm`** aligned w/ ACU horizon, `≥ 1,313–1,450 mm` edge-clear of `+4,685 mm` sprinklers per NFPA 13 Three Times Rule; zero speakers in Lobby) on a 2-zone Bosch DSP/amp rack (`26.8 ms` full-hall delay / independent Grid D zoning) powered by a dedicated `20A` Isolated-Ground (IG) clean-power circuit + UPS.  
> 3. **Power:** `12` IP44/IP54 flush GFCI pop-up floor boxes (`6 Rear + 6 Front`) + `16` wall/column GFCI duplex convenience outlets per PEC 2017.  
> 4. **Scope Boundary (RA 10350):** Interior Design scope covers fixture/outlet layout, mounting heights, wayfinding, and clash-free RCP coordination. Final circuit schedules, voltage-drop/load calculations, FDAS loop wiring, and BFP/OBO sign-off shall be finalized and sealed by a **Licensed Professional Electrical Engineer (PEE) / Electronics Engineer (PECE)**.
