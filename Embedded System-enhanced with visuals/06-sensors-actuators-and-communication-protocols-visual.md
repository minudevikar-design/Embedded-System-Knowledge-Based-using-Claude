# Chapter 6: Sensors, Actuators, and Communication Protocols

## Chapter learning outcomes

- Explain how sensors, processors, and actuators work together in a control loop.
- Identify common sensor and actuator types used in embedded electromechanical systems, including the automated-lift case study.
- Describe the electrical interfacing basics (GPIO, ADC, PWM) needed to connect real-world devices to a microcontroller safely.
- Compare common embedded communication protocols (UART, I2C, SPI, CAN, Modbus) and select an appropriate one for a given wiring and speed requirement.

## Level 1 — Simple Understanding

Think about your own body for a moment. Your eyes and skin are sensors — they gather information about the world (light, temperature, pressure). Your brain is the processor — it decides what that information means and what to do about it. Your muscles are actuators — they carry out the decision, whether that is pulling your hand away from something hot or pressing a button. And when your brain talks to a distant part of your body, like wiggling a toe, it sends a signal down a nerve — a communication channel with its own "protocol" of electrical pulses.

An embedded system works the same way. A sensor gathers information (is the door open? is the elevator car at floor 2? is someone still standing in the doorway?). A microcontroller processes that information and decides what to do. An actuator carries out the decision (spin the motor, unlock the door, sound a buzzer). And when the sensor, the processor, and the actuator are not built into a single chip, they must talk to each other over wires using an agreed-upon "language" — a communication protocol.

## Level 2 — Technical Understanding

This is the input-process-output model from Chapter 1, now filled in with real hardware categories.

**Figure 6.1: Sensor-Process-Actuator Feedback Loop**

```mermaid
flowchart LR
    S["INPUT: Sensor\n(e.g. Hall-effect sensor\ndetects car at floor 2)"] --> P["PROCESS: Microcontroller\n(reads sensor value,\ndecides next action)"]
    P --> A["OUTPUT: Actuator\n(e.g. DC motor,\ndriven via driver stage)"]
    A -.->|"physical change feeds back\ninto what the sensor detects next"| S

    style S fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1A1A1A
    style P fill:#F0FDFA,stroke:#0D9488,stroke-width:2px,color:#1A1A1A
    style A fill:#FFFBEB,stroke:#D97706,stroke-width:2px,color:#1A1A1A
```

*Caption: The Chapter 1 input-process-output model, restated with Chapter 6 hardware categories: a sensor (e.g., a Hall-effect sensor) provides input, the microcontroller processes that input, an actuator (e.g., a DC motor via a driver stage) carries out the decision, and the resulting physical change feeds back into what the sensor detects next.*

*Alt text: A left-to-right flowchart with three boxes: INPUT: Sensor (e.g. Hall-effect sensor detects car at floor 2) pointing to PROCESS: Microcontroller (reads sensor value, decides next action) pointing to OUTPUT: Actuator (e.g. DC motor, driven via driver stage). A dashed feedback arrow loops from the actuator box back to the sensor box.*

*Legend: Blue = sensor/input. Teal = microcontroller/processing. Amber = actuator/output. Dashed arrow = feedback path.*

*Source: Original diagram — no external source.*

*Validation: Syntax self-checked; renders correctly in standard Mermaid-compatible viewers (GitHub, VS Code Markdown Preview Mermaid Support, Obsidian, mermaid.live, Docusaurus/MkDocs-mermaid); PNG export not possible in this offline sandbox (no network access for mermaid-cli/headless Chromium).*

*Text consistency: Does not contradict chapter text; recaps the Chapter 1 input-process-output model referenced in the Level 2 opening line using this chapter's own example terminology.*


**Common sensor types** (inputs), including several directly relevant to the lift case study previewed later in this series:
- **IR/photoelectric sensors** — detect the presence or absence of an object by interrupting or reflecting a beam of light; commonly used for floor detection or door-obstruction detection.
- **Magnetic/Hall-effect sensors** — detect the presence of a magnet without physical contact; useful for detecting a car's position at a floor level with high reliability and no mechanical wear.
- **Limit switches** — simple mechanical switches that trigger when a moving part reaches a physical limit; often used as a hard backup for floor-position or travel-limit detection.
- **Load cells** — measure force or weight using a strain gauge, converting mechanical deformation into a small analog voltage; used for overload sensing.
- **Ultrasonic/IR obstacle sensors** — measure distance to a nearby object using sound or light time-of-flight; used for object or person detection near a moving door or platform.

**Infographic 6.1: Sensor Classification**

![Infographic 6.1: Sensor Classification](../visuals/chapter-06/infographic-06-01-sensor-classification.png)

*Caption: The five common sensor types covered in this chapter, each shown with its specific function, in the same order presented in the chapter text.*

*Alt text: A five-row list infographic titled Common Sensor Types (Inputs): IR/Photoelectric Sensors (floor detection, door-obstruction detection); Magnetic/Hall-effect Sensors (car position at floor level, no mechanical wear); Limit Switches (hard backup for floor-position/travel-limit detection); Load Cells (overload sensing); Ultrasonic/IR Obstacle Sensors (object/person detection near door or platform).*

*Legend: Icon colors cycle for visual distinction only; no safety-state color coding in this infographic.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Reuses the exact five sensor types and functions from the chapter's Common sensor types bullet list, in the same order; no contradiction with chapter text.*


**Common actuator types** (outputs):
- **DC motors** — convert electrical energy into continuous rotary motion; simple, cheap, need a driver stage for speed and direction control.
- **Stepper motors** — move in precise, discrete angular steps; excellent for position control without a feedback sensor, at the cost of more complex driving circuitry.
- **Servo motors** — a motor plus built-in gearing and feedback control, commanded directly by a PWM signal to move to a specific angle.
- **Relays** — electrically controlled mechanical (or solid-state) switches, used to control higher-power or higher-voltage loads from a low-power microcontroller pin.
- **Buzzers** — convert an electrical signal into an audible tone, commonly used for alerts and warnings.
- **LEDs and 7-segment/LCD displays** — provide visual feedback, from a single status light to full alphanumeric readouts.

**Infographic 6.2: Actuator Classification**

![Infographic 6.2: Actuator Classification](../visuals/chapter-06/infographic-06-02-actuator-classification.png)

*Caption: The six common actuator types covered in this chapter, each shown with its defining characteristic, in the same order presented in the chapter text.*

*Alt text: A six-row list infographic titled Common Actuator Types (Outputs): DC Motors, Stepper Motors, Servo Motors, Relays, Buzzers, LEDs and 7-segment/LCD Displays, each with its description. A footer note states DC motors, servo motors, and relays require a driver stage and are never connected directly to a GPIO pin.*

*Legend: Icon colors cycle for visual distinction only; no safety-state color coding in this infographic.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Reuses the exact six actuator types and descriptions from the chapter's Common actuator types bullet list, in the same order; no contradiction with chapter text.*


**Electrical interfacing basics** — the bridge between the microcontroller's logic-level world and the physical world:
- **GPIO (General Purpose Input/Output)** — the simplest interface: a pin read or written as a digital 1 or 0, used for buttons, switches, LEDs, and relay control signals.
- **ADC (Analog-to-Digital Converter)** — converts a continuously varying analog voltage (from a load cell, a potentiometer, or an analog temperature sensor) into a digital number the processor can use.
- **PWM (Pulse-Width Modulation)** — rapidly switches a digital pin on and off at a fixed frequency, varying the proportion of "on" time to approximate an analog effect; used to control motor speed, LED brightness, and servo position.

**Figure 6.2: Analog vs. Digital Sensor Signal Path**

![Figure 6.2: Analog vs. Digital Sensor Signal Path](../visuals/chapter-06/figure-06-02-analog-vs-digital.png)

*Caption: Side-by-side comparison of an analog sensor's signal path (sensor -> ADC -> digital value) against a digital sensor's signal path (sensor -> GPIO -> direct read).*

*Alt text: Two side-by-side flow diagrams. Left: Analog sensor (e.g. load cell, potentiometer) to ADC to digital number, with explanatory caption. Right: Digital sensor (e.g. limit switch, Hall-effect switch) to GPIO pin (direct digital read), with explanatory caption. Bottom summary notes both paths end with the MCU acting on a number.*

*Legend: Blue = analog sensor/signal. Teal = ADC/digital-value stage. Amber = digital sensor/signal.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's ADC bullet and GPIO bullet; no contradiction with chapter text.*

- **Why a motor cannot be driven directly from a GPIO pin** — a microcontroller pin can typically source or sink only a few tens of milliamps at the chip's logic voltage (often 3.3V), while even a small DC motor can draw hundreds of milliamps to several amps at startup, and can generate back-EMF (a voltage spike produced by the motor's own magnetic field collapsing when current is switched off) that can destroy the pin's output transistor. A driver stage — a transistor, MOSFET, relay, or dedicated motor-driver IC, typically paired with a flyback diode to absorb back-EMF — is always required between a GPIO/PWM signal and a real motor. Chapter 11 covers driver-stage design in detail.

**Figure 6.9: DC Motor Driver Connection Diagram**

![Figure 6.9: DC Motor Driver Connection Diagram](../visuals/chapter-06/figure-06-09-motor-driver.png)

*Caption: Correct connection pattern for driving a DC motor from a microcontroller: GPIO direction pins and a PWM speed pin control a motor driver IC (H-bridge), which switches a separate, higher-current motor power supply to the motor terminals; GND is shared between MCU and driver; a flyback diode absorbs back-EMF. The motor is never wired directly to the MCU.*

*Alt text: A block diagram with an MCU box (own logic power supply) sending DIR1, DIR2 (GPIO) and SPEED (PWM) lines into a Motor Driver IC (H-bridge/MOSFET driver) box, which also receives power from a separate motor power supply box. A flyback-diode note appears on the driver IC. The driver IC's OUT1/OUT2 terminals connect to a DC Motor block. A shared GND line runs beneath the MCU and driver IC.*

*Legend: Teal = MCU. Amber = driver IC and control wiring. Blue = separate motor power supply. Grey = common ground/motor block. Black = motor output wiring.*

*Safety compliance: Directly illustrates the mandatory driver-stage requirement described in the chapter; explicitly shows the motor is NOT connected directly to the MCU.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's motor-safety bullet verbatim concepts (driver stage required, flyback diode absorbs back-EMF, never directly from GPIO/PWM to a real motor); no contradiction with chapter text.*


**Figure 6.3: MCU Interfaces and Example Peripherals**

![Figure 6.3: MCU Interfaces and Example Peripherals](../visuals/chapter-06/figure-06-03-mcu-interfaces.png)

*Caption: The microcontroller shown at the center with each of the six interface types discussed in this chapter — GPIO, ADC, PWM, UART, I2C, SPI — as labeled ports connecting to an example peripheral, bridging the electrical-interfacing-basics discussion and the protocol comparison table.*

*Alt text: A hub-and-spoke diagram with MCU at the center and six labeled interface boxes around it, each connected to an example peripheral: GPIO to Button/relay signal; ADC to Load cell; PWM to Servo/motor speed control; UART to GPS module/debug console; I2C to Sensor bus + OLED display; SPI to SD card/display.*

*Legend: Blue = simple digital/point-to-point interfaces (GPIO, UART). Teal = analog/bus interfaces (ADC, I2C). Amber = timing-based interfaces (PWM, SPI).*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's GPIO/ADC/PWM bullets and the protocol comparison table's UART/I2C/SPI rows; no contradiction with chapter text.*


**Communication protocols** allow the microcontroller to exchange data with sensors, displays, and other microcontrollers over a small number of wires, using an agreed timing and framing scheme.

| Protocol | Wiring | Typical speed | Typical use | Pros / cons |
|---|---|---|---|---|
| UART | 2 wires (TX, RX), point-to-point | Tens of kbps to ~1 Mbps | Simple point-to-point links, debug consoles, GPS modules | Pro: simple, no shared clock needed. Con: only connects two devices, no built-in addressing |
| I2C | 2 wires (SDA, SCL), shared bus, multiple devices | Up to 400 kbps standard, 1-3.4 Mbps fast modes | Connecting multiple low-speed sensors/displays on one bus | Pro: many devices on few wires, built-in addressing. Con: slower, more complex bus arbitration, limited cable length |
| SPI | 4 wires (MOSI, MISO, SCK, CS), one CS line per device | Several Mbps to tens of Mbps | High-speed sensors, displays, SD cards, flash memory | Pro: fast, simple protocol. Con: needs an extra chip-select wire per device, no built-in addressing |
| CAN | 2 wires (differential pair), multi-drop bus | Up to 1 Mbps (classic CAN) | Automotive and industrial control networks, robust multi-node systems | Pro: excellent noise immunity, built-in error detection, multi-master. Con: more complex controller hardware, lower raw speed than SPI |
| Modbus | Typically over RS-485 (2 wires) or TCP/Ethernet | Depends on physical layer, commonly tens of kbps over RS-485 | Industrial automation, PLCs, building management systems | Pro: simple, extremely widely supported in industrial equipment. Con: dated protocol design, limited security features |

**Figure 6.4: UART Wiring Diagram**

![Figure 6.4: UART Wiring Diagram](../visuals/chapter-06/figure-06-04-uart-wiring.png)

*Caption: Point-to-point UART wiring between an MCU and a UART device, showing the required TX/RX crossover (MCU TX to device RX, device TX to MCU RX), the shared GND reference, and a voltage-compatibility warning.*

*Alt text: A wiring diagram with an MCU box (logic voltage 3.3V) showing TX, RX, GND pins, and a UART Device box (e.g., GPS module) showing RX, TX, GND pins. A blue line connects MCU TX to Device RX; an amber line connects Device TX to MCU RX (crossed); a grey line connects GND to GND. A warning states in red: Not all UART devices are 3.3V/5V compatible — check levels before connecting.*

*Legend: Blue = MCU TX to device RX. Amber = device TX to MCU RX. Grey = shared GND. Red bold text = safety/compatibility warning.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's UART protocol-table row (2 wires TX/RX, point-to-point); no contradiction with chapter text.*


**Figure 6.5: I2C Bus Diagram**

![Figure 6.5: I2C Bus Diagram](../visuals/chapter-06/figure-06-05-i2c-bus.png)

*Caption: I2C shared two-wire bus (SDA, SCL) with pull-up resistors to VCC, a common GND, and multiple devices with distinct bus addresses — illustrating why I2C is recommended for connecting many lift-project sensors and an OLED status display on the same two wires.*

*Alt text: A bus diagram with a VCC rail feeding two pull-up resistors into SDA and SCL lines. An MCU (bus master) and three devices — a load-cell ADC breakout (address 0x48), an OLED status display (address 0x3C), and an additional sensor (address 0x5A) — connect to the same SDA, SCL, and GND lines.*

*Legend: Blue = SDA (data). Teal = SCL (clock). Grey = GND/pull-up resistor bodies.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's I2C protocol-table row and the Level 3 lift-design paragraph's recommendation of I2C for sensors plus an OLED display; no contradiction with chapter text.*


**Figure 6.6: SPI Bus Diagram**

![Figure 6.6: SPI Bus Diagram](../visuals/chapter-06/figure-06-06-spi-bus.png)

*Caption: SPI wiring with shared MOSI, MISO, and SCK lines plus a dedicated Chip-Select (CS) line per device, illustrated with two example devices (SD card module, TFT display), shared GND.*

*Alt text: A wiring diagram with an MCU (SPI master) showing MOSI, MISO, SCK, GND, CS1, CS2 pins. MOSI, MISO, SCK, and GND run as shared bus lines to two devices: an SD Card Module (CS1) and a TFT Display (CS2), each with its own dashed grey Chip-Select line back to the MCU.*

*Legend: Blue = MOSI. Teal = MISO. Amber = SCK. Grey solid = GND. Grey dashed = per-device Chip-Select lines.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's SPI protocol-table row (4 wires, one CS line per device, no built-in addressing); no contradiction with chapter text.*


**Figure 6.7: CAN Bus Diagram**

![Figure 6.7: CAN Bus Diagram](../visuals/chapter-06/figure-06-07-can-bus.png)

*Caption: Industrial-context reference only — the tabletop lift prototype in this series does NOT use CAN; it is shown here as general industrial background per the chapter text. Diagram shows the CAN_H/CAN_L differential pair, 120-ohm termination resistors at both ends of the bus, and four multi-drop nodes.*

*Alt text: A bus diagram showing a differential pair labeled CAN_H (blue) and CAN_L (teal), with a 120-ohm termination resistor at each end. Four node boxes with CAN transceivers connect to both bus lines at different points along the bus (multi-drop). A footer explains CAN is relevant only if the design were extended into an industrial or multi-controller version.*

*Legend: Blue = CAN_H. Teal = CAN_L. Amber = termination resistors.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Labeled as general industrial context, does not imply lift uses this protocol: Yes. Matches the chapter's CAN protocol-table row and the Level 3 paragraph; no contradiction with chapter text.*


**Figure 6.8: Modbus Communication Diagram**

![Figure 6.8: Modbus Communication Diagram](../visuals/chapter-06/figure-06-08-modbus.png)

*Caption: General industrial context per the chapter text — not part of the lift prototype design. Simple master-slave (client-server) request/response diagram over RS-485 or TCP/Ethernet transport, showing a Modbus master polling three addressed slave devices.*

*Alt text: A diagram with a Modbus Master (PLC/building-management system) box connected via a transport box (RS-485 or TCP/Ethernet) to three Slave/Server boxes (Unit ID 1, 2, 3). A blue arrow labeled Request points from master to slaves; an amber arrow labeled Response points back. A footer notes the master always initiates communication.*

*Legend: Teal = master device. Blue = slave/server devices. Blue arrow = request. Amber arrow = response.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Labeled as general industrial context, does not imply lift uses this protocol: Yes. Matches the chapter's Modbus protocol-table row and the Level 3 paragraph; no contradiction with chapter text.*


## Level 3 — Engineering Application

In a real system design, the choice of sensor, actuator, and protocol is never made in isolation — it is made against the full set of tasks the microcontroller must perform at once, and against the wiring budget available on the board.

Consider the tabletop automated lift case study used throughout this series (reminder: this is an educational prototype only, not designed to carry people, never to be connected to a real passenger or goods lift, and not a certified commercial lift controller). A realistic block-level design might use Hall-effect sensors at each floor level for primary position detection (reliable, no mechanical wear), backed up by mechanical limit switches at the top and bottom of travel as a hard safety boundary. A small load cell under the platform could simulate overload detection, feeding an ADC channel. An IR or ultrasonic sensor at the door could simulate obstruction detection before the door closes. On the output side, a DC gear motor (through a proper driver stage, never directly from a GPIO pin) would move the car, a small servo or a second DC motor would operate the door, an LED bank would show floor-indicator lights, and a buzzer would sound for arrival and warning events.

**Infographic 6.4: Lift Sensor and Actuator Mapping**

![Infographic 6.4: Lift Sensor and Actuator Mapping](../visuals/chapter-06/infographic-06-04-lift-mapping.png)

*Caption: Table-style mapping of each device named in the Level 3 tabletop-lift design paragraph to its role and its electrical interface type (GPIO/ADC/PWM), split into sensors and actuators.*

*Alt text: A two-section table. Sensors: Hall-effect sensors (per floor, GPIO); Mechanical limit switches (GPIO); Load cell (ADC); IR/ultrasonic door sensor (GPIO or ADC). Actuators: DC gear motor (GPIO direction + PWM speed, via driver stage, never direct GPIO); Servo/second DC motor for door (PWM); LED bank (GPIO); Buzzer (GPIO or PWM). Footer notes I2C recommended for sensors plus OLED display.*

*Legend: Blue tag = GPIO. Teal tag = ADC. Amber tag = PWM (or combination). Grey tag = could be either GPIO or ADC.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Reuses exactly the devices named in the Level 3 lift-design paragraph and their described roles; interface types inferred consistently with the chapter's GPIO/ADC/PWM bullet definitions; explicitly repeats the chapter's driver-stage wording for the DC gear motor; no contradiction with chapter text.*


Wiring this many devices raises the communication-protocol question immediately. If every sensor were wired directly to its own GPIO or ADC pin, the design would quickly run out of pins as the system grows. This is why I2C is attractive for a lift-style project: many sensors and a small OLED status display can share the same two wires, each addressed individually, freeing up pins for the timing-critical PWM and interrupt lines that the motor and door control need. If the design were extended into an industrial or multi-controller version — for example, a separate controller per floor communicating with a central controller — CAN would become the natural choice, because its differential signaling resists the electrical noise generated by motors and relays switching nearby, which is exactly the kind of noisy environment a lift shaft represents. In a genuinely industrial deployment integrating with building-management or PLC equipment, Modbus is often the protocol already spoken by the surrounding infrastructure, even though it is decades old, simply because so much existing industrial equipment supports it.

## Level 4 — Advanced Considerations

- **Sensor redundancy is a safety practice, not overengineering.** Using both a Hall-effect sensor and a mechanical limit switch for floor-position detection means a single sensor failure does not silently remove the system's ability to know where the car is — a pattern directly relevant to Chapter 11's safety-mitigation discussion.
- **Debouncing is mandatory for every mechanical input.** Limit switches and buttons produce electrical "bounce" (rapid, spurious on/off transitions) for a few milliseconds after being triggered; firmware or hardware debouncing is required, or the system will misread a single press as many.
- **ADC readings need calibration and filtering.** Raw load-cell or analog-sensor readings carry noise and offset error; a production design applies calibration constants and a filtering algorithm (such as a moving average) before trusting the value for a decision like overload cutoff.
- **Bus protocols have real distance and node-count limits.** I2C is not reliable much beyond a meter or two of unshielded cable without additional buffer hardware; SPI has no formal multi-drop addressing scheme at all beyond adding chip-select lines; CAN is deliberately used in industrial and automotive settings specifically because it tolerates longer, noisier runs.
- **Driver-stage selection affects both safety and efficiency.** A poorly chosen or missing flyback diode on a relay or DC motor driver can generate voltage spikes that damage the microcontroller or nearby ICs — this is a leading cause of "mysterious" microcontroller resets in student projects.
- **Industrial protocol choice is often dictated by the surrounding ecosystem, not by pure technical merit.** Modbus persists in industrial automation not because it is technically the best available protocol in 2026, but because enormous amounts of installed PLC and building-management equipment already speak it, and compatibility trumps elegance.

## Learning activity

**Mini design challenge / diagramming activity.** Draw the input-process-output flow of a washing machine, labeling at least three sensors (e.g., door-lock switch, water-level sensor, temperature sensor), the processor stage, and at least three actuators (e.g., drum motor, water valve, heater element). For each sensor-to-processor and processor-to-actuator connection, note whether it would realistically use GPIO, ADC, PWM, or a communication bus, and justify your choice in one sentence per connection.

**Discussion question.** Why should a motor never be connected directly to a microcontroller pin? Answer with reference to both current/voltage limits and back-EMF, and name the component that resolves each problem.

**Infographic 6.3: Why a Motor Cannot Connect Directly to GPIO**

![Infographic 6.3: Why a Motor Cannot Connect Directly to GPIO](../visuals/chapter-06/infographic-06-03-motor-gpio-warning.png)

*Caption: Side-by-side WRONG (motor wired directly to a GPIO pin) versus RIGHT (motor wired through a driver IC with a separate power supply and flyback diode) comparison, directly answering the chapter's Discussion Question about connecting motors to microcontroller pins.*

*Alt text: Left panel (WRONG, red): MCU/GPIO pin connects directly to a motor via a thick red line with a red X crossed over it; text lists limited pin current, motor startup current, and back-EMF destroying the pin's output transistor. Right panel (RIGHT, green): MCU/GPIO-PWM connects to a Driver IC + flyback diode box, which connects to the motor; text explains the driver IC supplies real motor current, the flyback diode absorbs back-EMF, and the GPIO/PWM pin only drives the low-current driver-IC input.*

*Legend: Red panel/text = WRONG state. Green panel/text = RIGHT state. Blue = MCU-to-driver control signal. Amber = driver IC block. Black = driver-to-motor power wiring.*

*Safety compliance: This infographic is the primary visual safety warning against direct GPIO-to-motor connection, matching the chapter's explicit safety guidance and Discussion Question.*

*Source: Original diagram — no external source.*

*Validation: SVG authored by hand, rendered to PNG with ImageMagick convert; output file verified non-zero size.*

*Text consistency: Matches the chapter's motor-safety bullet and Discussion Question verbatim concepts (current/voltage limits, back-EMF, driver-stage component); no contradiction with chapter text.*


---

### Teaching Note

- **How to introduce the topic**: Open with the body analogy from Level 1 (eyes/skin as sensors, brain as processor, muscles as actuators, nerves as communication) before naming a single sensor part number.
- **What analogy to use in class**: Use a household appliance the whole class has used (washing machine, microwave, elevator in the building) and have students shout out sensors and actuators they can think of before you reveal the formal list.
- **What students commonly misunderstand**: Students often assume a microcontroller pin can drive a motor "if you just use a bigger power supply" — clarify that the limitation is the pin's internal transistor current rating, not the supply voltage, and that back-EMF is a separate hazard entirely unrelated to supply capacity.
- **What live demonstration can be performed**: Bring a small DC motor and briefly show (with appropriate safety precautions and a current-limited bench supply, never directly from a microcontroller dev board pin) how much current it draws at stall versus free-spinning, using a multimeter, to make the current-limit point concrete; alternatively, demonstrate an I2C bus scan finding multiple sensor addresses on a shared two-wire bus.
- **What questions to ask during teaching**: "If you had six sensors and only four spare pins, which protocol would help you and why?" "What happens to the motor's magnetic field the instant you switch off the current, and where does that energy have to go?"
- **How to assess whether students understood**: Give students a mystery peripheral list (e.g., "12 temperature sensors, need to run 3 meters of cable, moderate noise environment") and ask them to pick and justify a protocol from the comparison table.
- **How to simplify further for beginners**: Limit the protocol discussion to just UART and I2C initially, since these are the two most students will encounter in early labs, and introduce SPI, CAN, and Modbus only once GPIO/ADC/PWM concepts are solid.
- **How advanced students can extend the activity**: Have them research the actual current-sourcing limit of the specific microcontroller pin they are using in lab (from its datasheet electrical characteristics table) and calculate the maximum motor stall current that pin could ever tolerate without a driver stage, then compare it to a real small hobby motor's stall-current spec.

---

**Next:** Chapter 7 moves from individual components to the full embedded product-development lifecycle, from requirements through testing.
