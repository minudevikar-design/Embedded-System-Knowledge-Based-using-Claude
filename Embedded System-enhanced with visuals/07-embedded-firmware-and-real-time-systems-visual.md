# Chapter 7: Embedded Firmware and Real-Time Systems

## Chapter learning outcomes
- Interpret block diagrams, flowcharts, and state diagrams for embedded systems.
- Distinguish polling-based and state-machine/interrupt-driven firmware and choose appropriately.
- Explain why blocking operations threaten real-time responsiveness, and describe non-blocking alternatives (timers, ticks, watchdogs).
- Describe, at a conceptual level, when bare-metal firmware is sufficient and when an RTOS is warranted.

## Level 1 — Simple Understanding

Imagine a kitchen. A general-purpose computer is like a kitchen that can cook anything you ask it to, given the right recipe: pasta today, curry tomorrow, a cake next week. Firmware is different — it is like a kitchen built and permanently staffed for exactly one restaurant's menu, and nothing else. The "chef" (the microcontroller) knows only a fixed set of recipes (the firmware), memorized once, and repeats them the same way, every single time the restaurant opens.

Now imagine that chef is also a waiter who must watch the front door for customers. If the chef gets absorbed in stirring a pot for ten fixed minutes and refuses to look up no matter what, a customer who walks in during those ten minutes — or who is trying to yell "there's a fire!" — gets completely ignored. That "stuck stirring the pot" behavior is exactly the danger a blocking delay creates in real embedded systems, and it is one of the central ideas of this chapter.

## Level 2 — Technical Understanding

**Firmware** is the software permanently (or semi-permanently) embedded in a device's memory that directly controls its hardware. Unlike application software on a PC or phone — which runs under an operating system, can be closed, replaced, or run alongside dozens of other programs — firmware typically runs alone, close to the hardware, often starting the instant power is applied and running forever until power is removed. It has no user to click "quit," so it must be correct and self-managing.

**Figure 7.1: Generic Embedded Firmware Stack**

![Figure 7.1: Generic Embedded Firmware Stack](../visuals/chapter-07/figure-07-01-firmware-stack.png)

*Caption: A simplified educational stack diagram showing the conceptual layering of embedded firmware, from application logic down to physical hardware.*

*Alt text: Vertical stack diagram with eight labeled layers connected by downward arrows: Application Logic, Middleware, RTOS/Scheduler (optional layer), Hardware Abstraction Layer, Device Drivers, Board Support Package, MCU Peripherals, Physical Hardware.*

The simplest and most common firmware structure is the **superloop**, familiar to anyone who has used the Arduino `setup()`/`loop()` pattern. `setup()` runs once at power-on to initialize pins, peripherals, and variables. `loop()` then runs forever, executing the same body of code again and again for the life of the device. This structure is easy to understand and debug, which is why it dominates introductory embedded work.

**Figure 7.2: Bare-Metal Superloop Flowchart**

```mermaid
flowchart TD
    A([Power On]) --> B["setup(): runs once - initialize pins, peripherals, variables"]
    B --> C{{"loop(): runs forever"}}
    C --> D["Read inputs (buttons, sensors)"]
    D --> E["Process (apply logic/rules)"]
    E --> F["Write outputs (actuators, LEDs, motor)"]
    F --> C
```

*Caption: The Arduino-style setup()/loop() pattern: setup() runs once at power-on, then loop() repeats forever, reading inputs, processing, and writing outputs on every pass.*

*Alt text: Flowchart: Power On leads to setup() (runs once), which leads to loop() (runs forever), cycling through Read inputs, Process, Write outputs, and back to loop().*

Within that loop, I/O can be handled in two fundamentally different ways:

- **Polling** — the firmware repeatedly checks ("polls") the state of an input (a button, a sensor) inside the loop, on every pass, whether or not anything has changed. Simple, predictable, easy to trace step by step, but it wastes CPU cycles and can miss very short events if the loop is busy elsewhere.
- **Interrupt-driven I/O** — the hardware itself notifies the CPU the instant an event occurs (a pin changes state, a timer expires), pausing whatever the CPU was doing to run a short **interrupt service routine (ISR)**. This guarantees fast reaction to important or infrequent events without constant checking, at the cost of added design complexity (shared-data hazards, ISR length limits, priority handling).

**Figure 7.3: Polling vs. Interrupt-Driven I/O — Conceptual Comparison**

![Figure 7.3: Polling vs. Interrupt-Driven I/O — Conceptual Comparison](../visuals/chapter-07/figure-07-03-polling-vs-interrupt.png)

*Caption: Side-by-side comparison of polling (checking an input every loop pass) and interrupt-driven I/O (hardware notifies the CPU the instant an event occurs, pausing the main loop to run a short ISR).*

*Alt text: Two-column diagram. Left column 'Polling' shows a loop of steps: check input, input changed?, process, continue. Right column 'Interrupt-Driven' shows a main loop being paused by an event, jumping to an ISR, and returning.*

A closely related and critical concept is the **blocking delay** — functions like Arduino's `delay()` or STM32 HAL's `HAL_Delay()`. These functions make the processor sit in an empty wait-loop for a specified time, executing nothing else. During that entire interval the CPU cannot read a new button press, cannot service a sensor, cannot respond to anything, because it has no way to "half-execute" a delay and check on something else — it is a single-threaded, single-core context executing one instruction stream. The chef stirring the pot for a fixed ten minutes, no matter what, is `delay(600000)`.

**Infographic 7.1: Blocking delay() vs. Non-Blocking millis() Timing**

![Infographic 7.1: Blocking delay() vs. Non-Blocking millis() Timing](../visuals/chapter-07/infographic-07-01-blocking-vs-nonblocking.png)

*Caption: Timeline-style comparison of a blocking delay() call, which freezes all input checking for its entire duration, against a non-blocking millis()-based approach that still checks inputs on every loop iteration — directly illustrating the danger of an emergency-stop press or door-obstruction event being missed during a blocking delay.*

*Alt text: Two horizontal timeline bars. Top bar (red) represents a 3-second blocking delay with no input checks and a marked emergency-stop-press event that is MISSED. Bottom bar (green) is divided into check segments representing a non-blocking loop, with a marked emergency-stop-press event that is CAUGHT.*

The standard non-blocking alternative uses **timers and the system tick**. Instead of asking the CPU to freeze, the firmware records the current time (via a free-running hardware timer or a millisecond counter such as `millis()`), and on each pass of the loop it simply checks "has enough time elapsed since I last did X?" If not, it falls through and continues checking everything else — buttons, sensors, communication — in the same loop iteration. Nothing is ever frozen; the CPU is always available to notice an urgent event. Most real-time-capable microcontroller firmware is written this way, often combined with **hardware timer interrupts** that fire at a fixed system tick rate (e.g., every 1 ms) to drive scheduling decisions.

**Figure 7.4: Timer-Tick Workflow**

```mermaid
flowchart TD
    A["Hardware timer counts up from a clock source"] --> B["Timer overflow (reaches its max count)"]
    B --> C["Tick interrupt fires"]
    C --> D["Tick counter increment (+1)"]
    D --> E["millis()-equivalent value available to application code"]
    E -->|"Loop continues, timer keeps counting"| A
```

*Caption: How a free-running hardware timer overflow triggers a tick interrupt, which increments a tick counter, making a millis()-equivalent value available to application code.*

*Alt text: Flowchart: Hardware timer counts up, leads to Timer overflow, leads to Tick interrupt fires, leads to Tick counter increment, leads to millis()-equivalent value available to application, looping back to the timer continuing to count.*

## Level 3 — Engineering Application

When engineers design firmware for a real device, one of the first architectural decisions is how to organize the loop so it never blocks on anything longer than a few microseconds. Consider a **traffic light controller** as a clean, non-lift example before we return to the lift case study in later chapters. A traffic light cycles through states — Red, Red+Amber, Green, Amber — and each state has a defined duration and a defined next state. This is naturally modeled as a **finite state machine (FSM)**: a fixed set of *states*, *events* that can trigger a change (in this simple example, mainly "timer expired," but in a richer version also a pedestrian-crossing button), and *transitions* that say which state follows which. Drawing this as a state diagram — circles for states, labeled arrows for transitions — is often the single most useful design artifact in the whole project, because it turns "what should the firmware do" into something that can be reviewed on a whiteboard before a line of code is written. This same practice (state diagrams and flowcharts as design artifacts before implementation) is exactly what outcome 8 in this course asks you to be able to interpret and produce.

**Figure 7.5: Traffic-Light Finite-State Machine**

```mermaid
stateDiagram-v2
    [*] --> Red
    Red --> RedAmber : timer expired
    RedAmber --> Green : timer expired
    Green --> Amber : timer expired
    Amber --> Red : timer expired
    Red : Red
    RedAmber : Red + Amber
    Green : Green
    Amber : Amber
```

*Caption: The chapter's own traffic-light example modeled as a finite state machine: a four-state cycle (Red, Red+Amber, Green, Amber) where each transition is triggered by the timer expiring.*

*Alt text: State diagram with four states — Red, Red+Amber, Green, Amber — connected in a cycle by arrows labeled 'timer expired', returning from Amber back to Red.*

Now consider what happens if the traffic light firmware used `delay(30000)` to hold the green light for 30 seconds. During that delay, a pedestrian button press could not be read at all — the button would have to be held down and hope it is still down 30 seconds later, or the request would simply be lost. Replace the blocking delay with a millisecond-timestamp check, and the same loop can hold "green for 30 seconds" while still polling the pedestrian button every single pass, ready to react immediately once green's minimum time has elapsed.

This is precisely why the concept matters for the automated lift case study developed across this series. *(Reminder: the automated lift used throughout this series is a tabletop educational prototype for classroom and laboratory use only — never a real passenger/goods lift.)* Picture a lift controller that used `delay()` to hold the doors open for three seconds. During that delay, an emergency-stop button press, or an obstacle sensor detecting someone stepping into the closing doors, could be completely missed — because the CPU is stuck "stirring the pot" and not looking at any inputs. In a real system this is not just an inconvenience; it is a serious safety defect. Chapter 12 will show two full firmware implementations of the lift controller — first a simple polling version, then a state-machine/interrupt-driven version — and this chapter's concepts (superloop structure, polling vs. interrupts, blocking vs. non-blocking timing, FSMs) are exactly the toolkit needed to understand why the second version is the professionally correct one.

Finally, engineers must decide between **bare-metal** firmware (a single hand-written superloop, as described above, with no underlying operating system) and a **real-time operating system (RTOS)** such as FreeRTOS or Zephyr. An RTOS provides pre-emptive multitasking: multiple independent "tasks" (e.g., "read sensors," "drive motor," "handle communication," "watch emergency stop") each appear to run concurrently, with a scheduler deciding, many times per second, which task gets the CPU based on priority and deadlines. Bare-metal is simpler, has lower memory overhead, and is easier to verify line-by-line — appropriate for small, single-purpose devices like the lift prototype. An RTOS becomes worthwhile once a device must juggle many independent, time-critical activities (e.g., wireless communication, a user interface, and motor control all with different deadlines) where hand-managing all of that in one loop becomes unmanageable and error-prone.

**Figure 7.6: Generic RTOS Architecture**

![Figure 7.6: Generic RTOS Architecture](../visuals/chapter-07/figure-07-06-rtos-architecture.png)

*Caption: A generic RTOS architecture showing the Kernel/Scheduler at the center, coordinating Tasks (read sensors, drive motor, handle communication, watch emergency stop), Queues/Semaphores, ISRs, and an Idle task.*

*Alt text: Central Kernel/Scheduler box connected to four task boxes above (Read Sensors, Drive Motor, Handle Communication, Watch Emergency Stop) and to Queues/Semaphores, ISRs, and an Idle Task box below.*


**Figure 7.7: Bare-Metal vs. RTOS Decision Tree**

```mermaid
flowchart TD
    A["Start: choosing firmware architecture"] --> B{"Does the device juggle many independent, time-critical activities with different deadlines (e.g., wireless comms, UI, motor control)?"}
    B -->|No| C["Bare-metal superloop: simpler, lower memory overhead, easier to verify line-by-line"]
    B -->|Yes| D{"Would hand-managing all of this in one loop become unmanageable / error-prone?"}
    D -->|No| C
    D -->|Yes| E["RTOS (e.g., FreeRTOS, Zephyr): pre-emptive multitasking, priority-based scheduling"]
    C --> F["Example: lift prototype (small, single-purpose device)"]
    E --> G["Example: device needing wireless + UI + motor control concurrently"]
```

*Caption: Decision-tree matching the chapter's own guidance: if a device does not juggle many independent, time-critical activities, bare-metal is appropriate; if it does, and hand-managing them in one loop becomes unmanageable, an RTOS is warranted.*

*Alt text: Flowchart starting at 'choosing firmware architecture', branching on whether the device has many independent time-critical activities, and if so whether managing them in one loop is unmanageable, ending at either a Bare-metal superloop outcome or an RTOS outcome, each with an example.*

## Level 4 — Advanced Considerations

- **Interrupt latency and priority**: on real MCUs, interrupts are not instant — there is a fixed latency to save context and jump to the ISR, and multiple simultaneous interrupts must be prioritized; a low-priority ISR can still block a more urgent one if not designed carefully.

**Figure 7.8: Interrupt Service Routine (ISR) Execution Sequence**

```mermaid
sequenceDiagram
    participant Main as Main Loop
    participant HW as Hardware Event
    participant ISR as Interrupt Service Routine

    Main->>Main: Executing normal loop body
    HW-->>Main: Event occurs (pin change / timer)
    Note over Main,ISR: CPU saves context, pauses main loop
    Main->>ISR: Jump to ISR
    activate ISR
    ISR->>ISR: Execute short routine
    ISR-->>Main: Return (restore context)
    deactivate ISR
    Main->>Main: Resume exactly where it left off
```

*Caption: Timeline relationship between the main loop and an ISR: the main loop executes normally, a hardware event occurs, the CPU saves context and jumps to the ISR, the ISR runs its short routine, then control returns to the main loop exactly where it left off.*

*Alt text: Sequence diagram with three lanes — Main Loop, Hardware Event, Interrupt Service Routine — showing the main loop being interrupted by a hardware event, the ISR executing, and returning control to the main loop.*
- **Shared-data hazards**: variables written inside an ISR and read in the main loop (or vice versa) can be read mid-update, producing corrupted values; these must be declared `volatile` and often protected with brief critical sections (interrupts disabled) around the access.
- **Watchdog timers**: a hardware watchdog timer (WDT) is a separate counter that resets the MCU if firmware fails to "pet" (reset) it within a set interval — a safety net against firmware hangs, infinite loops, or corrupted execution; introduced conceptually here, elaborated in Chapter 8.

**Figure 7.9: Watchdog Timer Operation Flowchart**

```mermaid
flowchart TD
    A["Normal loop execution"] --> B["Periodic watchdog 'pet' / reset call"]
    B --> C{"Did the loop hang before the next pet?"}
    C -->|No, loop is healthy| A
    C -->|Yes, loop hung - no pet occurred in time| D["Watchdog timer reaches timeout"]
    D --> E["MCU reset"]
    E --> F["Safe restart into known startup state"]
    F --> A
```

*Caption: Watchdog timer operation: normal loop execution periodically 'pets' the watchdog; if the loop hangs and no pet occurs in time, the watchdog reaches timeout, forcing an MCU reset and safe restart.*

*Alt text: Flowchart: Normal loop execution leads to periodic watchdog pet, then a decision on whether the loop hung before the next pet; healthy loops continue normally, while a hang leads to watchdog timeout, MCU reset, and safe restart back into normal execution.*
- **Determinism vs. throughput**: polling wastes cycles but is perfectly predictable in timing; interrupts save cycles but add jitter and complexity — real-time-critical code (e.g., a motor control loop) is often written to have bounded, provable worst-case execution time, not just "usually fast."
- **RTOS overhead**: an RTOS consumes RAM/flash for its kernel and task stacks, adds scheduling jitter of its own, and requires the designer to reason about priority inversion and deadlocks — it is not automatically "better," only better suited to more complex concurrency needs.
- **Industry practice**: safety-critical embedded firmware (aerospace, medical, industrial) is frequently written using MISRA-C coding guidelines, static analysis, and formally reviewed state diagrams precisely because ad hoc superloops with blocking calls are a well-known root cause of field failures.

*The four diagrams below preview the concrete software-platform stacks referenced across this series — including the STM32/Arduino-class hardware discussed as teaching platforms — and bridge toward the firmware implementations built in Chapter 12. Figure 7.1 above shows the generic, vendor-neutral version of this same layered concept; the following three figures are simplified educational stack diagrams for specific platforms.*

**Figure 7.10: STM32 Software Stack**

![Figure 7.10: STM32 Software Stack](../visuals/chapter-07/figure-07-10-stm32-stack.png)

*Caption: A simplified educational stack diagram of a typical STM32 firmware stack: User Application, optional FreeRTOS, Middleware, STM32 HAL/LL Drivers, CMSIS, Board Support Package, and STM32 MCU Hardware, generated/built using STM32CubeMX and STM32CubeIDE.*

*Alt text: Vertical stack diagram with seven labeled layers for an STM32-based firmware stack, noting STM32CubeMX and STM32CubeIDE as the development tools used to generate and build this stack.*


**Figure 7.11: ESP32 Software Stack**

![Figure 7.11: ESP32 Software Stack](../visuals/chapter-07/figure-07-11-esp32-stack.png)

*Caption: A simplified educational stack diagram of a typical ESP32 firmware stack: User Application, FreeRTOS, ESP-IDF Components, HAL/Drivers, Wi-Fi and Bluetooth Stacks, and ESP32 Hardware.*

*Alt text: Vertical stack diagram with six labeled layers for an ESP32-based firmware stack.*


**Figure 7.12: Arduino Educational Stack**

![Figure 7.12: Arduino Educational Stack](../visuals/chapter-07/figure-07-12-arduino-stack.png)

*Caption: A simplified educational stack diagram of a typical Arduino firmware stack: Sketch (setup()/loop()), Arduino Core APIs, Board Core, Device Drivers, and MCU Registers/Hardware.*

*Alt text: Vertical stack diagram with five labeled layers for an Arduino-based firmware stack.*

## Learning activity

**Small coding task (pseudocode):** Sketch a polling loop that reads a push-button without using `delay()`, using `millis()`-style timing. Your pseudocode should: (1) read the button state every pass of the loop, (2) implement a simple 50 ms debounce using a stored timestamp rather than a delay, and (3) still be able to check a second input (e.g., a sensor) in the same loop iteration, proving nothing is blocked.

**Discussion question:** Why does a blocking `delay()` inside a loop make a system feel unresponsive, and where in a lift controller would that be dangerous? Name at least two specific inputs (e.g., emergency stop, door obstruction sensor) that must never be delayed behind another operation, and explain what could go wrong if they were.

---

### Teaching Note

- **How to introduce the topic**: Open by asking students to describe, in one sentence, what happens if they call someone and the phone just rings with no answering machine because the person is "busy doing one specific thing and ignoring everything else." Map that directly onto `delay()`.
- **Analogy to use in class**: The chef/waiter stuck stirring a pot from Level 1, or a receptionist who refuses to notice the phone ringing because they are filing one folder for exactly ten minutes. Both map cleanly onto "blocking operation."
- **What students commonly misunderstand**: Many beginners believe `delay()` is "free" or harmless because the code visually looks like it does nothing wrong; make explicit that during a delay the CPU is not asleep or idle in a useful sense — it is busy-looping and unable to do anything else at all.
- **Live demonstration**: On any Arduino-class board, wire a button and an LED. Show a sketch using `delay(2000)` after a different unrelated action — press the button during the delay and show the press is missed. Then rewrite using `millis()` and show the same press is now caught immediately, even while other timing continues.
- **Questions to ask during teaching**: "What is the CPU actually doing during `delay(1000)`?" "If two events need to be handled and one takes priority, how would you express that as a state diagram?" "What's the worst-case consequence of a missed interrupt versus a missed poll?"
- **How to assess understanding**: Have students, without looking at notes, explain in their own words why `HAL_Delay()` inside a lift-door-closing routine is dangerous, and have them draw (not code) a 3-4 state FSM for a simple device of their choosing (e.g., a washing machine cycle).
- **How to simplify further for beginners**: Drop the traffic-light FSM entirely and just contrast two loops side by side on a slide — one with `delay()`, one with `millis()` — and ask "which one can still notice a button press halfway through?"
- **How advanced students can extend the activity**: Ask them to add debounce, and then extend the traffic-light FSM to include a pedestrian-crossing request event, requiring a transition that can be triggered asynchronously rather than purely by timer expiry — a direct rehearsal for the interrupt-driven lift controller in Chapter 12.

---

**Next:** Chapter 8 turns to embedded system safety and reliability, covering functional-safety concepts, the standards landscape relevant to lifts, and safe-state design patterns for the tabletop prototype.
