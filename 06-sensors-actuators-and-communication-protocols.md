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

**Common sensor types** (inputs), including several directly relevant to the lift case study previewed later in this series:
- **IR/photoelectric sensors** — detect the presence or absence of an object by interrupting or reflecting a beam of light; commonly used for floor detection or door-obstruction detection.
- **Magnetic/Hall-effect sensors** — detect the presence of a magnet without physical contact; useful for detecting a car's position at a floor level with high reliability and no mechanical wear.
- **Limit switches** — simple mechanical switches that trigger when a moving part reaches a physical limit; often used as a hard backup for floor-position or travel-limit detection.
- **Load cells** — measure force or weight using a strain gauge, converting mechanical deformation into a small analog voltage; used for overload sensing.
- **Ultrasonic/IR obstacle sensors** — measure distance to a nearby object using sound or light time-of-flight; used for object or person detection near a moving door or platform.

**Common actuator types** (outputs):
- **DC motors** — convert electrical energy into continuous rotary motion; simple, cheap, need a driver stage for speed and direction control.
- **Stepper motors** — move in precise, discrete angular steps; excellent for position control without a feedback sensor, at the cost of more complex driving circuitry.
- **Servo motors** — a motor plus built-in gearing and feedback control, commanded directly by a PWM signal to move to a specific angle.
- **Relays** — electrically controlled mechanical (or solid-state) switches, used to control higher-power or higher-voltage loads from a low-power microcontroller pin.
- **Buzzers** — convert an electrical signal into an audible tone, commonly used for alerts and warnings.
- **LEDs and 7-segment/LCD displays** — provide visual feedback, from a single status light to full alphanumeric readouts.

**Electrical interfacing basics** — the bridge between the microcontroller's logic-level world and the physical world:
- **GPIO (General Purpose Input/Output)** — the simplest interface: a pin read or written as a digital 1 or 0, used for buttons, switches, LEDs, and relay control signals.
- **ADC (Analog-to-Digital Converter)** — converts a continuously varying analog voltage (from a load cell, a potentiometer, or an analog temperature sensor) into a digital number the processor can use.
- **PWM (Pulse-Width Modulation)** — rapidly switches a digital pin on and off at a fixed frequency, varying the proportion of "on" time to approximate an analog effect; used to control motor speed, LED brightness, and servo position.
- **Why a motor cannot be driven directly from a GPIO pin** — a microcontroller pin can typically source or sink only a few tens of milliamps at the chip's logic voltage (often 3.3V), while even a small DC motor can draw hundreds of milliamps to several amps at startup, and can generate back-EMF (a voltage spike produced by the motor's own magnetic field collapsing when current is switched off) that can destroy the pin's output transistor. A driver stage — a transistor, MOSFET, relay, or dedicated motor-driver IC, typically paired with a flyback diode to absorb back-EMF — is always required between a GPIO/PWM signal and a real motor. Chapter 11 covers driver-stage design in detail.

**Communication protocols** allow the microcontroller to exchange data with sensors, displays, and other microcontrollers over a small number of wires, using an agreed timing and framing scheme.

| Protocol | Wiring | Typical speed | Typical use | Pros / cons |
|---|---|---|---|---|
| UART | 2 wires (TX, RX), point-to-point | Tens of kbps to ~1 Mbps | Simple point-to-point links, debug consoles, GPS modules | Pro: simple, no shared clock needed. Con: only connects two devices, no built-in addressing |
| I2C | 2 wires (SDA, SCL), shared bus, multiple devices | Up to 400 kbps standard, 1-3.4 Mbps fast modes | Connecting multiple low-speed sensors/displays on one bus | Pro: many devices on few wires, built-in addressing. Con: slower, more complex bus arbitration, limited cable length |
| SPI | 4 wires (MOSI, MISO, SCK, CS), one CS line per device | Several Mbps to tens of Mbps | High-speed sensors, displays, SD cards, flash memory | Pro: fast, simple protocol. Con: needs an extra chip-select wire per device, no built-in addressing |
| CAN | 2 wires (differential pair), multi-drop bus | Up to 1 Mbps (classic CAN) | Automotive and industrial control networks, robust multi-node systems | Pro: excellent noise immunity, built-in error detection, multi-master. Con: more complex controller hardware, lower raw speed than SPI |
| Modbus | Typically over RS-485 (2 wires) or TCP/Ethernet | Depends on physical layer, commonly tens of kbps over RS-485 | Industrial automation, PLCs, building management systems | Pro: simple, extremely widely supported in industrial equipment. Con: dated protocol design, limited security features |

## Level 3 — Engineering Application

In a real system design, the choice of sensor, actuator, and protocol is never made in isolation — it is made against the full set of tasks the microcontroller must perform at once, and against the wiring budget available on the board.

Consider the tabletop automated lift case study used throughout this series (reminder: this is an educational prototype only, not designed to carry people, never to be connected to a real passenger or goods lift, and not a certified commercial lift controller). A realistic block-level design might use Hall-effect sensors at each floor level for primary position detection (reliable, no mechanical wear), backed up by mechanical limit switches at the top and bottom of travel as a hard safety boundary. A small load cell under the platform could simulate overload detection, feeding an ADC channel. An IR or ultrasonic sensor at the door could simulate obstruction detection before the door closes. On the output side, a DC gear motor (through a proper driver stage, never directly from a GPIO pin) would move the car, a small servo or a second DC motor would operate the door, an LED bank would show floor-indicator lights, and a buzzer would sound for arrival and warning events.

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
