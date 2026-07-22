# SoCal LED Demo V2

A TwinCAT 3 PLC project that drives a **32 x 64 Beckhoff LED panel** (four EL2574
terminals) as an interactive demo. An Xbox controller lets a user pick between
several modes from an on-panel menu:

| Mode | State | Description |
|---|---|---|
| **Start / Selection screen** | 0 | On-panel menu; controller selects a mode |
| **Marquee** | 10 | Idle display that plays animated GIFs (loaded from CSV) |
| **Lamp Check** | 20 | Lights every LED to verify the panel |
| **Beckhoff Invaders** | 30 | Space-Invaders-style game |
| **DOOM** | 40 | Doom-like raycaster — the *"Will it play Doom?"* challenge |

The animated content is produced by a companion Python tool that converts GIF/PNG/JPG
images into per-pixel CSV files, and the DOOM mode is a Python raycaster that streams
frames to the PLC over ADS.

---

## How it works

- Each pixel is a `UDINT` color: `(Blue << 16) | (Green << 8) | Red`.
- The panel image lives in `m2048.mMatrix[0..31][0..63]` (row 0 = bottom).
- `FB_MatrixTransform` re-orders `mMatrix` into the serpentine `tMatrix[0..2047]`
  that matches the physical LED wiring.
- A per-cycle state machine writes `tMatrix` out to the four EL2574 slots
  (16 columns each) and triggers the update/send.
- **Marquee** reads a GIF-as-CSV from disk into `gMatrix` and plays the frames.
- **DOOM** is launched on the IPC by the PLC (`NT_StartProcess`); the Python engine
  writes frames directly into `m2048.mMatrix` via ADS and reads controller state
  back from the `DOOMgvl` global variable list.

---

## Repository layout

```
LED SoCal Demo.sln                     TcXaeShell / VS solution
LED_Working_Folder/LED_DemoPLC/
├── POUs/
│   ├── MAIN.TcPOU                      Top-level state machine
│   ├── Functions/                      LampTest, MatrixTransform, StartUpScreen
│   ├── Games/                          BeckhoffInvaders, Doom (LED output FB)
│   └── Marquee/                        Marquee + GIF/CSV loader & selector
├── GVLs/                               DOOMgvl, HMI, IO, LED, m2048
├── DUTs/                               Structs & type definitions
├── VISUs/                              HMI visualization
└── _Libraries/                         Vendored library dependencies
Csv_Repo/                              Pre-converted GIF CSVs (the marquee content)
```

---

## Requirements

### Hardware
- Beckhoff Industrial PC (IPC) running **TwinCAT 3** (built with 3.1.4026).
- **EL2574** LED terminals — 4 slots, wired to a **32 x 64** LED panel.
- EtherCAT I/O coupler for the terminals.
- **Xbox controller** connected to the IPC via USB.

### Software
- **TwinCAT 3 XAE** (engineering) + **XAR** (runtime) — [download from Beckhoff](https://www.beckhoff.com/twincat3/).
  TcXaeShell or the Visual Studio TwinCAT integration.
- The following PLC libraries (standard Beckhoff libraries ship with TwinCAT):
  - `Tc2_Standard`, `Tc2_System`, `Tc2_Utilities`, `Tc2_Math`, `Tc2_Mc2`, `Tc3_Module`
  - **`XboxControllerUtilities`** (Beckhoff community library) — required for the
    controller. Install the package, then reference version **1.4** in the library
    manager. A vendored copy is included under `_Libraries/` so the project resolves
    on first open.
- For **DOOM mode** only: **Python 3.10+** and the **LED_Doom** engine on the IPC
  (see the *DOOM mode* section below).

---

## Setup

### 1. Clone and open

```bash
git clone https://github.com/ChaosControls/SoCal-LED-Demo-V2.git
```

Open `LED SoCal Demo.sln` in TcXaeShell (or Visual Studio with the TwinCAT extension).

### 2. Point the project at your target

The solution ships targeting AMS Net ID `10.0.0.29.1.1`. Change it to **your** IPC:

1. In the solution tree, open **SYSTEM → Routes** and add a route to your IPC if one
   doesn't exist.
2. Set the target from the TwinCAT toolbar's target dropdown (choose your IPC).
3. If the library manager flags a missing library, resolve it against the copies in
   `_Libraries/` or install it (see Requirements).

### 3. Install the marquee content (GIF CSVs)

The marquee loads CSVs from **`C:\Gifs\`** on the target IPC. Copy the contents of
the `Csv_Repo/` folder there:

```
C:\Gifs\summer.csv
C:\Gifs\tunnel3.csv
...
```

> The default file in the selector is `C:\Gifs\summer.csv`. You can regenerate or add
> CSVs with the companion converter — see *Generating new GIF CSVs* below.

### 4. Activate configuration

1. **Build** the solution (Build → Build Solution).
2. **Activate Configuration** (TwinCAT → Activate Configuration) and let it switch the
   runtime to **Run**.
3. **Login** and **Start** the PLC.

The panel should show the selection screen. Use the Xbox controller to pick a mode.
**Hold the Y button for 3 seconds** at any time to return to the selection screen.

---

## DOOM mode

DOOM is a separate Python engine that the PLC launches on the IPC and then streams to
over ADS. To enable it:

1. Install **Python 3.10+** on the IPC and make it available on the system `PATH`.
2. Clone the DOOM engine to **`C:\LED_Doom`**:
   ```bash
   git clone https://github.com/ChaosControls/TwinCAT_Doom.git C:\LED_Doom
   ```
3. Install its Python dependency:
   ```bash
   pip install pyads
   ```
4. Confirm the ADS port. The engine connects to the PLC runtime on the IPC; if the
   runtime isn't on the default port, run `python C:\LED_Doom\probe_ads.py` to find it
   and set it in `C:\LED_Doom\run_doom.bat`.

In the demo, press the controller's **right shoulder button** to enter DOOM mode
(state 40). MAIN fires `NT_StartProcess` to run `C:\LED_Doom\run_doom.bat`, which
starts the Python engine headless; it connects back over ADS and renders to the panel.
Hold **Y** for 3 seconds to exit — the PLC clears `DOOMgvl.bActive`, and the engine
shuts itself down.

See the [TwinCAT_Doom](https://github.com/ChaosControls/TwinCAT_Doom) repo for full
DOOM setup and troubleshooting.

---

## Generating new GIF CSVs

The marquee content is produced by the
[Gif_to_Csv_PyConverter](https://github.com/ChaosControls/Gif_to_Csv_PyConverter)
tool, which resizes any GIF/PNG/JPG to 32 x 64 and writes one row of `UDINT` pixels
per frame. Drop the resulting `.csv` into `C:\Gifs\` on the target.

> **Note:** the PLC frame buffer holds up to **300 frames** per animation. Trim longer
> GIFs before converting, or the extra frames won't load.

---

## Controls

| Input | Action |
|---|---|
| Left stick / D-pad | Navigate the selection screen; move in games |
| A button | Select / shoot |
| Right shoulder | Enter DOOM mode |
| Y button (hold 3 s) | Return to the selection screen |

Digital inputs (`IO` GVL) and the HMI visualization (`HMI` GVL) can drive the same
controls, so the demo also runs without a physical controller.
