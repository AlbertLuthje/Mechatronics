# Tina: Autonomous Competition Robot

**ECE 118: Introduction to Mechatronics, UC Santa Cruz (Fall 2026)**
**Result: 4th place out of 21 teams.** We also passed the minimum specification two days before the deadline.

Tina is a fully autonomous robot. It finds an opponent robot and hits it with ping-pong balls, then follows the arena boundary and shoots balls through marked rings on towers around the edge of the field. I led the software for a three-person team, which also had an electrical lead and a mechanical lead.

> The source code isn't published here because of course policy. This page shows the design, the hardware and the software architecture.

[![Competition run](https://img.youtube.com/vi/tQX-yc-6T8o/hqdefault.jpg)](https://youtu.be/tQX-yc-6T8o)

*Click the image to watch a full competition run.*

---

## The Challenge

| Constraint | Requirement |
|---|---|
| Field | 8 ft × 8 ft white surface bounded by 2 in black tape |
| Start | Near the center, random orientation |
| Size and budget | Must fit inside an 11 in cube; $150 budget; battery powered |
| Platform | Uno32 (PIC32) programmed in C on an event-driven framework |
| Time limit | 2 minutes to complete both tasks |

**Task 1: Hit the opponent.** The opponent ("deadbot") carries a **2 kHz IR beacon**. Find it and hit it with ping-pong balls.

**Task 2: Score in the towers.** Three towers sit outside the field, and each has three rings side by side. A **hanging banner** marks the correct ring. Shoot a ball through the marked ring on at least **two of the three towers**.

The robot also has to stay inside the field, and it must break contact within 5 seconds of any collision.

---

## The Robot

<p align="center">
  <img src="media/tina.png" alt="Tina as built" width="45%">
  <img src="media/cad-front.png" alt="Onshape model, front view" width="45%">
</p>
<p align="center"><em>Left: Tina as built. Right: the Onshape model.</em></p>

- **Chassis:** an open, modular platform of laser-cut plywood, designed in Onshape so components could be mounted and reached easily.
- **Drive:** two 12 V gear motors driven by an L298N H-bridge, powered from a 9.9 V battery.
- **Front launcher:** a flywheel fed by a small solenoid gate, used to hit the opponent at close range.
- **Tower launcher:** a 3D-printed auger and hopper turned by a NEMA 17 stepper (DRV8811 driver) loads one ball at a time into a V-channel, and a 12 V 3 A solenoid strikes it through the ring.
- **Sensors:**
  - 6× TCRT5000 IR tape sensors
  - an IR reflective banner detector
  - an analog 2 kHz IR beacon detector
  - microswitch bumpers

<details>
<summary><b>More CAD views and launcher hardware</b></summary>
<br>
<p align="center">
  <img src="media/cad-launcher-side.png" alt="Tower launcher: auger, hopper and ball channel" width="45%">
  <img src="media/cad-top.png" alt="Top view of both launchers" width="45%">
</p>
<p align="center">
  <img src="media/cad-chassis.png" alt="Base plate with drive motors and wheel-well towers" width="45%">
  <img src="media/solenoids.png" alt="12 V 3 A tower solenoid next to the small feed solenoid" width="45%">
</p>
<p align="center"><em>Tower launcher, top view, the bare chassis, and the two solenoids (the 12 V 3 A striker and the small feed gate).</em></p>
</details>

---

## Electronics

The electrical system is made up of seven modules wired to the Uno32: the beacon detector, the tape sensors, the banner detector, the bumpers, the low-side drivers, the 3.3 V rail, and a track-wire detector that was dropped from the final robot. The stepper and drive motors run through off-the-shelf DRV8811 and L298N driver boards.

![Electrical block diagram](diagrams/electrical-block-diagram.png)

### IR beacon detector
I designed this analog signal chain from scratch in earlier labs and rebuilt it for the robot. It runs on a single 3.3 V supply with a 1.65 V virtual ground, built on MCP6004 op-amps:

1. A phototransistor feeds a **transimpedance amplifier**.
2. A gain stage, then a **3-stage active bandpass filter** centered on 2 kHz, which rejects ambient IR and other frequencies.
3. **Cascaded gain stages** follow, then a **peak detector** whose output goes to an ADC pin.

The original version detected the beacon from **6–7 ft** away. Weeks later its hardware comparator stopped switching. We moved the hysteresis into firmware on the ADC reading and added a **3.25 V/V gain stage**, which brought back reliable long-range detection without rebuilding the board.

![Beacon detector schematic](schematics/beacon-detector.png)

### Tape sensor array and banner detector
- **Drive circuit:** a ULN2803A Darlington array drives all the IR LEDs at about 27 mA, which is more than the PIC32's pins can supply.
- **Ambient-light rejection:** software switches the LEDs on and off for **synchronous sampling**, which removes ambient IR.
- **Banner detector:** uses the same circuit with a larger gain resistor, giving it longer range.

![Tape and banner sensor schematic](schematics/tape-and-banner-sensors.png)

### Power and actuation
- **Drivers:** TIP122 low-side drivers for the flywheel and both solenoids.
- **3.3 V rail:** an LP2950 regulator powers the sensors.
- **Flywheel brownout fix:** the flywheel's inrush current at startup browned out the microcontroller. Driving it with PWM instead of on/off solved this.

<p align="center">
  <img src="schematics/low-side-driver.png" alt="TIP122 low-side driver" width="45%">
  <img src="schematics/3v3-regulator.png" alt="LP2950 3.3 V regulator" width="45%">
</p>

---

## Software Architecture

The firmware is written in C on the **ES Framework**, an event-driven framework with hierarchical state machines. **Services** poll the sensors and post events only when something changes. The state machines react to those events.

### Top-level state machine
**Beacon → Shooting → TapeFollow**, with **Bump** and **Tower** branching off tape following. Each of these states runs its own sub-state machine.

![Top-level state machine](diagrams/top-level-hsm.svg)

- **Beacon:** spin until the beacon is detected, drive toward it, and re-check the heading every second.
- **Shooting:** back up about 2 in, spin up the flywheel, fire three shots, then turn away toward the boundary.
- **TapeFollow:** a 7-state pivot-turn line follower that tracks the boundary clockwise and handles 90° corners.
- **Tower:** when the banner is detected, stop, pulse the stepper to load a ball, and fire the solenoid. This happens twice per tower for reliability.
- **Bump:** a scripted maneuver around an 11 in obstacle that returns the robot to its original path. It exits to tape following if it reaches the boundary.

### Sub-state machines
<p align="center">
  <img src="diagrams/beacon-subhsm.png" alt="Beacon sub-state machine" width="48%">
  <img src="diagrams/shooting-subhsm.png" alt="Shooting sub-state machine" width="40%">
</p>

<details>
<summary><b>Bump avoidance sub-state machine</b></summary>
<br>
<p align="center"><img src="diagrams/bump-subhsm.png" alt="Bump sub-state machine" width="55%"></p>
</details>

### Tape following
![Tape following sub-state machine](diagrams/tape-follow-subhsm.svg)

### Sensor services
| Service | Period | What it does |
|---|---|---|
| Tape service | 2 ms | Synchronous sampling (LED off / on / compare), hysteresis bounds, and a 3-sample debounce. Posts a bitfield on each change. |
| Target service | 20 ms | ADC hysteresis on the beacon and banner signals, plus an 8-sample moving-average filter on the beacon. |
| Bumper service | 20 ms | An 8-bit shift-register debounce that requires 4 consecutive matching readings, about 80 ms. |

![Tape service state machine](diagrams/tape-service.svg)

### Hardware driver libraries
- **Motors:** PWM drive with tuned constants for driving straight.
- **Actuators:** flywheel PWM, solenoid pulses, and stepper loading. The stepper runs at 600 Hz for 330 ms to load one ball. The PWM peripheral has only one frequency for all outputs, so the driver switches it temporarily and then restores it.

---

## Challenges and Lessons
- **Integration broke line following.** The tape follower worked on the bare chassis, but became unreliable once the launchers added weight. I rewrote it from scratch around pivot turns and dedicated corner handling.
- **Analog hardware drifts.** Moving the beacon detector's hysteresis into firmware made the thresholds tunable by changing a constant, with no re-soldering.
- **Inrush current matters.** A brownout from the flywheel at startup looked like a software bug until we traced it to supply sag.
- **Floating inputs cause phantom events.** Adding pull-up resistors removed false bumper presses.
