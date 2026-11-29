# Dr. Driving Lite — DOS Hi-Res Edition

A first-person (and third-person) driving game inspired by **Dr. Driving**, written entirely in **16-bit x86 assembly** for DOS. It runs as a single `.COM` file in **640×400, 256 colours** (VESA mode 100h).

The game has two levels: a **highway** run with traffic and fuel to collect, and a tight **parking** challenge. You can switch between a cockpit view and a camera behind the car at any time.

> **Course project.** This is a pair project for **Computer Organization and Assembly Language (COAL)** at **FAST-NUCES** (National University of Computer and Emerging Sciences).

---

## COAL concepts used

The project puts the course topics into practice:

- **Real-mode segmented memory:** a 256 KB back buffer split across four 64 KB segments, plus a separate segment for the dashboard cache
- **Interrupt handling:** custom ISRs for the keyboard (INT 9) and the timer (INT 8), installed and restored through DOS INT 21h, with end-of-interrupt sent to the 8259 PIC and the old timer handler chained
- **Port I/O:** programming the 8253/8254 PIT (ports 40h/43h), reading the keyboard controller (port 60h), and polling the VGA retrace bit (port 3DAh)
- **BIOS and VESA services:** INT 10h to set video modes, the palette and the bank window, and to read the BIOS font
- **String instructions:** `rep stosd` / `rep movsd` for fast filling and copying
- **Fixed-point arithmetic:** speed, positions and the camera stored in 1/16 and 1/8 units, using `mul`, `imul`, `div`, `idiv` and `shrd`
- **Procedures and the stack:** `pusha` / `popa`, register-based parameters, and NASM local labels and macros
- **Lookup tables:** rotation and needle angles, a quarter-circle table, and per-row segment/offset tables

---

## Features

**Graphics**
- 640×400×256 VESA graphics, drawn into an off-screen buffer and copied to the screen once per frame
- Two camera views: cockpit (bonnet, dashboard, steering wheel) and chase view (your car seen from behind)
- Sky with a smooth gradient, a glowing sun and drifting puffy clouds (bigger clouds move faster)
- Distant hills and hazy city skylines
- City streets lined with five styles of building: glass towers, brick, cream offices, concrete and teal modern
  - Windows in three patterns, some lit, with sky reflections on the glass
  - Ground-floor shops with striped awnings, rooftop parapets and rooftop units
- Rear-view traffic cars with tail lights, number plates and shadows; your own car's brake lights glow when you brake
- Dashboard with speedometer, fuel gauge, gear indicator, turn indicators, hazard light and a steering wheel that turns smoothly

**Gameplay**
- Game logic runs at a fixed 70 steps per second (driven by the PC timer), so the game speed is the same on fast and slow machines
- Each frame is drawn part of the way between the last two game steps, so motion stays smooth even when the frame rate drops
- Throttle and brakes build up gradually; the car slowly rolls to a stop when you release the accelerator
- Smooth lane changes: the car speeds up, crosses and settles into the new lane
- Fuel cans on the highway, with a blinking low-fuel warning
- A demanding parking level: a narrow bay, obstacles, cones, a touch limit and a time limit

---

## Controls

| Where | Key | Action |
|---|---|---|
| Menu | `1` | Highway (level 1) |
| | `2` | Parking (level 2) |
| | `Esc` | Quit to DOS |
| Both levels | `Up` (hold) | Accelerate |
| | `Space` | Brake to a stop |
| | `Down` (hold) | Reverse (only when stopped) |
| | `C` | Switch camera: cockpit / behind the car |
| | `Esc` | Back to the menu |
| Highway | `Left` / `Right` | Change lane |
| Parking | `Left` / `Right` (hold) | Steer (only works while the car is moving) |

---

## The levels

### Level 1 — Highway
Drive **1000 m** before the time runs out.
- Hitting a car stops you dead and costs **50 points**.
- Fuel drains as you drive. A full tank lasts roughly one run at top speed, so you need to pick up the **red fuel cans** on the road (**+35 fuel, +20 points**).
- The level ends with **LEVEL COMPLETE**, **TIME UP** or **OUT OF FUEL**.

### Level 2 — Parking
Park in the green bay marked **P** and come to a complete stop.
- The bay leaves only about **15 cm on each side** and **70 cm front to back**. Cars are parked on both sides, and there's a barrier at the end.
- You start off to the left, with a cone in your way.
- Steering only works while the car is rolling, so plan your line early. Driving slowly (about 6–10 km/h) works much better than going flat out.
- The parking sensor at the bottom of the screen shows the distance to the nearest object.
- Each touch costs **150 points**. **Three touches** and the level is failed.
- Time left on the clock is added to your score as a bonus.

---

## Requirements

- A 386 or newer CPU (the code uses 32-bit registers in real mode)
- A VESA (VBE) video card that supports mode **100h (640×400×256)**
- About 450 KB of free conventional memory
- MS-DOS or a compatible system, or **DOSBox / DOSBox-X**

---

## Building

You need [NASM](https://www.nasm.us/).

```sh
nasm -f bin drdrive.asm -o drdrive.com
```

The whole game is in this one source file. The output is a single `.COM` file of about 21 KB.

---

## Running

### In DOSBox
1. Put `drdrive.com` in a folder, for example `C:\games\drdrive`.
2. Start DOSBox and type:
   ```
   mount c c:\games\drdrive
   c:
   drdrive
   ```
3. **Set CPU cycles high.** The default `cycles=auto` is far too slow for this game. Either press `Ctrl+F12` a few times, or add this to your DOSBox config file:
   ```ini
   [cpu]
   cycles=max
   ```
   A fixed value like `cycles=100000` also works well.

### On real hardware / FreeDOS
Run `drdrive.com` from the DOS prompt. If your video card has no VESA BIOS, the game exits with a message saying it needs a VESA 640×400×256 mode.

---

## Tuning

Most of the game feel is set by constants near the top of the source file:

| Constant | What it controls |
|---|---|
| `ACC` | Acceleration at full throttle |
| `BRK`, `BRKR` | Maximum braking force, and how fast braking builds up |
| `DRAG` | How fast the car slows when you release `Up` (set `0` to keep your speed) |
| `MAXH`, `MAXP` | Top speed on the highway / in the car park (in 1/16 km/h) |
| `CAMV`, `CAMA` | Lane-change speed and smoothness |
| `FUELT`, `FUEL_ADD` | How fast fuel drains, and how much one can gives |
| `LEVEL_DIST` | Highway length in metres |
| `PZ_R4`, `CHASE_PK` | Size/position of your car in the chase view (highway / parking) |
| `BAY_X1`, `BAY_Z0`, `BAY_Z1` | Size and position of the parking bay |
| `PK_ROLL` | Speed needed before steering works fully when parking |
| `PK_TIME`, `PK_MAXT`, `PK_PEN` | Parking time limit, touches allowed, points lost per touch |

The data section at the end of the file has more tables you can edit:
- `bld_tab`: building colours, window style, awning colour and height
- `cloud_tab`: position and size of each cloud
- `hw_city`, `pk_city`: the distant skylines
- `pk_obj`: the parking layout (parked cars, cones and the barrier)
- `pat_lane` / `pat_gap`, `fpat_lane` / `fpat_gap`: the repeating patterns for traffic and fuel cans

---

## How it works (short version)

- **Video:** the back buffer is 4 × 64 KB segments (100 rows each). Each frame is copied to video memory through VESA bank switching with 32-bit moves.
- **Drawing:** everything is built from a few fast primitives. Rectangles fill 4 pixels per store and handle segment boundaries without a per-row table lookup. One-row spans are used for the road and the dials. Ellipses use a precomputed quarter-circle table.
- **Dashboard cache:** the parts of the dashboard that never change are drawn once at startup and saved to a spare buffer. Each frame just copies them back, then draws the needles, wheel and lights.
- **Perspective:** the road is drawn row by row from a depth table (`depth = 76800 / row`). Buildings are drawn as vertical strips, one per depth step. Cars and fuel cans are drawn from far to near so nearer objects cover farther ones.
- **Timing:** the PC timer (PIT) is reprogrammed to 70 Hz. The BIOS clock is still updated at its normal 18.2 Hz, so the DOS time stays correct. The timer's count is read back to work out how far between two game steps each frame should be drawn.
- **Input:** a custom keyboard interrupt (INT 9) tracks which keys are held and which were just pressed.

---

## Credits

Made as a pair project for the COAL course at FAST-NUCES.

Inspired by the mobile game *Dr. Driving* by SUD Inc. This is a student project for educational purposes only and is not affiliated with or endorsed by the original developers.
