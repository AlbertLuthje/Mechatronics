# Tina: Autonomous Competition Robot

ECE 118 (Introduction to Mechatronics), UC Santa Cruz, Fall 2026
**4th place out of 21 teams**

Tina finds an opponent robot by its IR beacon and hits it with ping-pong balls, then follows the arena boundary and shoots balls through marked rings on the towers around the field. In the competition run, she tracked down and hit the opponent, then scored in two towers despite a jam on the first attempt.

We were a three-person team: I led the software and designed the beacon detector and tape sensor circuits, and my teammates led the electrical and mechanical design. The code isn't public because of course policy.

[![Competition run](https://img.youtube.com/vi/tQX-yc-6T8o/hqdefault.jpg)](https://youtu.be/tQX-yc-6T8o)

*Competition run (click to watch)*

---

## The Challenge

| | |
|---|---|
| Field | 8 ft × 8 ft white surface bounded by 2 in black tape |
| Start | Near the center, random orientation |
| Limits | 11 in cube, $150 budget, battery powered |
| Platform | Uno32 (PIC32), C on the ES Framework |
| Time | 2 minutes for both tasks |

1. **Hit the opponent.** It carries a 2 kHz IR beacon.
2. **Score in the towers.** Each of the three towers outside the field has three rings, and a hanging banner marks the right one. Score in at least two towers.

The robot also has to stay on the field and break contact within 5 seconds of a collision.

---

## The Robot

<p align="center">
  <img src="media/tina.png" alt="Tina as built" width="45%">
  <img src="media/cad-front.png" alt="Onshape model, front view" width="45%">
</p>

- Laser-cut plywood chassis designed in Onshape, with two 12 V gear motors on an L298N H-bridge and a 9.9 V battery
- Front launcher: a flywheel fed by a small solenoid, for hitting the opponent at close range
- Tower launcher: a 3D-printed auger turned by a NEMA 17 stepper loads one ball at a time, and a 12 V solenoid strikes it through the ring
- Sensors: 6 IR tape sensors, an IR banner detector, an analog 2 kHz beacon detector, and bumper switches

<details>
<summary>More CAD views</summary>
<br>
<p align="center">
  <img src="media/cad-launcher-side.png" alt="Tower launcher: auger, hopper and ball channel" width="45%">
  <img src="media/cad-top.png" alt="Top view of both launchers" width="45%">
</p>
<p align="center">
  <img src="media/cad-chassis.png" alt="Base plate with drive motors" width="45%">
  <img src="media/solenoids.png" alt="Tower solenoid next to the small feed solenoid" width="45%">
</p>
</details>

---

## Electronics

### Beacon detector
I designed this in earlier labs and rebuilt it for the robot. It runs on a single 3.3 V supply with MCP6004 op-amps. A phototransistor feeds a transimpedance amplifier, then a 3-stage active bandpass filter centered on 2 kHz, more gain, and a peak detector read by an ADC pin. It originally picked up the beacon from 6–7 ft away.

![Beacon detector schematic](schematics/beacon-detector.png)

### Tape sensors and banner detector
The six TCRT5000 sensors are driven through a ULN2803A, since the PIC32's pins can't supply enough current for the IR LEDs. The firmware switches the LEDs on and off to cancel out ambient IR. The banner detector uses the same circuit with a larger gain resistor for more range.

![Tape and banner sensor schematic](schematics/tape-and-banner-sensors.png)

<details>
<summary>Full electrical block diagram</summary>
<br>

![Electrical block diagram](diagrams/electrical-block-diagram.png)
</details>

---

## Software

The firmware is written in C on the ES Framework, which is event-driven. Sensor services poll the hardware and post events when something changes, and a hierarchical state machine reacts to them.

![Top-level state machine](diagrams/top-level-hsm.svg)

- **Beacon:** spin until the beacon is seen, drive at it, and re-check every second
- **Shooting:** back up, spin up the flywheel, fire three shots, then turn toward the boundary
- **TapeFollow:** track the boundary clockwise, including the corners
- **Tower:** when the banner is seen, stop, load a ball, and fire, twice per tower
- **Bump:** drive around the obstacle and rejoin the original path, or go back to tape following if it hits the boundary

### Tape following
This took the most work. It's a 7-state follower that uses pivot turns, so it can pick up the line from steep angles, with extra states to line up before and after each corner.

![Tape following state machine](diagrams/tape-follow-subhsm.svg)

<details>
<summary>Sensor services and drivers</summary>
<br>

| Service | Period | What it does |
|---|---|---|
| Tape | 2 ms | Samples each sensor with its LED off and on and compares the two readings, applies hysteresis, and debounces over 3 samples |
| Target | 20 ms | ADC hysteresis on the beacon and banner, with an 8-sample moving average on the beacon |
| Bumper | 20 ms | Shift-register debounce, about 80 ms |

![Tape service state machine](diagrams/tape-service.svg)

The motor and actuator drivers handle PWM for the drive motors and flywheel, and pulse the solenoids. To load one ball, the stepper runs at 600 Hz for 330 ms. The PIC32 has one PWM frequency for all outputs, so the stepper driver changes it while loading and sets it back afterward.
</details>

---

## What Went Wrong

- The tape follower worked on the bare chassis, but once the launchers were mounted the extra weight made it unreliable. I rewrote it from scratch around pivot turns, with a separate sequence for corners.
- A few weeks after we built the beacon detector, its comparator stopped switching. Instead of rebuilding the board, we read the peak detector on an ADC pin, did the hysteresis in firmware, and added a 3.25 V/V gain stage to get the range back.
- Starting the flywheel browned out the microcontroller. It looked like a software bug until we traced it to the inrush current pulling the supply down. Driving the flywheel with PWM fixed it.
- The bumper inputs were floating and registering false presses. Pull-up resistors fixed it.
