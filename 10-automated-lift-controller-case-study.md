# Chapter 10: Automated Lift Controller Case Study

## Chapter learning outcomes

By the end of this chapter, students should be able to:

- **Design** a basic automated-lift prototype at block-diagram and component level, listing every sensor, actuator, and control element and the role each plays.
- **Identify** basic safety risks in an embedded electromechanical system and propose mitigations appropriate to a non-load-bearing teaching model.
- **Select** appropriate low-voltage construction materials and mechanical mechanisms for a tabletop lift, justifying the choice with explicit trade-offs.
- **Map** each physical component of the prototype back to the input → process → output model (Chapter 1) and to the sensor/actuator/protocol categories introduced in Chapter 6.

## Mandatory disclaimer

> **This is a classroom and laboratory prototype. It is intended to demonstrate embedded system concepts. It is not intended to carry people. It must not be connected to or used with a real passenger lift. It is not a certified commercial lift controller.**

This disclaimer applies to everything in this chapter and to the firmware chapters that follow it (Chapters 11 and 12). It is repeated, not merely linked, because it is the single most important sentence in this part of the series.

## Level 1 — Simple Understanding

Think about the last time you rode a lift in an office, a hospital, or a shopping mall. You stood outside a set of doors, pressed a button with an up or down arrow, and waited. When the lift arrived, the doors opened, you stepped in, pressed the button for your floor, and the doors closed. A short while later, the doors opened again at your floor. From where you stood, the lift looked simple: press a button, wait, arrive.

Behind that simplicity sits a real embedded system: sensors that know where the cabin is, motors that move it, a controller that decides what to do next, and several layers of safety equipment you never see, whose only job is to make sure the doors never close on someone and the cabin never moves when it shouldn't.

The project in this chapter is a **scaled-down teaching model** of that idea — closer to a toy or a science-fair model than to a real lift. A small cabin, about the size of a matchbox or a small toy car, rides up and down a short vertical track built on a tabletop. Push buttons stand in for the floor buttons you would press in a real building. Small sensors tell the controller which floor the cabin has reached. A microcontroller — the same kind of small computer discussed throughout this series — reads those buttons and sensors, decides what the cabin should do, and drives a small motor and a small door mechanism accordingly.

Nothing about this project is designed to carry weight, hold a person, or operate at building scale. Its entire purpose is to let a student build, wire, and program a working miniature version of the *logic* a real lift uses, so that the concepts — not the passenger-carrying hardware — can be learned safely on a desk.

## Level 2 — Technical Understanding

This chapter defines the physical and functional scope of the case study that Chapters 11 (hardware design and circuit integration) and 12 (firmware) build directly on top of. Everything specified here is deliberately small, low-voltage, and non-load-bearing.

**Default configuration: a 4-floor tabletop lift.** This chapter adopts a **4-floor prototype** as the reference design used throughout the rest of the series, because four floors is the smallest number that meaningfully exercises multi-floor request logic (a cabin sitting at floor 2 with pending requests both above and below it, direction persistence, and so on) without adding unnecessary mechanical height or cost. A **3-floor version is a valid, simpler variant** — it reduces track length, wiring, and the number of position sensors by 25%, and is a reasonable starting point for a first build or a shorter lab session, at the cost of not exercising the "requests on both sides" logic as thoroughly. Everything described below applies equally to a 3-floor build; only the floor count changes.

The prototype consists of the following components:

- **Lift cabin.** A small scaled model car, box, or 3D-printed enclosure that rides along a vertical guide (a rail, rod, or track). It is the single moving part that represents the passenger compartment of a real lift, and every sensor and actuator in the system exists either to move it, to know where it is, or to control access to it.

- **Floor-selection push buttons.** Two distinct sets exist, and the distinction matters both mechanically and in firmware. **Cabin buttons** are mounted on a small panel inside (or on top of) the cabin itself, one per floor, and represent a passenger already inside the lift choosing a destination. **Call buttons** are mounted outside the shaft at each floor, one per floor (or one up/one down pair on intermediate floors), and represent a passenger outside the lift requesting that the cabin come to them. The controller must merge both sources of request into a single travel plan — this distinction is revisited in the firmware design in Chapter 12.

- **Floor-position sensors.** These tell the controller which floor the cabin currently occupies. Three approaches are viable: (1) one **magnetic (Hall-effect) sensor per floor**, triggered by a small magnet mounted on the cabin as it passes — contactless and cheap, but only tells the controller "cabin is at floor N," not its position between floors; (2) **mechanical limit switches**, one per floor, physically tripped by the cabin — simple and very reliable as a definitive position confirmation, at the cost of mechanical wear over many cycles; (3) a **rotary encoder** on the drive motor or pulley, which tracks continuous position and can in principle report a floor position anywhere along the track, at the cost of needing a homing/calibration routine and being vulnerable to drift or slip if the mechanism ever loses traction. The reference build in this chapter (below) combines Hall-effect sensors for floor detection with limit switches at the very top and bottom as hard end-stops.

- **Motor-driven cabin mechanism.** The physical means by which the cabin moves vertically. This is discussed in detail in the "Constructing the Physical Model" section below; in outline, a small DC gear-motor or stepper motor drives the cabin via a timing belt or a lead screw.

- **Motor-driven or servo-based door.** A small servo motor (or a small DC motor with a simple linkage) opens and closes a miniature door on the cabin. A servo is generally the better choice here specifically because it offers built-in position control through a simple PWM interface, well suited to the short, repeatable open/close travel a door needs.

- **Floor display.** A 7-segment display or a small LCD/OLED panel shows the current floor the cabin is at (or moving to), giving the "passenger" (in practice, the student operating or observing the demo) the same at-a-glance feedback a real lift's floor indicator provides.

- **Emergency-stop button.** A dedicated, unmissable button that, when pressed, immediately halts all cabin motion regardless of what else the controller is doing. This is the **highest-priority input** in the entire system — no other button, sensor reading, or timer is allowed to override it. Its design and handling are treated in depth in Chapter 8's safety material, which this chapter's prototype is built to demonstrate rather than replace.

- **Obstacle sensor.** An infrared (IR) break-beam or small ultrasonic sensor mounted at the door opening, used to detect an object (a finger, a pencil, a hand) in the doorway and prevent the door from closing on it — a miniature, teaching-scale analogue of the safety edges and light curtains used on real lift doors.

- **Overload simulation.** Because this is a non-load-bearing model, there is no meaningful way to weigh "passengers." Instead, an **overload condition is simulated**, using one of: a dedicated push-button labelled "overload" that a student presses to represent "too many passengers," an IR break-beam counter that increments a simulated occupancy count each time an object passes through the door, or (for a more advanced build) a small load cell under the cabin floor that responds to a token weight. Whichever method is used, triggering it should cause the controller to refuse to move and signal the condition, mirroring how a real lift's overload sensor behaves.

- **LEDs and buzzer indicators.** Status LEDs (for example, direction-of-travel, door-open, and fault indicators) and a small buzzer provide immediate, low-cost feedback for normal operation, door-obstruction events, overload conditions, and emergency-stop activation.

- **Microcontroller development board.** The prototype's control unit. As concluded in Chapter 5, an **STM32 Nucleo board is the primary recommendation** for this project, chosen for its timer/PWM/GPIO capacity and strong motor-control peripheral support; an **ESP32** is a reasonable alternative if the build is extended with a wireless floor-status dashboard, and an **RP2040**-based board is a reasonable lower-cost alternative for a first pass with fewer peripherals. That analysis is not repeated here — see Chapter 5 for the full comparison and reasoning.

### What this prototype is — and is not

- This is a classroom and laboratory prototype.
- It is intended to demonstrate embedded system concepts.
- It is not intended to carry people.
- It must not be connected to or used with a real passenger lift.
- It is not a certified commercial lift controller.

## Level 3 — Engineering Application

Chapter 1 introduced the **input → process → output** model as the frame for describing any embedded system, and Chapter 6 organized the physical parts of a system into sensors, actuators, and communication/protocol elements. The lift prototype is a direct, concrete instance of both frameworks, and walking through it component by component shows why each part exists from a systems-engineering point of view rather than treating the parts list as arbitrary.

**Inputs (sensors and switches).** The cabin and call buttons, the floor-position sensors, the emergency-stop button, the obstacle sensor, and the overload-simulation input are all **inputs** in the Chapter 1 sense: they are how the system perceives the world and receives commands. In Chapter 6's sensor categories, the floor-position sensors (Hall-effect or limit switch) and the obstacle sensor (IR or ultrasonic) are classic digital/analog sensing elements, while the push buttons are the simplest possible digital inputs — but the emergency-stop button, despite being electrically identical to a push button, is functionally different: it must be treated in firmware and (ideally) in hardware as an interrupt-driven, highest-priority signal, not polled on the same schedule as a floor-request button. This distinction is why Chapter 8's safety material exists as a separate topic from ordinary input handling.

**Processing (the microcontroller and its logic).** The microcontroller is the **process** stage: it reads every input, maintains the system's current state (which floor the cabin is at, which direction it is travelling, whether the doors are open, whether any request is pending), decides what to do next according to the lift's control logic, and drives the outputs accordingly. This is precisely the same role the microcontroller plays in every other example used earlier in the series — the lift project simply gives that role a large enough set of inputs and outputs to be genuinely interesting to design and debug.

**Outputs (actuators and indicators).** The cabin-lift motor, the door motor/servo, the floor display, the status LEDs, and the buzzer are all **outputs** in the Chapter 1 sense — the means by which the system acts on the physical world and communicates status back to a human. In Chapter 6's actuator categories, the cabin motor and door mechanism are motion actuators (requiring motor drivers or H-bridges, discussed further in Chapter 11), while the display, LEDs, and buzzer are indicator-class outputs that exist purely to communicate state, not to move anything.

**Why each component exists — a systems view.**

- The **cabin mechanism** exists because the entire premise of a lift is vertical transport; without it there is no system to control.
- The **floor-position sensors** exist because a controller cannot safely decide "stop here" without independently verifiable knowledge of where "here" is — this is the same reason real industrial motion systems rarely rely on commanded position alone (see the stepper-motor trade-off discussion below).
- The **two button sets (cabin vs. call)** exist because a real lift must reconcile two independent sources of demand — passengers already inside, and passengers waiting outside — and the request-arbitration logic this creates (which floor to serve next, in what order) is one of the more interesting firmware problems in Chapter 12.
- The **door mechanism and obstacle sensor** exist together, not separately: an automatic door without an obstruction check is a safety hazard, so in this design the door actuator and the obstacle sensor are treated as a single functional pair, never designed in isolation.
- The **overload simulation** exists to teach students that real lifts must refuse an unsafe action rather than merely warning about it — the correct response to an overload signal is to hold position and refuse to move, not to proceed cautiously.
- The **emergency-stop input** exists as the system's ultimate override, and its priority over every other input is a direct, hands-on illustration of the safety-first design principle developed fully in Chapter 8.
- The **display, LEDs, and buzzer** exist because an embedded system that cannot communicate its own state to a human operator is difficult to trust, debug, or safely operate — observability is a design requirement, not a cosmetic addition.
- The **microcontroller board choice** exists to bind all of the above together with enough GPIO, timer, and PWM channels to drive two motors, read seven-plus sensors/buttons, and run a display and buzzer simultaneously — which is exactly why Chapter 5's peripheral-count comparison, not just raw CPU speed, drove the STM32 Nucleo recommendation.

## Level 4 — Advanced Considerations

**How this differs from a real, certified lift.** A certified passenger lift is governed by product-specific safety standards (in Europe, for example, EN 81-20/EN 81-50; comparable standards exist elsewhere) that mandate redundant braking, certified overspeed governors, fail-safe door interlocks that mechanically prevent the cabin from moving with a door open, independently monitored safety circuits, regular inspection regimes, and components rated and traceable for decades of continuous, unattended, load-bearing service. This prototype has none of that certification, none of that redundancy, and none of that load-bearing capability, and is not a smaller version of a certified system — it is an entirely different class of object that happens to share the same control logic at a conceptual level.

**Safety.** Every safety behavior in this prototype — emergency stop, obstacle detection, overload refusal — is a **teaching illustration** of a principle, not a certified safety function. Chapter 8 develops the underlying material in full: fail-safe states, watchdog timers, interrupt-priority design for emergency inputs, and the general philosophy that a safety input must be able to override normal control logic under all circumstances, including software faults. Students should treat this chapter's hardware list as "here is where those Chapter 8 principles get a physical body," not as a substitute for reading Chapter 8 itself.

**Performance.** At tabletop scale, timing requirements are forgiving — a cabin moving a few tens of centimeters per second between floors a few centimeters apart tolerates control-loop latencies that would be unacceptable in, for example, a motor-control application running at several kilohertz. This is a deliberate simplification: it lets the project focus on control logic and state management rather than on hard real-time performance tuning, though the firmware chapters (11–12) still apply correct polling and interrupt practice throughout.

**Reliability.** Mechanical wear (limit switches, belt tension, motor brushes) is a real concern even at this small scale, and a classroom unit that is rebuilt, rewired, and reprogrammed by successive cohorts of students needs to tolerate rough handling. This favors design choices — screw terminals over soldered joints, modular sensor mounts, a motor with margin above the torque actually required — that a commercial product would not necessarily make.

**Scalability.** Nothing about this prototype's mechanical design scales to a real building. A real lift shaft is many meters tall, the cabin masses hundreds of kilograms with passengers, and the forces, motor sizing, and braking requirements change by orders of magnitude, not by simple proportion. What *does* scale from this project to real practice is the **control architecture**: state management, request arbitration, sensor fusion for position, and layered safety response are genuine professional-practice concepts, taught here at a scale a single student can build, wire, and debug on a desk in a semester.

**Industry practice.** A professional lift-controller development effort would proceed through formal requirements capture, hazard analysis (e.g., a systematic FMEA — failure modes and effects analysis), independent safety review, and regulatory certification testing before ever being installed — a process measured in months to years, not weeks. This chapter's prototype compresses that into a single-semester educational exercise specifically so students can experience the *shape* of that process (specification → component selection → hardware integration → firmware → testing) without the cost, risk, or regulatory burden of the real thing.

## Constructing the Physical Model

The prototype must be buildable safely, at low voltage, with tools reasonably available in a teaching lab or makerspace. The table below summarizes the structural materials and mechanical/sensing approaches most relevant to this build, with explicit advantages and limitations for each — no material or mechanism here is a free win, and the right choice depends on budget, tooling, and how many build cycles the unit needs to survive.

| Material / component | Advantages | Limitations |
|---|---|---|
| **Acrylic sheet** | Transparent, so internal mechanism is visible for demonstration; laser-cuttable to precise tolerances; rigid | Brittle — cracks under mechanical stress or over-tightened fasteners; more expensive than foam board |
| **Plywood** | Cheap; strong; easy to drill and screw by hand | Heavier than acrylic or foam board; less dimensionally precise than laser-cut parts; needs sanding/finishing |
| **Foam board** | Very cheap; lightweight; extremely fast to prototype and iterate with | Low structural strength; not durable across repeated builds or many open/close cycles |
| **Aluminium extrusion (e.g., 20x20 mm T-slot rail)** | Rigid; reusable across many rebuilds; T-slot makes mounting linear guides and brackets straightforward | Higher cost than sheet materials; needs basic cutting/fastening tools and slot-nut hardware |
| **Timing belt + pulleys (cabin drive)** | Smooth continuous motion; pairs well with a continuous-rotation motor and encoder-based position tracking | Requires correct belt tensioning and pulley alignment; some backlash if not tensioned properly |
| **Threaded rod / lead screw (cabin drive)** | Simple and cheap; **self-locking** — the cabin will not fall under gravity if power is removed, a genuinely safety-relevant property; pairs naturally with a stepper motor | Slower travel; more friction and wear than a belt drive; needs a stepper or geared DC motor to turn it |
| **Small DC motor** | Cheap; simple to drive with a basic H-bridge | Needs an external gearbox for usable torque; has no inherent sense of position, so it depends entirely on external encoders or limit switches for feedback |
| **Stepper motor** | Knows its position open-loop, by counting steps, without needing separate feedback; good holding torque at standstill | Can silently lose steps if mechanically obstructed — step count should still be cross-checked against floor sensors; draws more current than a comparable DC motor; needs a dedicated driver IC |
| **Servo motor** | Excellent specifically for the **door** mechanism — built-in closed-loop position control via a simple PWM signal | Limited rotation range unless a continuous-rotation or geared servo is used; generally unsuitable for the main vertical cabin drive due to limited torque and travel |
| **Magnetic (Hall-effect) sensor** | Contactless, so nothing wears out from repeated triggering; reliable; cheap | Needs a magnet mounted precisely on the cabin; a standard Hall sensor only gives binary presence detection, not continuous position, unless a linear Hall array is used |
| **Limit switch** | Simple; gives a definitive, unambiguous mechanical confirmation of position; very reliable as an end-stop or safety input | Wears mechanically over many actuation cycles; requires precise physical mounting to trigger reliably at the intended point |

**Reference build.** Balancing cost, reliability, and teaching value, this chapter recommends the following combination as the default build for the series: **aluminium-extrusion vertical rails** for a rigid, reusable frame; a **3D-printed or acrylic cabin** riding on the rails; a **timing belt driven by a small DC gear-motor** as the main lift mechanism; **Hall-effect sensors at each floor** for routine position detection, backed by **limit switches at the top and bottom** as hard mechanical end-stops; a **servo-driven door**; standard **push-buttons** for cabin and call requests; a **buzzer and status LEDs**; and a **16x2 character LCD (or a 7-segment display)** for the floor indicator — the whole assembly mounted on a **plywood base** for stability and easy remounting between lab sessions. This combination is recommended because the aluminium frame and plywood base survive repeated rebuilding by successive student cohorts, the belt-and-DC-motor drive is inexpensive and forgiving to tune, the dual Hall-effect/limit-switch sensing gives both routine position feedback and an independent safety check at the travel extremes (illustrating the "never trust a single sensor for a safety-relevant decision" principle from Chapter 8), and the servo door keeps the door subsystem simple and reliable without requiring its own gearbox or driver IC. A lead-screw drive is a reasonable substitute for the timing belt where the self-locking property is specifically wanted as a teaching point about power-loss behavior; this trade-off is discussed further, with wiring detail, in Chapter 11.

## Learning activity

**Mini design challenge — "Add a fifth floor."** Starting from the 4-floor reference design defined in this chapter, redesign the prototype to serve **five** floors instead of four. Produce a short design note (half a page to one page) that answers:

1. **Mechanical:** How much additional vertical travel does the cabin need, and does the chosen drive mechanism (belt or lead screw) and rail length still work, or does it need to be re-sized?
2. **Sensing:** How many additional floor-position sensors are required, and where exactly must they be mounted? If using Hall-effect sensors, how will you avoid false triggers between adjacent floors?
3. **Input hardware:** How many additional push buttons are required in total, counting both the cabin panel and the external call buttons? Sketch the updated button layout.
4. **Controller capacity:** Does the chosen microcontroller board still have enough free GPIO pins for the additional buttons and sensors, or does the design now need an input expander (e.g., a shift register or I/O expander IC)?
5. **Firmware:** Without yet writing code (that is the subject of Chapter 12), describe in plain language how the floor-request data structure and the "which floor to serve next" decision logic would need to change to handle five floors instead of four.

This activity deliberately touches hardware, sensing, and firmware together, because the point of the exercise is to show students that a seemingly small change ("add one more floor") has consequences across every layer of the system — exactly the kind of cross-layer thinking real embedded design requires.

---

### Teaching Note

- **How to introduce:** Open with the Level 1 analogy — ask students to describe, from memory, everything that happens between pressing a lift call button and the doors opening at their floor. Most descriptions will be incomplete (they will forget the door-obstruction check, or assume the lift "just knows" where it is). Use the gaps to motivate the component list in Level 2.
- **Classroom analogy:** Compare the prototype to a model railway or a science-fair volcano — a deliberately simplified, safe, tabletop stand-in for something much larger and more dangerous, built specifically so the underlying mechanism can be studied hands-on.
- **Common misunderstandings:** (1) Students often assume the cabin motor "knows" where it is on its own — emphasize that DC motors have no inherent position sense and stepper motors can lose steps, which is precisely why independent floor sensors exist. (2) Students often conflate the cabin and call buttons as "the same thing" — walk through a concrete scenario (someone inside pressing floor 3 while someone outside on floor 1 presses "up") to make the distinction concrete. (3) Students sometimes think the mandatory disclaimer is boilerplate — spend one minute explicitly discussing why a teaching prototype must never be scaled up or connected to real lift hardware without full engineering and regulatory review.
- **Live demonstration idea:** If a reference build is available, deliberately trigger the obstacle sensor while the door is closing, and separately press the emergency-stop button mid-travel, so students see the priority behavior (stop overrides everything) rather than just hearing about it.
- **Questions to ask in class:** "Which single component, if it failed silently, would be most dangerous in a real lift, and why?" "Why does the reference build use two different sensing methods (Hall-effect and limit switches) instead of just one?"
- **Assessing understanding:** Have students complete the "add a fifth floor" learning activity individually or in pairs, then compare answers — differences in how many GPIO pins they estimate needing, or where they place the new sensor, are good discussion material.
- **Simplifying further:** For a first-year or introductory audience, drop the overload simulation and the door-obstacle sensor, and use only two floors with a single cabin button and a single call button per floor, to teach the state-and-sensor concept without the full request-arbitration complexity.
- **Extending for advanced students:** Have them redesign the position-sensing subsystem to use a single rotary encoder instead of per-floor Hall-effect sensors, including a homing routine run at power-up, and discuss what new failure modes (e.g., missed pulses, drift) that introduces compared with the discrete-sensor approach.

---

**Next:** Chapter 11 turns this specification into a concrete hardware design — schematic-level circuit integration of the motors, sensors, display, and safety inputs defined here around the chosen microcontroller board.
