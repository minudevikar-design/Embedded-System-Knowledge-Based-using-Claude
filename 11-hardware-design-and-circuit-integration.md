# Chapter 11: Hardware Design and Circuit Integration

## Chapter learning outcomes
- Explain how sensors, processors, and actuators work together in a control loop, including the electrical interface stages that make that cooperation physically possible.
- Design a basic automated-lift prototype at block-diagram and component level, including a structured pin-mapping and wiring plan.
- Identify basic safety risks in an embedded electromechanical system and propose mitigations at the hardware (not just firmware) level.
- Justify the use of driver stages, protection components, and isolation between a microcontroller's logic pins and real-world electromechanical loads.

## Level 1 — Simple Understanding

Think of a microcontroller pin as a small child's hand. That hand can flip a light switch, press a doorbell, or nudge a domino — small jobs requiring very little force. But that same small hand cannot lift a car engine off the ground, and if you try to force it to, you will hurt the hand.

A DC motor turning a lift cabin, or a solenoid throwing open a heavy relay, is the "car engine" of the embedded world. It needs real muscle: current and voltage far beyond what a delicate microcontroller pin was ever designed to supply. So instead of asking the small hand to do the heavy lifting directly, we give it a "strong helper" — a driver circuit. The small hand gives a light tap or a wave (a low-power electrical signal), and the strong helper, which has its own separate source of muscle (its own power supply), does the actual heavy work.

This is exactly how a toy car's remote control works. Your thumb presses a tiny button on the remote — barely any force at all. That button does not drive the car's wheels. It sends a small signal, over radio, to a receiver circuit inside the car. That receiver circuit, powered by the car's own batteries, is what actually switches a much larger current through the car's motor. Your thumb never touches the motor's power at all — and that separation is exactly what keeps both your thumb and the remote's tiny electronics safe. Chapter 11 is about designing that same kind of separation, deliberately and correctly, for our lift prototype.

## Level 2 — Technical Understanding

### GPIO electrical limits

A microcontroller's general-purpose input/output (GPIO) pin is not a general-purpose power source. A typical 3.3 V MCU pin (such as on an STM32 Nucleo board) can safely source or sink only a small current — commonly in the range of a few milliamps continuously, with an absolute maximum per pin often around 20–25 mA, and a stricter limit summed across all pins on the same power rail. Compare that to a small hobby DC motor, which can draw hundreds of milliamps running freely and several amps when *stalled* (rotor blocked, as happens briefly at every start and stop). Connecting a motor directly to a GPIO pin does not "sort of work at reduced power" — it either fails to move the motor at all, or it overloads and permanently destroys the pin's output driver transistor, and can damage the whole MCU.

This mismatch — tiny signal-level current on the control side, large load-level current on the actuator side — is the central engineering problem this chapter solves. The universal answer is a **driver stage**: a small circuit that accepts a low-current logic signal as *input* and controls a much larger current from a *separate* power source as *output*.

### Switching a load: transistors and MOSFETs

The simplest driver stage is a single transistor (bipolar junction transistor, BJT) or, more commonly in modern designs, a **MOSFET** used as an electronic switch. The MCU's GPIO pin connects to the transistor's base or gate — a control terminal that itself draws very little current. The transistor's other two terminals sit in series with the load and its own, separately supplied power rail. A small logic-level signal (a few milliamps) switches a large load current (up to several amps, depending on the transistor chosen) fully on or off. This pattern is used for one-directional loads such as a buzzer, an LED bank, a single-direction fan, or a relay coil.

### H-bridge motor drivers

A lift cabin motor, however, needs to turn in *two* directions — up and down. A single switching transistor can only turn a load on or off, not reverse its polarity. The standard solution is an **H-bridge**: four switches (transistors or MOSFETs) arranged so that, depending on which diagonal pair is turned on, current flows through the motor in one direction or the other. Driving both directions and stopping is achieved by controlling which pair of switches is active, and speed is controlled by rapidly switching one side on and off using **PWM** (pulse-width modulation) rather than leaving it fully on.

In practice, students do not build a discrete H-bridge from four separate transistors; they use an **H-bridge driver IC** (integrated circuit) — for example, families such as the L298N, DRV8871, or TB6612FNG — which packages the four switches, the associated protection, and often built-in current limiting into a single chip on a breakout board. The MCU supplies a small number of logic-level control signals (typically two or three digital pins for direction, plus one PWM pin for speed), and the driver IC handles the motor's actual current draw from its own separate motor-supply rail.

### Back-EMF and flyback protection

A motor is not just a load; it is also, unavoidably, a small generator. When current through a motor's winding (or any inductive load, including a relay coil or solenoid) is suddenly interrupted — such as when a switching transistor turns off — the collapsing magnetic field induces a brief, large voltage spike in the opposite polarity, called **back-EMF** ("back electromotive force") or an inductive kick. Left unmanaged, this spike can be many times the supply voltage and is a common cause of destroyed switching transistors and MCU pins in student projects.

The standard mitigation is a **flyback diode** (also called a freewheeling diode), placed across the inductive load so that it is reverse-biased (non-conducting) during normal operation but provides a safe path for the collapsing current to circulate when the switch turns off, clamping the voltage spike to a safe level. Quality H-bridge driver ICs include flyback protection internally; a raw relay coil driven by a discrete transistor generally needs one added explicitly.

### Isolation for noisy or higher-power loads

Where a load is electrically noisy, operates at a different voltage domain, or poses a shock/short-circuit risk to the control electronics, designers add **galvanic isolation** using an **optocoupler** (opto-isolator): a small LED and photodetector sealed together so that the control side and load side share no direct electrical connection — only light crosses the gap. This is common practice when switching mains-referenced relays or high-power industrial loads from a low-voltage MCU, and is a good habit to introduce even in a low-voltage teaching prototype so students internalize the concept before working on higher-voltage systems.

### Hardware vs. software debouncing

A mechanical push button or limit switch does not transition cleanly from open to closed. As the metal contacts physically strike each other, they bounce, producing a rapid burst of several on/off transitions over a few milliseconds before settling. Read naively, this looks like several button presses instead of one.

**Software debouncing** ignores further changes on that input for a short window (commonly 20–50 ms) after the first detected transition — the approach introduced with `millis()`-style non-blocking timing in Chapter 7. It costs no extra components but consumes a small amount of firmware logic and timing budget on every relevant input.

**Hardware debouncing** solves the same problem in the circuit itself, typically with an **RC low-pass filter** (a resistor and capacitor that smooth out the fast bounce transitions into a slower, cleaner edge) feeding a **Schmitt-trigger** input buffer (a comparator-like stage with built-in hysteresis, meaning it has two different switching thresholds — one for rising, one for falling — which snaps the smoothed, slightly noisy edge into one clean, fast digital transition). Hardware debouncing frees the firmware from having to think about bounce at all, at the cost of two extra components per input. Many real products use both layers together for extra robustness, and it is a useful design exercise to reason about which is appropriate for which signal (see Level 3).

### Power supply design basics

A robust embedded electromechanical design never runs its logic and its motors from the same unregulated rail. Good practice includes:

- **Separate, appropriately regulated rails**: the MCU and its low-power logic run from a clean, regulated supply (e.g., a stable 5 V or 3.3 V rail from a linear or switching regulator), while motors, servos, and other higher-current actuators are fed from a separate supply sized for their current draw — often a different voltage entirely (e.g., 6–12 V for a small DC gear motor).
- **Common ground**: even though the rails are separate, all grounds in the system must be tied together at a single reference point, so that signals referenced to one rail (the MCU's logic-high/low) are measured against the same zero-volt baseline as the driver ICs and sensors. Forgetting a common ground is one of the most frequent causes of "nothing works" in student prototypes.
- **Decoupling capacitors**: small capacitors (commonly 0.1 µF ceramic, sometimes paired with a larger bulk capacitor such as 10–100 µF) placed physically close to the power pins of ICs, absorbing fast current demand spikes (such as a motor driver switching) so they do not sag the logic supply voltage and cause the MCU to reset or misbehave. This is not optional polish — it is standard practice on every populated board.

## Level 3 — Engineering Application

We now apply these principles directly to the four-floor tabletop lift prototype introduced in Chapter 10, built around an STM32 Nucleo-class MCU with a cabin DC motor, a door servo, floor position sensing, an obstacle sensor, floor call buttons, an emergency-stop button, indicator LEDs and a buzzer, and a floor display.

### Structuring a pin-mapping table

Before any wire is connected, professional practice — and good classroom discipline — calls for a **pin-mapping table** that is filled in once the exact MCU and peripherals are chosen. The exact pin numbers will vary by board, but every design should use this structure:

| Signal | Direction | MCU Pin | Peripheral Type | Notes |
|---|---|---|---|---|
| Cabin motor — direction A | Output | (fill in) | GPIO (digital out) | To H-bridge driver IN1 |
| Cabin motor — direction B | Output | (fill in) | GPIO (digital out) | To H-bridge driver IN2 |
| Cabin motor — speed | Output | (fill in) | PWM (Timer channel) | To H-bridge driver PWM/EN |
| Door servo — position | Output | (fill in) | PWM (Timer channel) | Standard servo pulse, ~50 Hz |
| Floor sensor — Floor 1 | Input | (fill in) | GPIO (digital in), pull-up | Hall-effect or limit switch |
| Floor sensor — Floor 2–4 | Input | (fill in) | GPIO (digital in), pull-up | Repeat per floor |
| Obstacle sensor | Input | (fill in) | GPIO or ADC | Digital IR beam-break, or analog/ultrasonic echo |
| Floor call button — Floor 1–4 | Input | (fill in) | GPIO (digital in), pull-up | Debounced (hardware and/or software) |
| Emergency-stop button | Input | (fill in) | GPIO, interrupt-capable | Also wired to hardware power-cutoff relay (see below) |
| Overload sensor | Input | (fill in) | GPIO or ADC | Per Chapter 10 overload-simulation design |
| Buzzer | Output | (fill in) | GPIO (via transistor driver) | Audible alarm/feedback |
| Status LEDs | Output | (fill in) | GPIO (direct or via transistor) | Direction, door state, fault |
| Floor display | Output | (fill in) | I2C (SDA/SCL) or parallel | Shows current floor, direction |

Each row should ultimately be filled with a real pin identifier once the board is selected, cross-checked against the MCU's datasheet for pin capability (not every pin supports PWM, ADC, or I2C), and checked for conflicts (two peripherals cannot normally share one pin simultaneously).

### Walking through the wiring

**Cabin DC motor via H-bridge driver IC.** The motor never touches the MCU directly. Two or three GPIO pins carry direction control, and one PWM-capable pin carries speed control, into the driver IC's logic-input side. The driver IC's output side connects to the motor and to a separate, appropriately rated motor power supply — not the MCU's 3.3 V/5 V logic rail. Grounds are tied together.

**Door servo motor via PWM.** Hobby servos accept a single PWM control line (a pulse repeated roughly every 20 ms, whose *width*, typically 1–2 ms, encodes the commanded angle) plus separate power and ground pins. The control line comes directly from an MCU PWM-capable pin (servos draw very little current on the signal line itself), but the servo's power pin should be fed from a supply capable of the servo's stall current, which can be substantial for a small hobby servo under load — sharing the MCU's own 3.3 V regulator is a common cause of brownout resets in student builds.

**Floor Hall-effect / limit-switch sensors via GPIO with pull-ups.** Each floor sensor is a simple digital input. Because these sensors typically act as a switch to ground when triggered, the input is configured with a pull-up resistor (internal to the MCU, or external) so the pin reads a defined logic-high when the sensor is inactive and a clean logic-low when triggered, avoiding an undefined "floating" state in between.

**Obstacle IR/ultrasonic sensor via GPIO or ADC.** A simple IR beam-break or reflective sensor with a digital output connects to a GPIO pin like any other switch input. An ultrasonic distance sensor, or an IR sensor with an analog output proportional to distance, instead requires an **ADC** (analog-to-digital converter) input pin so the firmware can read a continuous distance value rather than a simple present/absent flag. The choice between the two sensor types should be recorded explicitly in the pin-mapping table's Peripheral Type column, since it changes both the wiring and the firmware read method.

**Floor buttons via GPIO with debouncing.** Each call button is wired as a GPIO input with a pull-up (or pull-down, depending on wiring convention), and debounced — in software as covered in Chapter 7, in hardware using an RC-plus-Schmitt-trigger stage as covered in this chapter, or both. For a small number of low-frequency inputs like floor buttons, software debouncing alone is usually sufficient and is the more common classroom choice; hardware debouncing becomes more attractive as the number of inputs grows or when firmware timing budget is tight.

**Emergency-stop button — GPIO interrupt AND hardware power cutoff.** This is the one input in the whole design that must **not** rely on firmware correctness alone. The e-stop button should do two things simultaneously, wired independently:

1. Trigger a GPIO **interrupt** on the MCU, so firmware can immediately transition to a safe state, log the event, halt PWM outputs, and update the display — the "software half" of the response.
2. Directly and mechanically break the motor's power circuit through a **hardware relay or contactor** wired in series with the motor supply rail — the "hardware half" of the response, entirely independent of what the firmware is doing.

The reason for this duplication is fundamental to safety engineering, and connects directly to Chapter 8: firmware can hang, be stuck in a blocking call, crash, or simply contain a bug that fails to catch the interrupt correctly in some edge case. A safety-critical stop function must not have "the firmware behaves correctly" as its only line of defense. By also wiring the e-stop button to physically cut motor power at the hardware level — independent of any code executing — the system guarantees the motor stops even if the MCU has completely failed. This dual-path pattern (software awareness plus hardware guarantee) is exactly how industrial emergency stops are built, and Chapter 8's safe-state discussion should be revisited here as the same principle applied to a specific circuit.

**Buzzer/LED indicators via GPIO or transistor driver.** Small LEDs typically draw a few milliamps through a current-limiting resistor and can be driven directly from a GPIO pin. A buzzer, particularly a louder piezo or electromagnetic type, may exceed a safe direct-drive current and should go through a small transistor driver stage, following the same pattern used for the motor but at a smaller scale.

**Floor display via I2C or parallel interface.** A small character or segment display is typically connected either over **I2C** (two shared signal lines, SDA and SCL, plus power and ground — economical on pins, common on breakout modules with an onboard I2C backpack) or a **parallel interface** (several data lines plus control lines — faster and simpler in software, but consumes more GPIO pins). For a pin-constrained design like the tabletop lift, I2C is usually the more practical classroom choice, and this trade-off (pin count vs. interface complexity) is worth stating explicitly in the design rationale.

## Level 4 — Advanced Considerations

- **EMI and motor noise coupling into sensors.** A DC motor's brushes and PWM switching generate electrical noise across a wide frequency range. On a densely wired breadboard prototype, this noise can couple into nearby sensor lines (especially long, unshielded wires to floor sensors or an analog obstacle sensor), producing spurious readings or false triggers. Mitigations include keeping motor wiring physically separated from sensor wiring, adding decoupling capacitors near the motor driver, using twisted-pair or shielded cable for longer sensor runs, and filtering noisy analog readings in firmware (e.g., averaging or median filtering) as a second line of defense — not a substitute for good wiring practice.

- **Why professional designs use dedicated motor-control hardware.** Beyond simple H-bridge breakout boards, production-grade motor control often uses MCUs with **dedicated motor-control peripherals** — advanced timer blocks capable of generating complementary PWM with programmable dead-time, or specialized motor-driver ICs with integrated current sensing, stall detection, and thermal shutdown. These exist because motor control has demanding, safety-relevant real-time requirements (precise commutation timing, fault response in microseconds) that a general-purpose superloop and a basic driver breakout board cannot guarantee.

- **Thermal considerations.** Driver ICs and switching transistors dissipate power as heat proportional to the current they switch and their on-resistance. A driver IC that is adequate at low, intermitent load can overheat and enter thermal shutdown — or be damaged — if run near its rated current continuously, particularly on a small breakout board with no heatsink. Datasheet current ratings usually distinguish a peak/pulsed rating from a continuous rating; classroom builds frequently under-appreciate this distinction.

- **Reliability and connector quality.** A breadboard prototype relies on friction-fit connections that can work loose from vibration (a real risk with a moving cabin) — a subtle but common source of "intermittent fault" symptoms that are far harder to diagnose than a hard failure. Production designs use soldered joints, locking connectors, and strain relief precisely to eliminate this failure mode.

- **Scalability from prototype to certified product.** A classroom prototype's ad-hoc wiring — breadboards, jumper wires, a driver breakout board bought off the shelf — is appropriate for learning and demonstration but is not comparable to a certified industrial control panel, which must meet requirements such as documented schematics and bills of materials, rated and labeled wiring, enclosure and creepage/clearance standards, redundant safety circuits with certified components (e.g., safety relays meeting specific standards), and formal testing and certification against the standards referenced in Chapter 8. Recognizing this gap explicitly — "this prototype teaches the principles; a certified product must additionally satisfy X" — is itself a learning outcome, not a caveat to skip past.

## Learning activity

**Required discussion question:** Explain why a motor should not be connected directly to a microcontroller pin. Your answer must address, specifically: (1) the current-limit mismatch between GPIO output capability and typical motor stall current, (2) the back-EMF hazard created when an inductive load's current is interrupted, and (3) the lack of electrical isolation between the load and the sensitive logic circuitry when there is no separate driver stage. A correct answer identifies all three failure mechanisms, not just one.

**Hardware observation activity:** Obtain (or view clear photographs of) a small DC motor driver breakout board, such as an H-bridge module. Without powering it, identify and label: the **input logic pins** (the small number of pins meant to connect to an MCU's GPIO/PWM outputs), the **motor output pins** (the pins meant to connect to the motor leads), and the **power input pins** (the separate connections for logic supply and motor supply, and ground). Trace, as best you can from the board's markings or datasheet, which output pins correspond to which input logic combination, and identify any components on the board that appear to be flyback diodes or decoupling capacitors.

---

### Teaching Note

- **How to introduce the topic**: Start from the Level 1 analogy — a small hand versus a strong helper — and immediately ground it in a number: state a typical GPIO current limit (a few tens of milliamps) next to a typical small motor's stalled current (often well over an amp), so the mismatch is not abstract but a concrete "that's 50-100x too much" comparison.
- **Classroom analogy**: The remote-control toy car from Level 1 works well because nearly every student has direct experience with one; extend it by asking "where in the toy car is the equivalent of the H-bridge?" (the receiver/driver circuit inside the car body, not the remote).
- **Common misunderstanding**: Students very often assume any GPIO pin can drive any load "a little," and that a motor will simply run "weaker" if underpowered rather than the pin failing outright. Correct this explicitly: the pin does not gracefully limit current: exceeding its rating damages the output driver transistor, sometimes destroying the pin permanently while leaving the rest of the MCU seemingly functional (a particularly confusing failure mode worth naming directly).
- **Live demonstration guidance**: Do **not** physically demonstrate a motor destroying a GPIO pin live — this destroys hardware for a one-time visual effect and is not worth the cost or the safety risk of exposed shorted connections. Instead: (1) show a burned-out or previously sacrificed demonstration board so students can see the physical damage without causing it live, or (2) use a circuit simulator (e.g., a free SPICE-based tool) to show the current spike a motor's back-EMF produces on switch-off, with and without a flyback diode present, side by side.
- **Questions to ask during teaching**: "If this GPIO pin can supply 20 mA and this motor needs 800 mA to start, what happens to the missing current?" "Why does the flyback diode do nothing during normal running, only at switch-off?" "Why is a hardware relay cutoff necessary for e-stop if we already have a GPIO interrupt handling it?"
- **How to assess understanding**: Ask each student to explain, unprompted, why the e-stop in this design has two independent paths (interrupt and relay) rather than one, in their own words, and to state what could go wrong with only the software path. This directly tests whether they have internalized the "do not depend on firmware alone" safety principle from Chapter 8 as applied to a specific circuit.
- **How to simplify further for beginners**: Drop the H-bridge and driver-IC internals entirely and just show a labeled breakout board photo with three groups circled: "small wires from the brain" (logic in), "big wires to the muscle" (motor out), "separate battery for the muscle" (power in) — no transistor-level detail required at this level.
- **How advanced students can extend the activity**: Have them design, on paper or in a simulator, a simple protection circuit for a relay coil driven by a single transistor (transistor, flyback diode, base resistor, coil), correctly orienting the diode, and then predict — with a rough calculation — the peak voltage the transistor would see if the diode were omitted or reverse-connected.

---

**Next:** Chapter 12 completes the case study with two full firmware implementations, a testing plan, and standards/references.
