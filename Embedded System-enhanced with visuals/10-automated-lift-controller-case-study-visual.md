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

**Figure 10.1: Tabletop Lift System Overview**

![Figure 10.1: Tabletop Lift System Overview](../visuals/chapter-10/figure-10-01-tabletop-lift-overview.png)

*Caption: Simple labeled outline of the whole tabletop assembly — cabin, vertical rail, four labeled floor levels, controller box, and base. Tabletop educational prototype only — not intended to carry people.*

*Legend: Conceptual diagram — Not to scale.*

*Alt text: Side-view outline diagram of a small lift: a vertical rail between two floor markers, four dashed floor lines labeled Floor 0 (Ground) through Floor 3, a cabin box at one floor, a controller box connected by wiring, and a base labeled plywood/aluminium-extrusion base.*

**Figure 10.2: Lift Operating-Sequence Flowchart**

```mermaid
flowchart TD
    A["Passenger presses call button\n(outside, at a floor)\nor cabin button (inside)"] --> B["Controller schedules\nthe request"]
    B --> C["Cabin travels toward\nrequested floor"]
    C --> D["Floor sensor confirms\ncabin has arrived"]
    D --> E["Door opens\n(DOOR_OPENING to DOOR_OPEN)"]
    E --> F{"Obstacle detected\nin doorway?"}
    F -->|Yes| G["Hold door open,\nwait for obstacle to clear"]
    G --> F
    F -->|No| H["Passenger enters / exits"]
    H --> I["Door closes\n(DOOR_CLOSING)"]
    I --> J["Controller ready\nfor next request"]
    J --> A

    classDef normal fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A;
    classDef decision fill:#FEF3E2,stroke:#D97706,stroke-width:2px,color:#1A1A1A;
    class A,B,C,D,E,H,I,J normal;
    class F,G decision;
```

*Caption: Normal-use walkthrough: a call or cabin button is pressed, the cabin travels and arrives, the door opens, an obstacle check runs before closing, the passenger enters/exits, the door closes, and the controller is ready for the next request. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Flowchart beginning with a button press, proceeding through scheduling, travel, arrival, door opening, an obstacle-detected decision loop, passenger entry/exit, door closing, and back to ready-for-next-request.*

## Level 2 — Technical Understanding

This chapter defines the physical and functional scope of the case study that Chapters 11 (hardware design and circuit integration) and 12 (firmware) build directly on top of. Everything specified here is deliberately small, low-voltage, and non-load-bearing.

**Default configuration: a 4-floor tabletop lift.** This chapter adopts a **4-floor prototype** as the reference design used throughout the rest of the series, because four floors is the smallest number that meaningfully exercises multi-floor request logic (a cabin sitting at floor 2 with pending requests both above and below it, direction persistence, and so on) without adding unnecessary mechanical height or cost. A **3-floor version is a valid, simpler variant** — it reduces track length, wiring, and the number of position sensors by 25%, and is a reasonable starting point for a first build or a shorter lab session, at the cost of not exercising the "requests on both sides" logic as thoroughly. Everything described below applies equally to a 3-floor build; only the floor count changes.

The prototype consists of the following components:

**Figure 10.3: Full Automated-Lift Block Diagram**

![Figure 10.3: Full Automated-Lift Block Diagram](../visuals/chapter-10/figure-10-03-full-block-diagram.png)

*Caption: The most detailed figure in this chapter: seven input sources (including the emergency-stop input), the STM32 Nucleo-class controller with its seven internal sub-blocks (request scheduler, state machine, safety manager, motor controller, door controller, display manager, alarm manager), six outputs (including the hardware motor-power cutoff relay), and five feedback paths reporting back into the controller. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue arrows = inputs into controller; teal arrows = controller outputs; amber band = feedback paths; red-outlined boxes = safety-relevant elements.*

*Alt text: Block diagram with a column of seven input boxes on the left, a large central controller box containing seven sub-blocks, a column of six output boxes on the right, and an amber feedback band at the bottom with five feedback labels looping back into the controller.*

- **Lift cabin.** A small scaled model car, box, or 3D-printed enclosure that rides along a vertical guide (a rail, rod, or track). It is the single moving part that represents the passenger compartment of a real lift, and every sensor and actuator in the system exists either to move it, to know where it is, or to control access to it.

- **Floor-selection push buttons.** Two distinct sets exist, and the distinction matters both mechanically and in firmware. **Cabin buttons** are mounted on a small panel inside (or on top of) the cabin itself, one per floor, and represent a passenger already inside the lift choosing a destination. **Call buttons** are mounted outside the shaft at each floor, one per floor (or one up/one down pair on intermediate floors), and represent a passenger outside the lift requesting that the cabin come to them. The controller must merge both sources of request into a single travel plan — this distinction is revisited in the firmware design in Chapter 12.

**Infographic 10.1: Call Button vs Cabin Button**

![Infographic 10.1: Call Button vs Cabin Button](../visuals/chapter-10/infographic-10-01-call-vs-cabin-button.png)

*Caption: The distinction between the two button sets: a Hall call button (mounted outside the shaft, one per floor) summons the cabin to that floor, while a cabin button (mounted inside the cabin, one per floor) selects a destination once a passenger is already inside. The controller merges both into a single travel plan. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue column = call button (outside); teal column = cabin button (inside).*

*Alt text: Two-column comparison infographic: left column "Hall Call Button" listing its outside mounting, who presses it, and its meaning; right column "Cabin Button" listing its inside mounting, who presses it, and its meaning; a shared amber note below about merging both into one travel plan.*

- **Floor-position sensors.** These tell the controller which floor the cabin currently occupies. Three approaches are viable: (1) one **magnetic (Hall-effect) sensor per floor**, triggered by a small magnet mounted on the cabin as it passes — contactless and cheap, but only tells the controller "cabin is at floor N," not its position between floors; (2) **mechanical limit switches**, one per floor, physically tripped by the cabin — simple and very reliable as a definitive position confirmation, at the cost of mechanical wear over many cycles; (3) a **rotary encoder** on the drive motor or pulley, which tracks continuous position and can in principle report a floor position anywhere along the track, at the cost of needing a homing/calibration routine and being vulnerable to drift or slip if the mechanism ever loses traction. The reference build in this chapter (below) combines Hall-effect sensors for floor detection with limit switches at the very top and bottom as hard end-stops.

**Figure 10.4: Floor-Sensor Positioning (Side View)**

![Figure 10.4: Floor-Sensor Positioning (Side View)](../visuals/chapter-10/figure-10-04-sensor-positioning.png)

*Caption: Side view of the rail showing where a Hall-effect floor sensor is physically mounted relative to a floor stop (triggered by a magnet on the cabin), with a limit switch shown as an independent hard end-stop at the bottom of travel. Tabletop educational prototype only — not intended to carry people.*

*Legend: Teal = Hall-effect sensing element; red = limit-switch end-stop (mechanical backup).*

*Alt text: Side-view diagram of a rail section showing a cabin with a magnet aligned to a Hall-effect sensor mounted on the rail at floor-stop height, and a limit switch mounted lower as a bottom end-stop.*

**Figure 10.5: Four-Floor Floor-Sensor Layout**

![Figure 10.5: Four-Floor Floor-Sensor Layout](../visuals/chapter-10/figure-10-05-four-floor-sensor-layout.png)

*Caption: Front/side view of the reference 4-floor prototype with four clearly labeled floor levels (Floor 0 Ground through Floor 3), each carrying one Hall-effect sensor (generic pins A0-A3), plus top and bottom limit switches as end-stops. Tabletop educational prototype only — not intended to carry people.*

*Legend: Teal boxes = per-floor Hall-effect sensors; red boxes = limit-switch end-stops.*

*Alt text: Vertical rail diagram with four evenly spaced floor lines labeled Floor 0 through Floor 3, each with a small teal sensor marker labeled S, and red limit-switch markers at the very top and bottom.*

- **Motor-driven cabin mechanism.** The physical means by which the cabin moves vertically. This is discussed in detail in the "Constructing the Physical Model" section below; in outline, a small DC gear-motor or stepper motor drives the cabin via a timing belt or a lead screw.

**Figure 10.6: Cabin Movement Mechanism (Generic)**

![Figure 10.6: Cabin Movement Mechanism (Generic)](../visuals/chapter-10/figure-10-06-cabin-movement-mechanism.png)

*Caption: Generic motor -> drive-mechanism -> cabin chain that works for either a timing-belt or lead-screw implementation, with floor-position sensors independently confirming actual cabin position. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue = motor; amber = drive mechanism (belt or screw, either applies); teal = independent position-feedback path.*

*Alt text: Left-to-right block diagram: Motor box, arrow to Drive-mechanism box (timing belt or lead screw), arrow to a Cabin-on-rail illustration, with a dashed teal feedback arrow from the rail's floor sensors back to the motor stage.*

- **Motor-driven or servo-based door.** A small servo motor (or a small DC motor with a simple linkage) opens and closes a miniature door on the cabin. A servo is generally the better choice here specifically because it offers built-in position control through a simple PWM interface, well suited to the short, repeatable open/close travel a door needs.

- **Floor display.** A 7-segment display or a small LCD/OLED panel shows the current floor the cabin is at (or moving to), giving the "passenger" (in practice, the student operating or observing the demo) the same at-a-glance feedback a real lift's floor indicator provides.

- **Emergency-stop button.** A dedicated, unmissable button that, when pressed, immediately halts all cabin motion regardless of what else the controller is doing. This is the **highest-priority input** in the entire system — no other button, sensor reading, or timer is allowed to override it. Its design and handling are treated in depth in Chapter 8's safety material, which this chapter's prototype is built to demonstrate rather than replace.

- **Obstacle sensor.** An infrared (IR) break-beam or small ultrasonic sensor mounted at the door opening, used to detect an object (a finger, a pencil, a hand) in the doorway and prevent the door from closing on it — a miniature, teaching-scale analogue of the safety edges and light curtains used on real lift doors.

- **Overload simulation.** Because this is a non-load-bearing model, there is no meaningful way to weigh "passengers." Instead, an **overload condition is simulated**, using one of: a dedicated push-button labelled "overload" that a student presses to represent "too many passengers," an IR break-beam counter that increments a simulated occupancy count each time an object passes through the door, or (for a more advanced build) a small load cell under the cabin floor that responds to a token weight. Whichever method is used, triggering it should cause the controller to refuse to move and signal the condition, mirroring how a real lift's overload sensor behaves.

- **LEDs and buzzer indicators.** Status LEDs (for example, direction-of-travel, door-open, and fault indicators) and a small buzzer provide immediate, low-cost feedback for normal operation, door-obstruction events, overload conditions, and emergency-stop activation.

- **Microcontroller development board.** The prototype's control unit. As concluded in Chapter 5, an **STM32 Nucleo board is the primary recommendation** for this project, chosen for its timer/PWM/GPIO capacity and strong motor-control peripheral support; an **ESP32** is a reasonable alternative if the build is extended with a wireless floor-status dashboard, and an **RP2040**-based board is a reasonable lower-cost alternative for a first pass with fewer peripherals. That analysis is not repeated here — see Chapter 5 for the full comparison and reasoning.

**Figure 10.7: Physical Model — Front View**

*(This figure is a generated illustration — see the production-ready image-generation prompt in `visuals/chapter-10/image-prompt-10-07-physical-model-front-view.md`. Not yet rendered.)*

*Caption: Front view of the recommended tabletop lift prototype, showing the four floor levels, cabin, drive mechanism, and controller enclosure. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Front-view photograph-style illustration of a small 4-floor tabletop lift prototype on a workbench, with a matchbox-sized cabin on a vertical rail, four labeled floor levels, a visible drive mechanism, a small controller enclosure, and a prominent red emergency-stop button.*

**Figure 10.8: Physical Model — Side View**

*(This figure is a generated illustration — see the production-ready image-generation prompt in `visuals/chapter-10/image-prompt-10-08-physical-model-side-view.md`. Not yet rendered.)*

*Caption: Side view of the same reference prototype, showing the drive mechanism running the full height of the rail. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Side-view photograph-style illustration of the same tabletop lift prototype, showing the vertical rail, the drive mechanism (belt or lead screw) running its full height, the motor at the base, and the cabin attached mid-travel via a bracket.*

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

**Figure 10.9: High-Level State-Machine Diagram**

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> MOVING_UP: floor request above current floor
    IDLE --> MOVING_DOWN: floor request below current floor

    MOVING_UP --> DOOR_OPENING: target floor sensor reached
    MOVING_DOWN --> DOOR_OPENING: target floor sensor reached
    MOVING_UP --> SENSOR_FAULT: move timeout
    MOVING_DOWN --> SENSOR_FAULT: move timeout

    DOOR_OPENING --> DOOR_OPEN: door-open complete
    DOOR_OPENING --> SENSOR_FAULT: door timeout

    DOOR_OPEN --> DOOR_CLOSING: dwell timeout or new request, obstacle clear
    DOOR_OPEN --> OBSTACLE_WAIT: obstacle detected before closing

    OBSTACLE_WAIT --> DOOR_CLOSING: obstacle clears / retry succeeds
    OBSTACLE_WAIT --> OBSTACLE_WAIT: obstacle still present, retry

    DOOR_CLOSING --> IDLE: door-close complete
    DOOR_CLOSING --> OBSTACLE_WAIT: obstacle re-detected while closing
    DOOR_CLOSING --> OVERLOAD_FAULT: overload input active
    DOOR_CLOSING --> SENSOR_FAULT: door timeout

    IDLE --> OVERLOAD_FAULT: overload input active
    OVERLOAD_FAULT --> IDLE: overload input released (returns to previous safe state)

    IDLE --> EMERGENCY_STOP: e-stop pressed
    MOVING_UP --> EMERGENCY_STOP: e-stop pressed
    MOVING_DOWN --> EMERGENCY_STOP: e-stop pressed
    DOOR_OPENING --> EMERGENCY_STOP: e-stop pressed
    DOOR_OPEN --> EMERGENCY_STOP: e-stop pressed
    OBSTACLE_WAIT --> EMERGENCY_STOP: e-stop pressed
    DOOR_CLOSING --> EMERGENCY_STOP: e-stop pressed
    OVERLOAD_FAULT --> EMERGENCY_STOP: e-stop pressed
    SENSOR_FAULT --> EMERGENCY_STOP: e-stop pressed
    EMERGENCY_STOP --> IDLE: manual reset

    note right of EMERGENCY_STOP
        E-stop is checked unconditionally
        every loop, before the state
        machine runs, from ANY state.
    end note

    note right of SENSOR_FAULT
        Move/door timeout routes here.
        Requires manual reset to clear.
    end note
```

*Caption: The exact 10-state lift finite state machine as implemented by Chapter 12's firmware (enum LiftState): IDLE, MOVING_UP, MOVING_DOWN, DOOR_OPENING, DOOR_OPEN, OBSTACLE_WAIT, DOOR_CLOSING, OVERLOAD_FAULT, EMERGENCY_STOP, SENSOR_FAULT. The emergency-stop button transitions to EMERGENCY_STOP from any state and is checked unconditionally every loop, before the state machine runs. Tabletop educational prototype only — not intended to carry people.*

*Alt text: State diagram with 10 named states and labeled transitions, including every state's outgoing arrow to EMERGENCY_STOP, IDLE branching to MOVING_UP/MOVING_DOWN on requests, MOVING_UP/DOWN to DOOR_OPENING on arrival, DOOR_OPENING to DOOR_OPEN, DOOR_OPEN to DOOR_CLOSING or OBSTACLE_WAIT, DOOR_CLOSING back to IDLE or to OVERLOAD_FAULT/OBSTACLE_WAIT/SENSOR_FAULT, and EMERGENCY_STOP back to IDLE only via manual reset.*

**Outputs (actuators and indicators).** The cabin-lift motor, the door motor/servo, the floor display, the status LEDs, and the buzzer are all **outputs** in the Chapter 1 sense — the means by which the system acts on the physical world and communicates status back to a human. In Chapter 6's actuator categories, the cabin motor and door mechanism are motion actuators (requiring motor drivers or H-bridges, discussed further in Chapter 11), while the display, LEDs, and buzzer are indicator-class outputs that exist purely to communicate state, not to move anything.

**Figure 10.10: Input-Process-Output Mapping Diagram**

```mermaid
flowchart LR
    subgraph INPUT["INPUT"]
        direction TB
        I1["Cabin buttons"]
        I2["Floor call buttons"]
        I3["Floor-position sensors"]
        I4["Emergency-stop button"]
        I5["Obstacle sensor"]
        I6["Overload input"]
    end

    subgraph PROCESS["PROCESS"]
        direction TB
        P1["Microcontroller\n(reads inputs, holds\ncurrent state, decides\nnext action)"]
    end

    subgraph OUTPUT["OUTPUT"]
        direction TB
        O1["Cabin motor"]
        O2["Door motor/servo"]
        O3["Floor display"]
        O4["Status LEDs"]
        O5["Buzzer"]
    end

    INPUT --> PROCESS --> OUTPUT

    classDef inputStyle fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A;
    classDef processStyle fill:#F3F4F6,stroke:#1A1A1A,stroke-width:2px,color:#1A1A1A;
    classDef outputStyle fill:#E6FFFA,stroke:#0D9488,stroke-width:2px,color:#1A1A1A;
    class I1,I2,I3,I4,I5,I6 inputStyle;
    class P1 processStyle;
    class O1,O2,O3,O4,O5 outputStyle;
```

*Caption: Chapter 1's input -> process -> output model applied specifically to the lift: six input sources feeding the microcontroller (process stage), which drives five output actuators/indicators. A recap consistent with Chapter 1's original IPO diagram, not a replacement for it. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Three-column flowchart: an INPUT subgraph listing six sensor/button inputs, an arrow to a PROCESS subgraph containing one Microcontroller box, and an arrow to an OUTPUT subgraph listing five actuator/indicator outputs.*

**Why each component exists — a systems view.**

- The **cabin mechanism** exists because the entire premise of a lift is vertical transport; without it there is no system to control.
- The **floor-position sensors** exist because a controller cannot safely decide "stop here" without independently verifiable knowledge of where "here" is — this is the same reason real industrial motion systems rarely rely on commanded position alone (see the stepper-motor trade-off discussion below).
- The **two button sets (cabin vs. call)** exist because a real lift must reconcile two independent sources of demand — passengers already inside, and passengers waiting outside — and the request-arbitration logic this creates (which floor to serve next, in what order) is one of the more interesting firmware problems in Chapter 12.

**Figure 10.11: Floor-Request Handling Diagram**

```mermaid
flowchart TD
    A["New request arrives\n(cabin button or call button)"] --> B["Add floor to pending-\nrequest list"]
    B --> C{"Cabin currently\nIDLE?"}
    C -->|Yes| D["Pick nearest pending\nrequest, set direction"]
    C -->|No, already moving| E["Keep current direction;\nserve requests encountered\nalong the way first"]
    D --> F["Travel toward chosen floor"]
    E --> F
    F --> G["Arrive at a served floor\n-> remove it from\npending list"]
    G --> H{"Requests remaining\nin current direction?"}
    H -->|Yes| F
    H -->|No| I{"Requests remaining\nin opposite direction?"}
    I -->|Yes| J["Reverse direction,\nserve next nearest"]
    J --> F
    I -->|No| K["Return to IDLE,\nwait for next request"]

    classDef normal fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A;
    classDef decision fill:#FEF3E2,stroke:#D97706,stroke-width:2px,color:#1A1A1A;
    class A,B,D,E,F,G,J,K normal;
    class C,H,I decision;
```

*Caption: How multiple pending floor requests are queued and served: the cabin serves requests nearest-first in its current direction of travel before reversing to serve requests in the opposite direction, consistent with Chapter 12's request-handling approach. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Flowchart showing a new request being added to a pending list, a decision on whether the cabin is idle, direction selection, travel and arrival, removal of served requests, and decisions on whether to continue in the same direction, reverse, or return to idle.*
- The **door mechanism and obstacle sensor** exist together, not separately: an automatic door without an obstruction check is a safety hazard, so in this design the door actuator and the obstacle sensor are treated as a single functional pair, never designed in isolation.

**Figure 10.12: Door-Operation Sequence**

```mermaid
sequenceDiagram
    participant Ctrl as Controller (state machine)
    participant Servo as Door servo
    participant Obs as Obstacle sensor

    Note over Ctrl: Cabin has arrived at\nrequested floor (target reached)
    Ctrl->>Servo: Command door open (state: DOOR_OPENING)
    Servo-->>Ctrl: Door-open complete
    Ctrl->>Ctrl: Transition to DOOR_OPEN (dwell timer starts)
    Note over Ctrl: Passenger enters / exits\nduring dwell period
    Ctrl->>Obs: Check obstacle sensor before closing
    alt Obstacle detected
        Obs-->>Ctrl: Doorway blocked
        Ctrl->>Ctrl: Transition to OBSTACLE_WAIT
        Ctrl->>Obs: Re-check obstacle sensor (retry)
        Obs-->>Ctrl: Doorway clear
    else Doorway clear
        Obs-->>Ctrl: Doorway clear
    end
    Ctrl->>Servo: Command door close (state: DOOR_CLOSING)
    Servo-->>Ctrl: Door-close complete
    Ctrl->>Ctrl: Transition to IDLE
    Note over Ctrl: Tabletop educational prototype only —\nnot intended to carry people.
```

*Caption: Sequence diagram of a door cycle: request received, DOOR_OPENING, DOOR_OPEN (dwell), obstacle check, DOOR_CLOSING (or diversion to OBSTACLE_WAIT if blocked), and return to IDLE. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Sequence diagram with three lifelines — Controller, Door servo, Obstacle sensor — showing door-open command, dwell, an obstacle-check branch (blocked vs clear), door-close command, and transition back to IDLE.*

**Figure 10.13: Obstacle-Detection Workflow**

```mermaid
flowchart TD
    A["State: DOOR_CLOSING"] --> B{"Obstacle sensor\nblocked?"}
    B -->|No| C["Continue closing\nto completion"]
    C --> D["Door-close complete\n-> state: IDLE"]
    B -->|Yes| E["Transition to\nOBSTACLE_WAIT"]
    E --> F["Reverse / hold door,\nstart retry timer"]
    F --> G["Re-check obstacle\nsensor"]
    G --> H{"Obstacle\nstill present?"}
    H -->|Yes| I{"Max retries\nreached?"}
    I -->|No| F
    I -->|Yes| J["Timeout — hold in\nOBSTACLE_WAIT / alarm"]
    H -->|No| K["Obstacle clear —\nresume DOOR_CLOSING"]
    K --> A

    classDef normal fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A;
    classDef decision fill:#FEF3E2,stroke:#D97706,stroke-width:2px,color:#1A1A1A;
    classDef warn fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#1A1A1A;
    class A,C,D,E,F,G,K normal;
    class B,H,I decision;
    class J warn;
```

*Caption: What happens when the obstacle sensor is blocked during DOOR_CLOSING: transition to OBSTACLE_WAIT, retry/re-check the sensor, resume closing once clear, or hold with an alarm after the maximum number of retries is reached. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Flowchart from state DOOR_CLOSING through an obstacle-blocked decision, into OBSTACLE_WAIT with a retry loop, a max-retries decision, and either a resumed DOOR_CLOSING or a red timeout/alarm box.*
- The **overload simulation** exists to teach students that real lifts must refuse an unsafe action rather than merely warning about it — the correct response to an overload signal is to hold position and refuse to move, not to proceed cautiously.

**Figure 10.14: Overload-Simulation Workflow**

```mermaid
flowchart TD
    A["Overload input active\n(button / beam-break / load cell)"] --> B["Transition to\nOVERLOAD_FAULT"]
    B --> C["Block cabin movement"]
    B --> D["Block door-closing"]
    C --> E["Signal condition:\nLED + buzzer"]
    D --> E
    E --> F{"Overload input\nstill active?"}
    F -->|Yes| E
    F -->|No, released| G["Return to previous\nsafe state (e.g. IDLE\nor DOOR_OPEN)"]

    classDef normal fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A;
    classDef decision fill:#FEF3E2,stroke:#D97706,stroke-width:2px,color:#1A1A1A;
    classDef fault fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#1A1A1A;
    class A,G normal;
    class F decision;
    class B,C,D,E fault;
```

*Caption: What happens when the overload input becomes active: transition to OVERLOAD_FAULT, block cabin movement and door-closing, signal the condition (LED + buzzer), and return to the previous safe state once the overload input is released. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Flowchart from overload-input-active through a transition to OVERLOAD_FAULT, boxes blocking movement and door-closing, a signalling step, a decision on whether the overload input is still active, and a return to the previous safe state once released.*
- The **emergency-stop input** exists as the system's ultimate override, and its priority over every other input is a direct, hands-on illustration of the safety-first design principle developed fully in Chapter 8.

**Figure 10.15: Emergency-Stop Flowchart**

```mermaid
flowchart TD
    A["Every control-loop pass,\nbefore the state machine runs"] --> B{"E-stop button\npressed?"}
    B -->|No| C["Run state machine\nnormally"]
    C --> A
    B -->|Yes, from ANY state| D["Software path: transition\nto EMERGENCY_STOP"]
    D --> E["Cut motor outputs\n(software)"]
    B -->|Yes, in parallel| F["Hardware path: relay\ncuts motor power\nindependently of MCU\n(Ch.8 / Ch.11 dual-path design)"]
    E --> G["Activate alarm LED\n+ buzzer"]
    F --> G
    G --> H["Hold EMERGENCY_STOP —\nrequires manual reset"]
    H --> I["Manual reset performed"]
    I --> J["Return to IDLE"]

    classDef normal fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A;
    classDef decision fill:#FEF3E2,stroke:#D97706,stroke-width:2px,color:#1A1A1A;
    classDef estop fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#1A1A1A;
    class A,C normal;
    class B decision;
    class D,E,F,G,H,I,J estop;
```

*Caption: The e-stop button is checked unconditionally every control-loop pass, before the state machine runs; pressing it from ANY state triggers an immediate software transition to EMERGENCY_STOP while an independent hardware relay path also cuts motor power directly, cross-referencing Chapter 8/11's dual-path emergency-stop design. Manual reset is required to clear the fault. Tabletop educational prototype only — not intended to carry people.*

*Alt text: Flowchart showing a per-loop e-stop check, branching to normal state-machine execution if not pressed, or to a software path (transition to EMERGENCY_STOP, cut motor outputs) running in parallel with an independent hardware relay path, both feeding into alarm activation, a held EMERGENCY_STOP state, and a manual-reset return to IDLE.*
- The **display, LEDs, and buzzer** exist because an embedded system that cannot communicate its own state to a human operator is difficult to trust, debug, or safely operate — observability is a design requirement, not a cosmetic addition.
- The **microcontroller board choice** exists to bind all of the above together with enough GPIO, timer, and PWM channels to drive two motors, read seven-plus sensors/buttons, and run a display and buzzer simultaneously — which is exactly why Chapter 5's peripheral-count comparison, not just raw CPU speed, drove the STM32 Nucleo recommendation.

**Figure 10.16: Lift Hardware Architecture (Physical Wiring Groupings)**

![Figure 10.16: Lift Hardware Architecture (Physical Wiring Groupings)](../visuals/chapter-10/figure-10-16-hardware-architecture.png)

*Caption: A hardware-focused sibling of Figure 10.3, grouping I/O by physical wiring bundle around the STM32 Nucleo-class MCU, using the exact generic pin numbering from the example firmware (cabin buttons D2-D5, hall call buttons D6-D9, floor sensors A0-A3, e-stop D13, obstacle A4/overload A5, motor D10/D11, door servo D12, LEDs D22-D24, buzzer D25, floor display D26-D27). Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue = button wiring; teal = sensor/motor/servo wiring; red = emergency-stop wiring; amber = obstacle/overload/LED/buzzer wiring; grey = display wiring.*

*Alt text: Central MCU box surrounded by ten labeled wiring-group boxes (five on each side) connected by colour-coded arrows, each box naming its function and exact generic pin numbers.*

**Figure 10.17: Lift Software Architecture (Layered)**

![Figure 10.17: Lift Software Architecture (Layered)](../visuals/chapter-10/figure-10-17-software-architecture.png)

*Caption: Layered firmware architecture: main loop (checks e-stop unconditionally first) -> state machine (the 10-state LiftState machine) -> subsystem modules (motor control, door control, floor sensing, safety manager, display, alarm manager) -> hardware abstraction layer (GPIO/ADC/PWM/timers), foreshadowing Chapter 12's actual module list. Tabletop educational prototype only — not intended to carry people.*

*Legend: Red-outlined box = safety manager (highest-priority subsystem module).*

*Alt text: Vertically stacked layered diagram: Main loop box, arrow down to State machine box, arrow down to a row of six subsystem-module boxes (Motor control, Door control, Floor sensing, Safety manager, Display, Alarm manager), arrow down to a Hardware Abstraction Layer box.*

**Figure 10.18: Lift Power-Distribution Diagram**

![Figure 10.18: Lift Power-Distribution Diagram](../visuals/chapter-10/figure-10-18-power-distribution.png)

*Caption: MCU/logic supply kept separate from the motor/servo power rail, joined by a single common ground; the hardware motor-power cutoff relay sits on the motor/servo rail only, independent of the MCU, consistent with Chapter 11's power-design content and the Chapter 8/11 dual-path emergency-stop design. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue = logic supply path; amber = motor/servo supply path; red = hardware cutoff relay and its note.*

*Alt text: Two parallel supply columns (logic supply feeding MCU/sensors/logic; motor/servo rail feeding the motor H-bridge and door servo) joining a shared common-ground bar, with a red box below explaining the independent hardware cutoff relay on the motor rail.*

**Figure 10.19: Lift Communication Diagram**

![Figure 10.19: Lift Communication Diagram](../visuals/chapter-10/figure-10-19-communication-diagram.png)

*Caption: The simple point-to-point GPIO/PWM/ADC wiring actually used for the core control loop (no shared bus protocol such as I2C or CAN); an I2C character display is shown separately as a clearly labeled optional/alternative upgrade, not the current design. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue = button inputs; teal = sensor/motor/servo signal lines; red = e-stop line; amber = LED/buzzer outputs and the optional-upgrade note box.*

*Alt text: Central MCU box connected by direct point-to-point lines to six labeled I/O groups (buttons, floor sensors, e-stop, motor H-bridge, door servo, LEDs/buzzer), with a separate amber box below stating that an I2C display is an optional upgrade not part of the current design.*

## Level 4 — Advanced Considerations

**How this differs from a real, certified lift.** A certified passenger lift is governed by product-specific safety standards (in Europe, for example, EN 81-20/EN 81-50; comparable standards exist elsewhere) that mandate redundant braking, certified overspeed governors, fail-safe door interlocks that mechanically prevent the cabin from moving with a door open, independently monitored safety circuits, regular inspection regimes, and components rated and traceable for decades of continuous, unattended, load-bearing service. This prototype has none of that certification, none of that redundancy, and none of that load-bearing capability, and is not a smaller version of a certified system — it is an entirely different class of object that happens to share the same control logic at a conceptual level.

**Infographic 10.2: Educational Prototype vs Certified Lift**

![Infographic 10.2: Educational Prototype vs Certified Lift](../visuals/chapter-10/infographic-10-02-prototype-vs-certified.png)

*Caption: Two-column comparison reinforcing the chapter's own "What this prototype is — and is not" subsection and Level 4 discussion: this classroom prototype (tabletop, low-voltage, non-load-bearing, uncertified) versus a real certified lift (EN 81-20/EN 81-50 compliant, redundant braking, certified overspeed governor, fail-safe door interlocks, load-rated, professionally installed and inspected). Tabletop educational prototype only — not intended to carry people.*

*Legend: Green column = this classroom prototype; red column = a real certified lift.*

*Alt text: Two-column comparison infographic: left green column "This Classroom Prototype" listing nine bullet points about its educational, non-load-bearing, uncertified nature; right red column "A Real Certified Lift" listing eight bullet points about EN 81-20/50 compliance, redundancy, and certification; an amber note below stating it is an entirely different class of object, not a smaller certified system.*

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


**Figure 10.20: Timing-Belt Mechanism**

![Figure 10.20: Timing-Belt Mechanism](../visuals/chapter-10/figure-10-20-timing-belt-mechanism.png)

*Caption: The cabin bracket clamped to a timing belt looped over a motor pulley (top, driven by the DC gear-motor) and an idler pulley (bottom), running along guide rails — smooth continuous motion, but needing correct tensioning and pulley alignment. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue = motor pulley; grey = idler pulley; amber = cabin bracket.*

*Alt text: Vertical diagram of two pulleys connected by a looped timing belt between two guide rails, with a cabin bracket clamped to the belt at mid-height.*

**Figure 10.21: Lead-Screw Mechanism**

![Figure 10.21: Lead-Screw Mechanism](../visuals/chapter-10/figure-10-21-lead-screw-mechanism.png)

*Caption: The cabin (lead-screw nut) riding a threaded rod turned by a stepper motor at the top; the mechanism is self-locking, so the cabin will not fall under gravity if power is removed — a genuinely safety-relevant property — at the cost of slower travel than a belt drive. Tabletop educational prototype only — not intended to carry people.*

*Legend: Blue = stepper motor; dark = threaded rod; amber = cabin/nut; green box = the self-locking safety property callout.*

*Alt text: Vertical diagram of a stepper motor at the top turning a threaded rod that runs down between two guide rails, with a cabin box riding the rod at mid-height, and a green callout box stating the self-locking, no-fall-on-power-loss property.*

**Infographic 10.3: Physical Construction-Material Comparison**

![Infographic 10.3: Physical Construction-Material Comparison](../visuals/chapter-10/infographic-10-03-construction-material-comparison.png)

*Caption: Condensed table-style infographic summarizing the chapter's own materials/mechanism trade-off table — acrylic sheet, plywood, foam board, aluminium extrusion, timing belt, lead screw, small DC motor, stepper motor, servo motor, Hall-effect sensor, and limit switch — with advantages and limitations exactly as stated in the chapter, no new trade-offs invented. Tabletop educational prototype only — not intended to carry people.*

*Legend: Green column = advantages; red column = limitations.*

*Alt text: Three-column table infographic listing eleven materials/components down the left, their advantages in a green-headed middle column, and their limitations in a red-headed right column, with an amber note below about no material being a free win.*
**Reference build.** Balancing cost, reliability, and teaching value, this chapter recommends the following combination as the default build for the series: **aluminium-extrusion vertical rails** for a rigid, reusable frame; a **3D-printed or acrylic cabin** riding on the rails; a **timing belt driven by a small DC gear-motor** as the main lift mechanism; **Hall-effect sensors at each floor** for routine position detection, backed by **limit switches at the top and bottom** as hard mechanical end-stops; a **servo-driven door**; standard **push-buttons** for cabin and call requests; a **buzzer and status LEDs**; and a **16x2 character LCD (or a 7-segment display)** for the floor indicator — the whole assembly mounted on a **plywood base** for stability and easy remounting between lab sessions. This combination is recommended because the aluminium frame and plywood base survive repeated rebuilding by successive student cohorts, the belt-and-DC-motor drive is inexpensive and forgiving to tune, the dual Hall-effect/limit-switch sensing gives both routine position feedback and an independent safety check at the travel extremes (illustrating the "never trust a single sensor for a safety-relevant decision" principle from Chapter 8), and the servo door keeps the door subsystem simple and reliable without requiring its own gearbox or driver IC. A lead-screw drive is a reasonable substitute for the timing belt where the self-locking property is specifically wanted as a teaching point about power-loss behavior; this trade-off is discussed further, with wiring detail, in Chapter 11.

**Figure 10.22: Recommended Reference-Build Exploded View**

*(This figure is a generated illustration — see the production-ready image-generation prompt in `visuals/chapter-10/image-prompt-10-22-reference-build-exploded-view.md`. Not yet rendered.)*

*Caption: Exploded, labeled view of the chapter's own recommended reference build (aluminium rails, acrylic/3D-printed cabin, timing-belt DC-motor drive, Hall-effect + limit-switch sensing, servo door, plywood base). Tabletop educational prototype only — not intended to carry people.*

*Alt text: Exploded-view technical diagram of the recommended reference lift build, showing labeled parts from bottom to top: plywood base, aluminium-extrusion rails, bottom limit switch, DC gear-motor with timing belt and pulleys, Hall-effect floor sensor, acrylic cabin with servo door and button panel, status LEDs, buzzer, floor display, top limit switch, and controller enclosure.*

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
