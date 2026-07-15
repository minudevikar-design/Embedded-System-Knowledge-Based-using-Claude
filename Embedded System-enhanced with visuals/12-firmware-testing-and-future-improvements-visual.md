# Chapter 12: Firmware, Testing, and Future Improvements

> **Disclaimer (repeated from Chapters 10-11):** The automated-lift case study in this series describes a small, 4-floor tabletop **educational prototype** built from hobbyist-grade components (servo door actuator, DC/stepper cabin drive, Hall-effect or microswitch floor sensors, an Arduino/STM32-class microcontroller). It is designed to teach embedded-systems concepts. **It is not a certified product and must never be installed, adapted, or represented as suitable for a real passenger lift.** Real lift controllers are safety-critical systems governed by standards such as EN 81-20/EN 81-50 and IEC 61508-derived requirements, built and certified by qualified engineers using certified components and processes.

## Chapter learning outcomes

By the end of this chapter, you should be able to:

- **(Outcome 9)** Distinguish between polling-based and state-machine-based firmware architectures, and explain the practical consequences of each choice for responsiveness, safety, and maintainability.
- **(Outcome 12)** Create a structured test plan for an embedded control system, spanning unit, integration, system, and fault-injection levels, and execute representative test cases against real firmware.
- **(Outcome 13)** Propose and justify realistic future improvements to an embedded system, ranging from software architecture (RTOS) to connectivity (wireless dashboards) to safety posture (certified MCUs).
- Read and modify non-blocking, `millis()`-based firmware that manages timers, debouncing, and a request queue without using `delay()`.
- Explain why an emergency-stop input must be checked unconditionally on every loop iteration, and identify designs that violate this requirement.

## A note on scope

This chapter provides **two complete, independent firmware implementations** for the same lift hardware introduced in Chapters 10 and 11 (cabin drive motor, servo-actuated door, four floor buttons, four call buttons, four Hall-effect/limit-switch floor sensors, a floor display, an emergency-stop button, an IR/ultrasonic obstacle sensor, an overload-simulation input, status LEDs, and a buzzer). The goal is for students to see the *same problem* solved *two different ways*, so the trade-offs between simplicity and robustness are felt directly rather than just described.

Both versions are written in **Arduino-style C/C++** (`setup()`/`loop()`, `pinMode()`, `digitalRead()`/`digitalWrite()`, `analogRead()`, `millis()`) because that syntax is the most widely readable "pseudocode that actually compiles" available to a mixed graduate/beginner audience. Everything shown here maps directly onto STM32 HAL (`HAL_GPIO_ReadPin`, `HAL_GPIO_WritePin`, `HAL_GetTick`, `HAL_TIM_*`) or ESP-IDF (`gpio_get_level`, `gpio_set_level`, `esp_timer_get_time`) — only the API names change, not the logic. Both target the **same pin/peripheral set**, so a single wiring diagram from Chapter 10 serves both firmware versions.
**Figure 12.1: SDK/Toolchain Integration Workflow (Generic + STM32-Specific)**

![Figure 12.1: SDK/Toolchain Integration Workflow (Generic + STM32-Specific)](../visuals/chapter-12/figure-12-01-sdk-integration-workflow.png)

*Caption: Generic build/flash/debug pipeline alongside an STM32-specific CubeMX/HAL/CubeIDE/ST-Link variant, illustrating how both firmware versions map onto real toolchains as noted in this chapter's scope note.*

*Alt text: Two-lane diagram: generic source-to-serial-debug pipeline on top, STM32CubeMX-to-ST-Link pipeline below, with a note explaining the Arduino-to-HAL/ESP-IDF API mapping.*


## Part 1: Version 1 — Beginner-Friendly Polling-Based Firmware

### Purpose and audience

Version 1 is **educational and simplified**. It is intended for an initial laboratory session where students connect the hardware for the first time and want to see it move, light up, and respond — with the smallest possible mental overhead. It deliberately favors **readability and directness** over responsiveness or scalability. A first-year or self-taught student should be able to read this file top to bottom, in order, and understand exactly what happens and when, without needing to hold multiple concurrent "states" in their head at once.

Version 1 is **not** how a production lift controller — or even a well-engineered hobby project past the first lab session — should be written. Its shortcomings are the pedagogical point: students should finish this section having personally observed *why* the improvements in Version 2 exist, not just been told about them.

### Design approach

Version 1 uses one function per subsystem (`readFloorButtons()`, `moveCabinToFloor()`, `openDoor()`, `closeDoor()`, `checkObstacle()`, `updateDisplay()`), called in a straightforward sequence from `loop()`. Inputs are read with direct `digitalRead()`/`analogRead()` calls, no debounce structures, no interrupts, no `struct`-based state modeling. Motion between floors is implemented as "keep the motor running until the destination floor sensor triggers," and door dwell time is implemented with a fixed `delay()`.

**Why `delay()` is used here, and why that is a problem.** `delay()` is used because it is the single easiest way for a beginner to say "wait two seconds" — no timers, no counters, no math. But `delay()` is *blocking*: while it runs, the microcontroller executes nothing else at all. In this firmware that has real, callable-out consequences:

- **The emergency-stop button is not read while a `delay()` is in progress.** If a student presses e-stop while the cabin is mid-move or the door is mid-dwell, the press is silently ignored until the delay finishes. This is a genuine safety gap, not a cosmetic one, and Version 2 exists specifically to close it.
- **No other input is serviced either** — floor buttons, call buttons, and the obstacle sensor are all frozen for the duration of the delay.
- **Only one request can be "in flight" at a time.** If a second floor button is pressed while the cabin is already moving, it is simply lost, because the code isn't listening.
- **The system does not scale.** Adding a fifth floor, an extra sensor, or a wireless status feature means adding more sequential blocking steps, which makes an already unresponsive system worse.

### Full source code (Version 1)

**Figure 12.2: Version 1 (Polling) Firmware Flowchart**

```mermaid
flowchart TD
    A([setup: pins, Servo.attach, stopMotor, updateDisplay]) --> B([loop starts])
    B --> C{isEmergencyStopPressed?}
    C -- "yes" --> C1[handleEmergencyStop:\nstopMotor, LED_FAULT on,\nbuzzer, wait while pressed]
    C1 --> B
    C -- "no (only reached if not\ncurrently blocked below)" --> D[readFloorButtons /\nreadCallButtons]
    D --> E{requestedFloor != -1\nand != currentFloor?}
    E -- "no" --> Z[updateDisplay] --> B
    E -- "yes" --> F["moveCabinToFloor(target)\nmotor ON, then busy-wait\nwhile(sensor==LOW) -- BLOCKS,\ne-stop NOT read here"]
    F --> G["openDoor()\nservo to OPEN_ANGLE,\ndelay(500) -- BLOCKS"]
    G --> H["delay(DOOR_OPEN_DWELL_MS)\n== 3000 ms BLOCKING dwell\ne-stop NOT read here!"]
    H --> I["closeDoor()\nobstacle retry loop with\ndelay(500) per retry -- BLOCKS"]
    I --> Z

    classDef blocking fill:#FEE2E2,stroke:#DC2626,color:#1A1A1A,stroke-width:2px
    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef decision fill:#F3F4F6,stroke:#6B7280,color:#1A1A1A,stroke-width:2px
    class F,G,H,I blocking
    class A,B,D,Z normal
    class C,E decision
    class C1 blocking
```

*Caption: Flow of setup() and loop() in Version 1, with blocking delay()/busy-wait steps highlighted in red, including the BLOCKING door-open dwell.*

*Alt text: Flowchart showing setup once then loop forever: e-stop check, button reads, moveCabinToFloor busy-wait, openDoor delay, DOOR_OPEN_DWELL_MS blocking dwell, closeDoor with blocking obstacle retries.*

```cpp
/* =====================================================================
   AUTOMATED LIFT — FIRMWARE VERSION 1: BEGINNER / POLLING
   -----------------------------------------------------------------
   Educational prototype only. NOT for real passenger lifts.

   Purpose:
     A deliberately simple, readable, top-to-bottom firmware for a
     4-floor tabletop lift model. Intended for an INTRODUCTORY lab
     session, run on the very first day students wire up the model.

   What this version demonstrates:
     - Reading digital inputs (buttons, sensors)
     - Basic sequencing of motor and servo actions
     - Using delay() for simple timing

   Known limitations of this version (see Chapter 12 text):
     - Uses delay() for door dwell time -> BLOCKS all other input
       reading, including the emergency-stop button, while waiting.
     - Cabin movement polls for the destination floor sensor in a
       tight while() loop -> also blocks everything else.
     - Only one floor request can be handled at a time; a second
       button press during a move is lost.
     - No debouncing beyond a small delay.
     - No state machine, no timeouts, no watchdog.
   These limitations are intentional and are fixed in Version 2.
   ===================================================================== */

// ---------- Pin assignments (shared with Version 2's wiring) ----------
const int FLOOR_BUTTON_PIN[4]   = {2, 3, 4, 5};     // inside-cabin buttons, floors 0-3
const int CALL_BUTTON_PIN[4]    = {6, 7, 8, 9};     // hall call buttons, floors 0-3
const int FLOOR_SENSOR_PIN[4]   = {A0, A1, A2, A3}; // Hall-effect / limit switches, floors 0-3

const int MOTOR_UP_PIN      = 10;   // drives motor driver "up" input
const int MOTOR_DOWN_PIN    = 11;   // drives motor driver "down" input
const int DOOR_SERVO_PIN    = 12;   // servo signal pin for door
const int OBSTACLE_SENSOR_PIN = A4; // IR/ultrasonic obstacle sensor (digital "blocked" output)
const int OVERLOAD_PIN      = A5;   // overload-simulation button / beam-break
const int ESTOP_PIN         = 13;   // emergency-stop button (active LOW, pulled up)

const int LED_MOVING_PIN    = 22;
const int LED_DOOR_PIN      = 23;
const int LED_FAULT_PIN     = 24;
const int BUZZER_PIN        = 25;

const int DISPLAY_PIN_A     = 26;   // simplistic display: 2-bit code -> floor 0-3
const int DISPLAY_PIN_B     = 27;   // (a real project would use a 7-seg or LCD driver)

#include <Servo.h>
Servo doorServo;

// ---------- Simple global state (deliberately minimal) ----------
int currentFloor = 0;          // assume cabin starts parked at floor 0
bool doorIsOpen  = false;

const unsigned long DOOR_OPEN_DWELL_MS = 3000;   // fixed dwell time (BLOCKING)
const int DOOR_OPEN_ANGLE  = 90;
const int DOOR_CLOSED_ANGLE = 0;

// =====================================================================
// SETUP
// =====================================================================
void setup() {
  Serial.begin(9600);

  for (int i = 0; i < 4; i++) {
    pinMode(FLOOR_BUTTON_PIN[i], INPUT_PULLUP);
    pinMode(CALL_BUTTON_PIN[i], INPUT_PULLUP);
    pinMode(FLOOR_SENSOR_PIN[i], INPUT);
  }

  pinMode(MOTOR_UP_PIN, OUTPUT);
  pinMode(MOTOR_DOWN_PIN, OUTPUT);
  pinMode(OBSTACLE_SENSOR_PIN, INPUT);
  pinMode(OVERLOAD_PIN, INPUT_PULLUP);
  pinMode(ESTOP_PIN, INPUT_PULLUP);

  pinMode(LED_MOVING_PIN, OUTPUT);
  pinMode(LED_DOOR_PIN, OUTPUT);
  pinMode(LED_FAULT_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  pinMode(DISPLAY_PIN_A, OUTPUT);
  pinMode(DISPLAY_PIN_B, OUTPUT);

  doorServo.attach(DOOR_SERVO_PIN);
  doorServo.write(DOOR_CLOSED_ANGLE);

  stopMotor();
  updateDisplay();

  Serial.println("Lift Version 1 (Polling) ready.");
}

// =====================================================================
// MAIN LOOP
// -- Runs each subsystem check in turn. Because several of the
//    functions below use delay() or blocking while() loops, the
//    order in which things "appear" to happen is very literal:
//    whatever function is currently running has full control of
//    the CPU until it returns.
// =====================================================================
void loop() {
  // NOTE: this check only happens on iterations where we are NOT
  // stuck inside a blocking function below. That is exactly the
  // weakness called out in the chapter text.
  if (isEmergencyStopPressed()) {
    handleEmergencyStop();
    return;
  }

  int requestedFloor = readFloorButtons();
  if (requestedFloor == -1) {
    requestedFloor = readCallButtons();
  }

  if (requestedFloor != -1 && requestedFloor != currentFloor) {
    moveCabinToFloor(requestedFloor);
    openDoor();
    delay(DOOR_OPEN_DWELL_MS);   // <-- BLOCKING dwell; e-stop not read here!
    closeDoor();
  }

  updateDisplay();
}

// =====================================================================
// INPUT READING
// =====================================================================

// Returns the floor number (0-3) of the first pressed floor button,
// or -1 if none are pressed. Buttons are active LOW (INPUT_PULLUP).
int readFloorButtons() {
  for (int i = 0; i < 4; i++) {
    if (digitalRead(FLOOR_BUTTON_PIN[i]) == LOW) {
      delay(30);  // crude debounce: just wait a little and re-check
      if (digitalRead(FLOOR_BUTTON_PIN[i]) == LOW) {
        return i;
      }
    }
  }
  return -1;
}

// Same idea, for hall call buttons.
int readCallButtons() {
  for (int i = 0; i < 4; i++) {
    if (digitalRead(CALL_BUTTON_PIN[i]) == LOW) {
      delay(30);
      if (digitalRead(CALL_BUTTON_PIN[i]) == LOW) {
        return i;
      }
    }
  }
  return -1;
}

bool isEmergencyStopPressed() {
  return digitalRead(ESTOP_PIN) == LOW;
}

bool isOverloaded() {
  return digitalRead(OVERLOAD_PIN) == LOW;
}

// Returns true if the obstacle sensor currently reports the
// doorway is blocked.
bool checkObstacle() {
  return digitalRead(OBSTACLE_SENSOR_PIN) == HIGH;
}

// =====================================================================
// MOTOR CONTROL
// -- Movement is done by turning the motor on in the correct
//    direction and then POLLING the destination floor's sensor in
//    a tight while() loop until it triggers. This blocks everything
//    else, including the emergency stop, for the whole trip.
// =====================================================================
void moveCabinToFloor(int targetFloor) {
  if (isOverloaded()) {
    // Simple safety check: refuse to move if overloaded.
    soundBuzzer(3);
    return;
  }

  digitalWrite(LED_MOVING_PIN, HIGH);

  if (targetFloor > currentFloor) {
    digitalWrite(MOTOR_UP_PIN, HIGH);
    digitalWrite(MOTOR_DOWN_PIN, LOW);
    // Poll the destination sensor until it triggers.
    // WARNING: this while() loop does not check e-stop!
    while (digitalRead(FLOOR_SENSOR_PIN[targetFloor]) == LOW) {
      // busy-wait
    }
  } else if (targetFloor < currentFloor) {
    digitalWrite(MOTOR_UP_PIN, LOW);
    digitalWrite(MOTOR_DOWN_PIN, HIGH);
    while (digitalRead(FLOOR_SENSOR_PIN[targetFloor]) == LOW) {
      // busy-wait
    }
  }

  stopMotor();
  currentFloor = targetFloor;
  digitalWrite(LED_MOVING_PIN, LOW);
}

void stopMotor() {
  digitalWrite(MOTOR_UP_PIN, LOW);
  digitalWrite(MOTOR_DOWN_PIN, LOW);
}

// =====================================================================
// DOOR CONTROL
// =====================================================================
void openDoor() {
  // Simple obstacle check before opening is not usually necessary,
  // but we always check before CLOSING (see closeDoor()).
  doorServo.write(DOOR_OPEN_ANGLE);
  doorIsOpen = true;
  digitalWrite(LED_DOOR_PIN, HIGH);
  delay(500); // give the servo time to physically reach the open position
}

void closeDoor() {
  // Basic obstacle check: if something is in the doorway, wait and
  // re-check a few times before giving up and re-opening.
  int attempts = 0;
  while (checkObstacle() && attempts < 5) {
    soundBuzzer(1);
    delay(500); // BLOCKING wait, retry
    attempts++;
  }

  if (checkObstacle()) {
    // Still blocked after retries: give up, leave door open.
    doorServo.write(DOOR_OPEN_ANGLE);
    return;
  }

  doorServo.write(DOOR_CLOSED_ANGLE);
  doorIsOpen = false;
  digitalWrite(LED_DOOR_PIN, LOW);
  delay(500); // give the servo time to physically reach the closed position
}

// =====================================================================
// DISPLAY / FEEDBACK
// =====================================================================
void updateDisplay() {
  // Extremely simple 2-bit "display": encodes floor 0-3 on two pins.
  // A real build would drive a 7-segment display or small LCD instead.
  digitalWrite(DISPLAY_PIN_A, currentFloor & 0x01);
  digitalWrite(DISPLAY_PIN_B, (currentFloor >> 1) & 0x01);
}

void soundBuzzer(int beeps) {
  for (int i = 0; i < beeps; i++) {
    digitalWrite(BUZZER_PIN, HIGH);
    delay(150);
    digitalWrite(BUZZER_PIN, LOW);
    delay(150);
  }
}

// =====================================================================
// EMERGENCY STOP HANDLING
// -- Even though this check is imperfect (it is skipped while other
//    functions are blocking), it is included here so students can
//    see it work correctly SOMETIMES and fail to respond at OTHER
//    times -- which is exactly the lesson this version teaches.
// =====================================================================
void handleEmergencyStop() {
  stopMotor();
  digitalWrite(LED_FAULT_PIN, HIGH);
  soundBuzzer(5);
  Serial.println("EMERGENCY STOP triggered (Version 1: only if not mid-delay!)");

  // Simple lock-out: stay here until e-stop is released.
  while (isEmergencyStopPressed()) {
    // wait
  }
  digitalWrite(LED_FAULT_PIN, LOW);
}
```
**Figure 12.3: Version 1 Execution Timeline (Move + Door-Open + Door-Close)**

![Figure 12.3: Version 1 Execution Timeline (Move + Door-Open + Door-Close)](../visuals/chapter-12/figure-12-03-v1-execution-timeline.png)

*Caption: Gantt-style timeline of one Version 1 request cycle showing the blocking delay()/busy-wait segments (red) during which e-stop and other inputs cannot be read.*

*Alt text: Horizontal timeline with red blocked segments for moveCabinToFloor busy-wait, openDoor delay, the 3000ms DOOR_OPEN_DWELL_MS blocking dwell, and closeDoor obstacle retries, with a brief green responsive gap between cycles.*


### Disadvantages of this approach

- **Blocking `delay()` calls make the system unresponsive** during floor moves and door dwell — the microcontroller cannot do anything else while a `delay()` or busy-wait `while()` loop is running.
- **Emergency stop may not be checked while the code is blocked in a delay.** This is called out explicitly because it is a real safety gap in the polling design, not a stylistic weakness — Version 2 is built specifically to close it.
- **Cannot handle multiple simultaneous floor requests.** A second button press during a move is simply never read, because `readFloorButtons()` is not being called while `moveCabinToFloor()` or `closeDoor()` is running.
- **Hard to extend.** Adding a fifth floor, a second cabin, or a wireless status feature means inserting more sequential blocking code, compounding the responsiveness problem.
- **Hard to unit test.** Because behavior is entangled with real elapsed time (`delay()`) and busy-wait polling, there is no clean seam at which to substitute simulated inputs and verify outputs without physically waiting out every delay.

## Part 2: Version 2 — Advanced Non-Blocking State-Machine Firmware

### Purpose and audience

Version 2 demonstrates **better embedded software engineering practice**. It is intended for a **follow-up lab session**, after students have built and personally observed the shortcomings of Version 1 — in particular, after they have seen the emergency stop get missed during a blocking delay. Version 2 solves that problem, and several others, using a **finite state machine (FSM)** and **non-blocking timing**.

### Design approach

- **Explicit states**, modeled with a C `enum`: `IDLE`, `DOOR_OPENING`, `DOOR_OPEN`, `DOOR_CLOSING`, `MOVING_UP`, `MOVING_DOWN`, `OBSTACLE_WAIT`, `OVERLOAD_FAULT`, `EMERGENCY_STOP`, `SENSOR_FAULT`. At any instant the system is in exactly one of these states, and each state defines a small, well-understood set of allowed behaviors and transitions.
- **Non-blocking timing via `millis()`.** Instead of `delay()`, every timed operation (door dwell, servo travel time, debounce window, movement timeout) stores a "start time" and compares `millis() - startTime` against a threshold on every loop iteration. The loop never stops.
- **A simple floor-request queue.** Multiple floor requests (from both cabin buttons and hall call buttons) are recorded in a small array of "requested" flags, one per floor. The scheduling policy is deliberately simple: **serve the nearest requested floor in the cabin's current direction of travel first** (a simplified version of the classic elevator SCAN/LOOK algorithm), and if nothing remains in that direction, reverse direction and serve the nearest remaining request. This is explicitly a simplification — a production controller would also weigh boarding/alighting patterns, load, and fairness — but it is enough to teach the *concept* of request scheduling.
- **Proper time-based debouncing.** Each button is wrapped in a small debounce structure that tracks the last raw-read time and only accepts a state change after it has been stable for a fixed window (e.g., 25 ms). This is different from Version 1's "read, delay 30 ms, read again," which still blocks.
- **Timeout handling.** If a commanded move does not reach its destination floor sensor within a maximum expected time, the FSM transitions to `SENSOR_FAULT` instead of running the motor indefinitely. Door-open dwell also has a maximum timeout after which the door auto-closes (subject to the obstacle check).
- **Emergency handling.** The e-stop input is read **unconditionally at the top of `loop()`, before the state machine runs**, and on any press it immediately cuts motor outputs and forces the state to `EMERGENCY_STOP`, regardless of what state the system was previously in. On real hardware this would ideally also be wired to a hardware interrupt and/or a physical relay cutting motor power independent of firmware, as discussed in Chapter 9's safety-architecture material.
- **Overload handling.** `OVERLOAD_FAULT` is a distinct state that prevents the door from closing and the cabin from moving until the overload condition clears (e.g., the beam-break/button is released), matching how real lift overload interlocks behave conceptually.
- **Obstacle detection** blocks only the door-closing transition (`DOOR_CLOSING` cannot proceed while the obstacle sensor reports "blocked") — it does not halt the whole system the way `EMERGENCY_STOP` does, because an obstacle in the doorway is a local, recoverable condition, not a system-wide hazard.
- **Watchdog support (conceptual).** A hardware watchdog timer, once enabled, must be "petted" (reset) periodically or the MCU will reboot itself. In this design the watchdog is petted **only from the top of `loop()`**, so that if any code path ever hangs (an infinite loop, a stuck sensor read), the watchdog stops being petted and the MCU safely resets rather than freezing forever. The actual enable/pet calls are platform-specific (AVR: `wdt_enable()`/`wdt_reset()`; STM32 HAL: `HAL_IWDG_Init()`/`HAL_IWDG_Refresh()`; ESP-IDF: `esp_task_wdt_init()`/`esp_task_wdt_reset()`) — they are shown here only as clearly marked comments.
- **Modular source files (recommended for the lab package).** For readability, this chapter presents Version 2 as a single file. In an actual lab package it should be split as:
  - `main.ino` / `main.cpp` — `setup()`, `loop()`, top-level e-stop check, watchdog pet
  - `lift_fsm.h` / `lift_fsm.cpp` — state enum, transition logic
  - `inputs.h` / `inputs.cpp` — debounced button/sensor reads
  - `motor_control.h` / `motor_control.cpp` — motor driver functions
  - `door_control.h` / `door_control.cpp` — servo door functions
  - `display.h` / `display.cpp` — floor display driver
  - `safety.h` / `safety.cpp` — e-stop, overload, obstacle, watchdog helpers
- **Designed for future expansion.** Because behavior is driven by state and data (an array of requested floors, a `NUM_FLOORS` constant) rather than hard-coded sequential steps, adding a fifth floor or a wireless status-reporting task (Chapter 12's "Future improvements" section) mainly means extending constants and adding a new state or task, not rewriting the control flow.

### Full source code (Version 2)

**Figure 12.4: Version 2 State-Machine Architecture (High-Level Module View)**

![Figure 12.4: Version 2 State-Machine Architecture (High-Level Module View)](../visuals/chapter-12/figure-12-04-v2-architecture.png)

*Caption: High-level view of Version 2's loop(): watchdog pet and unconditional e-stop check first, then the switch(state) dispatcher and per-state handlers, ending in physical outputs.*

*Alt text: Block diagram: loop() to unconditional e-stop check to readAllButtons()/runStateMachine()/updateDisplay() to per-state handlers to outputs (motor, servo, LEDs, buzzer, display).*

**Infographic 12.1: Simplified SCAN Scheduling Policy**

![Infographic 12.1: Simplified SCAN Scheduling Policy](../visuals/chapter-12/infographic-12-01-scan-scheduling.png)

*Caption: Illustrates the nearest-first-in-current-direction floor-request scheduling policy from the Design approach text, showing chooseNextTarget()'s two-pass logic.*

*Alt text: Cabin at floor 0 moving up serves floor 1 then floor 3 before reversing, with explanatory boxes for the same-direction-first and nearest-overall-fallback passes.*

```cpp
/* =====================================================================
   AUTOMATED LIFT — FIRMWARE VERSION 2: ADVANCED / STATE MACHINE
   -----------------------------------------------------------------
   Educational prototype only. NOT for real passenger lifts.

   Adds over Version 1:
     - Explicit finite state machine (enum + switch)
     - Non-blocking millis()-based timers (no delay() anywhere below)
     - Floor-request queue supporting multiple pending requests
     - Time-based button debouncing
     - Move and door timeouts -> SENSOR_FAULT on failure
     - Emergency stop checked unconditionally every loop iteration
     - Dedicated OVERLOAD_FAULT state
     - Obstacle check gates DOOR_CLOSING only (not the whole system)
     - Conceptual watchdog pet from the top of loop()

   In the lab package this file should be split into:
     main.ino, lift_fsm.h/.cpp, inputs.h/.cpp, motor_control.h/.cpp,
     door_control.h/.cpp, display.h/.cpp, safety.h/.cpp
   It is kept as one file here purely for classroom readability.
   ===================================================================== */

#include <Servo.h>

// ---------- Configuration ----------
const int NUM_FLOORS = 4;

const int FLOOR_BUTTON_PIN[NUM_FLOORS] = {2, 3, 4, 5};
const int CALL_BUTTON_PIN[NUM_FLOORS]  = {6, 7, 8, 9};
const int FLOOR_SENSOR_PIN[NUM_FLOORS] = {A0, A1, A2, A3};

const int MOTOR_UP_PIN        = 10;
const int MOTOR_DOWN_PIN      = 11;
const int DOOR_SERVO_PIN      = 12;
const int OBSTACLE_SENSOR_PIN = A4;
const int OVERLOAD_PIN        = A5;
const int ESTOP_PIN           = 13;

const int LED_MOVING_PIN = 22;
const int LED_DOOR_PIN   = 23;
const int LED_FAULT_PIN  = 24;
const int BUZZER_PIN     = 25;

const int DISPLAY_PIN_A  = 26;
const int DISPLAY_PIN_B  = 27;

const int DOOR_OPEN_ANGLE   = 90;
const int DOOR_CLOSED_ANGLE = 0;

// ---------- Timing constants (all non-blocking) ----------
const unsigned long DEBOUNCE_MS         = 25;
const unsigned long DOOR_TRAVEL_MS      = 800;   // expected servo travel time
const unsigned long DOOR_OPEN_DWELL_MS  = 3000;  // normal time door stays open
const unsigned long DOOR_TIMEOUT_MS     = 8000;  // safety cap on total door-open time
const unsigned long MOVE_TIMEOUT_MS     = 6000;  // if sensor not reached -> fault
const unsigned long OBSTACLE_RETRY_MS   = 500;   // how often to re-check obstacle
const int           OBSTACLE_MAX_RETRIES = 6;

// =====================================================================
// STATE MACHINE DEFINITION
// =====================================================================
enum LiftState {
  IDLE,
  MOVING_UP,
  MOVING_DOWN,
  DOOR_OPENING,
  DOOR_OPEN,
  OBSTACLE_WAIT,
  DOOR_CLOSING,
  OVERLOAD_FAULT,
  EMERGENCY_STOP,
  SENSOR_FAULT
};

LiftState state = IDLE;
LiftState stateBeforeFault = IDLE; // remembered so we can attempt recovery

int currentFloor  = 0;
int targetFloor   = -1;      // -1 = no active target
bool floorRequested[NUM_FLOORS]; // simple request "queue" (one flag per floor)

unsigned long stateEnteredAt = 0;   // millis() timestamp when current state began
unsigned long obstacleLastCheckAt = 0;
int obstacleRetryCount = 0;

Servo doorServo;

// ---------- Debounce helper ----------
struct DebouncedInput {
  int pin;
  bool stableState;     // debounced logical state (true = pressed/active)
  bool lastRawState;
  unsigned long lastChangeAt;
};

DebouncedInput floorButtons[NUM_FLOORS];
DebouncedInput callButtons[NUM_FLOORS];

void initDebounced(DebouncedInput &d, int pin) {
  d.pin = pin;
  d.stableState = false;
  d.lastRawState = false;
  d.lastChangeAt = 0;
}

// Returns true exactly on the loop iteration where the input becomes
// newly pressed (a rising "pressed" edge), after being debounced.
bool updateDebounced(DebouncedInput &d) {
  bool raw = (digitalRead(d.pin) == LOW); // active LOW, INPUT_PULLUP
  unsigned long now = millis();

  if (raw != d.lastRawState) {
    d.lastChangeAt = now;
    d.lastRawState = raw;
  }

  bool newlyPressed = false;
  if ((now - d.lastChangeAt) >= DEBOUNCE_MS && d.stableState != raw) {
    d.stableState = raw;
    if (d.stableState) {
      newlyPressed = true;
    }
  }
  return newlyPressed;
}

// =====================================================================
// SETUP
// =====================================================================
void setup() {
  Serial.begin(9600);

  for (int i = 0; i < NUM_FLOORS; i++) {
    pinMode(FLOOR_BUTTON_PIN[i], INPUT_PULLUP);
    pinMode(CALL_BUTTON_PIN[i], INPUT_PULLUP);
    pinMode(FLOOR_SENSOR_PIN[i], INPUT);
    initDebounced(floorButtons[i], FLOOR_BUTTON_PIN[i]);
    initDebounced(callButtons[i], CALL_BUTTON_PIN[i]);
    floorRequested[i] = false;
  }

  pinMode(MOTOR_UP_PIN, OUTPUT);
  pinMode(MOTOR_DOWN_PIN, OUTPUT);
  pinMode(OBSTACLE_SENSOR_PIN, INPUT);
  pinMode(OVERLOAD_PIN, INPUT_PULLUP);
  pinMode(ESTOP_PIN, INPUT_PULLUP);
  pinMode(LED_MOVING_PIN, OUTPUT);
  pinMode(LED_DOOR_PIN, OUTPUT);
  pinMode(LED_FAULT_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(DISPLAY_PIN_A, OUTPUT);
  pinMode(DISPLAY_PIN_B, OUTPUT);

  doorServo.attach(DOOR_SERVO_PIN);
  doorServo.write(DOOR_CLOSED_ANGLE);

  stopMotor();
  updateDisplay();
  enterState(IDLE);

  // ---- Watchdog would be enabled here (platform-specific) ----
  // AVR example:      wdt_enable(WDTO_2S);
  // STM32 HAL example: HAL_IWDG_Init(&hiwdg);
  // ESP-IDF example:   esp_task_wdt_init(2, true);

  Serial.println("Lift Version 2 (State Machine) ready.");
}

// =====================================================================
// MAIN LOOP
// -- Nothing below this point ever calls delay(). Every wait is
//    expressed as "has enough time passed since stateEnteredAt?"
// =====================================================================
void loop() {
  // ---- Watchdog would be pet here, once per loop, unconditionally ----
  // AVR example:       wdt_reset();
  // STM32 HAL example: HAL_IWDG_Refresh(&hiwdg);
  // ESP-IDF example:   esp_task_wdt_reset();
  // Because this is the ONLY place the watchdog is pet, any code path
  // that hangs (an accidental infinite loop, a stuck sensor read)
  // will stop feeding the watchdog and the MCU will safely reset.

  // ---- Emergency stop: checked UNCONDITIONALLY, before anything else ----
  bool estopPressed = (digitalRead(ESTOP_PIN) == LOW);
  if (estopPressed && state != EMERGENCY_STOP) {
    stopMotor();
    stateBeforeFault = state;
    enterState(EMERGENCY_STOP);
  }

  readAllButtons();       // updates debounce state + floorRequested[] queue
  runStateMachine();      // one step of the FSM per loop iteration
  updateDisplay();
}

// =====================================================================
// STATE ENTRY HELPER
// =====================================================================
void enterState(LiftState newState) {
  state = newState;
  stateEnteredAt = millis();

  switch (state) {
    case EMERGENCY_STOP:
      digitalWrite(LED_FAULT_PIN, HIGH);
      digitalWrite(LED_MOVING_PIN, LOW);
      digitalWrite(BUZZER_PIN, HIGH);
      break;
    case OVERLOAD_FAULT:
      digitalWrite(LED_FAULT_PIN, HIGH);
      digitalWrite(BUZZER_PIN, HIGH);
      break;
    case SENSOR_FAULT:
      digitalWrite(LED_FAULT_PIN, HIGH);
      digitalWrite(BUZZER_PIN, HIGH);
      stopMotor();
      break;
    case DOOR_OPENING:
      doorServo.write(DOOR_OPEN_ANGLE);
      digitalWrite(LED_DOOR_PIN, HIGH);
      break;
    case DOOR_CLOSING:
      doorServo.write(DOOR_CLOSED_ANGLE);
      obstacleRetryCount = 0;
      break;
    case DOOR_OPEN:
      digitalWrite(LED_DOOR_PIN, HIGH);
      break;
    case MOVING_UP:
    case MOVING_DOWN:
      digitalWrite(LED_MOVING_PIN, HIGH);
      digitalWrite(MOTOR_UP_PIN, state == MOVING_UP ? HIGH : LOW);
      digitalWrite(MOTOR_DOWN_PIN, state == MOVING_DOWN ? HIGH : LOW);
      break;
    case IDLE:
    default:
      stopMotor();
      digitalWrite(LED_MOVING_PIN, LOW);
      digitalWrite(LED_DOOR_PIN, LOW);
      break;
  }
}

// =====================================================================
// INPUT READING -> updates the floor-request queue
// =====================================================================
void readAllButtons() {
  for (int i = 0; i < NUM_FLOORS; i++) {
    if (updateDebounced(floorButtons[i])) {
      floorRequested[i] = true;
      Serial.print("Floor button pressed: "); Serial.println(i);
    }
    if (updateDebounced(callButtons[i])) {
      floorRequested[i] = true;
      Serial.print("Call button pressed: "); Serial.println(i);
    }
  }
}

// Simplified SCAN/LOOK-style scheduler: from the currently requested
// floors, pick the nearest one in the direction we are already
// travelling; if none remain in that direction, pick the nearest
// remaining request overall (this also covers the first request from
// IDLE, where there is no "current direction" yet).
int chooseNextTarget(int fromFloor, LiftState currentDirectionState) {
  int best = -1;
  int bestDist = NUM_FLOORS + 1;

  // Pass 1: prefer requests in the current direction of travel.
  for (int f = 0; f < NUM_FLOORS; f++) {
    if (!floorRequested[f]) continue;
    bool sameDirection =
      (currentDirectionState == MOVING_UP && f > fromFloor) ||
      (currentDirectionState == MOVING_DOWN && f < fromFloor);
    if (sameDirection) {
      int dist = abs(f - fromFloor);
      if (dist < bestDist) { bestDist = dist; best = f; }
    }
  }
  if (best != -1) return best;

  // Pass 2: no request ahead in current direction -> nearest overall.
  for (int f = 0; f < NUM_FLOORS; f++) {
    if (!floorRequested[f]) continue;
    int dist = abs(f - fromFloor);
    if (dist < bestDist) { bestDist = dist; best = f; }
  }
  return best; // -1 if nothing requested
}

// =====================================================================
// STATE MACHINE
// =====================================================================
void runStateMachine() {
  unsigned long elapsed = millis() - stateEnteredAt;

  switch (state) {

    case IDLE: {
      if (isOverloaded()) { enterState(OVERLOAD_FAULT); return; }
      int next = chooseNextTarget(currentFloor, IDLE);
      if (next != -1 && next != currentFloor) {
        targetFloor = next;
        enterState(next > currentFloor ? MOVING_UP : MOVING_DOWN);
      } else if (next == currentFloor) {
        floorRequested[currentFloor] = false;
        enterState(DOOR_OPENING);
      }
      break;
    }

    case MOVING_UP:
    case MOVING_DOWN: {
      if (isOverloaded()) {
        stopMotor();
        enterState(OVERLOAD_FAULT);
        return;
      }
      if (digitalRead(FLOOR_SENSOR_PIN[targetFloor]) == HIGH) {
        stopMotor();
        currentFloor = targetFloor;
        floorRequested[currentFloor] = false;
        enterState(DOOR_OPENING);
        return;
      }
      if (elapsed > MOVE_TIMEOUT_MS) {
        // Destination sensor never triggered in time -> real fault.
        enterState(SENSOR_FAULT);
      }
      break;
    }

    case DOOR_OPENING: {
      if (elapsed >= DOOR_TRAVEL_MS) {
        enterState(DOOR_OPEN);
      }
      break;
    }

    case DOOR_OPEN: {
      if (isOverloaded()) { enterState(OVERLOAD_FAULT); return; }
      if (elapsed >= DOOR_OPEN_DWELL_MS) {
        enterState(DOOR_CLOSING);
      }
      break;
    }

    case DOOR_CLOSING: {
      if (checkObstacle()) {
        // Gate the close, but do NOT halt the whole system.
        enterState(OBSTACLE_WAIT);
        return;
      }
      if (isOverloaded()) { enterState(OVERLOAD_FAULT); return; }
      if (elapsed >= DOOR_TRAVEL_MS) {
        digitalWrite(LED_DOOR_PIN, LOW);
        enterState(IDLE);
      }
      break;
    }

    case OBSTACLE_WAIT: {
      // Re-open fully, wait, then retry the close a bounded number
      // of times before giving up and staying open for safety.
      doorServo.write(DOOR_OPEN_ANGLE);
      if (millis() - obstacleLastCheckAt >= OBSTACLE_RETRY_MS) {
        obstacleLastCheckAt = millis();
        obstacleRetryCount++;
        soundBuzzerNonBlocking();
        if (!checkObstacle()) {
          enterState(DOOR_CLOSING);
        } else if (obstacleRetryCount >= OBSTACLE_MAX_RETRIES) {
          // Give up: stay open, flag for attention, but system stays live.
          enterState(DOOR_OPEN);
        }
      }
      break;
    }

    case OVERLOAD_FAULT: {
      // Door and motor stay locked out until overload clears.
      if (!isOverloaded()) {
        digitalWrite(LED_FAULT_PIN, LOW);
        digitalWrite(BUZZER_PIN, LOW);
        enterState(DOOR_OPEN); // re-check dwell/close from a safe state
      }
      break;
    }

    case SENSOR_FAULT: {
      // Requires manual intervention (e.g., reset button / power cycle
      // in this simple model). In a real system this would also be
      // logged and would prevent auto-recovery without inspection.
      // Held here deliberately; no automatic exit.
      break;
    }

    case EMERGENCY_STOP: {
      stopMotor();
      if (digitalRead(ESTOP_PIN) == HIGH) { // released
        digitalWrite(LED_FAULT_PIN, LOW);
        digitalWrite(BUZZER_PIN, LOW);
        enterState(IDLE);
      }
      break;
    }
  }
}

// =====================================================================
// SUPPORT FUNCTIONS
// =====================================================================
void stopMotor() {
  digitalWrite(MOTOR_UP_PIN, LOW);
  digitalWrite(MOTOR_DOWN_PIN, LOW);
}

bool isOverloaded() {
  return digitalRead(OVERLOAD_PIN) == LOW;
}

bool checkObstacle() {
  return digitalRead(OBSTACLE_SENSOR_PIN) == HIGH;
}

void updateDisplay() {
  digitalWrite(DISPLAY_PIN_A, currentFloor & 0x01);
  digitalWrite(DISPLAY_PIN_B, (currentFloor >> 1) & 0x01);
}

// Non-blocking buzzer pulse: toggles based on elapsed time rather
// than delay(), so it never stalls the loop.
void soundBuzzerNonBlocking() {
  static unsigned long lastToggle = 0;
  static bool buzzerOn = false;
  unsigned long now = millis();
  if (now - lastToggle >= 150) {
    buzzerOn = !buzzerOn;
    digitalWrite(BUZZER_PIN, buzzerOn ? HIGH : LOW);
    lastToggle = now;
  }
}
```
**Figure 12.5: Version 2 Non-Blocking Execution Timeline (Same Scenario)**

![Figure 12.5: Version 2 Non-Blocking Execution Timeline (Same Scenario)](../visuals/chapter-12/figure-12-05-v2-execution-timeline.png)

*Caption: The same move/door-open/door-close scenario as Figure 12.3, but for Version 2: green throughout because loop() never calls delay(), with a background virtual timer counting the door dwell.*

*Alt text: Continuous green timeline with tick marks for repeated loop() iterations and a dashed background box for the non-blocking millis()-based dwell timer.*

**Figure 12.6: Complete Version 2 Lift State Machine (10 States)**

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> OVERLOAD_FAULT: isOverloaded()==true / block movement
    IDLE --> MOVING_UP: request above current floor / targetFloor set
    IDLE --> MOVING_DOWN: request below current floor / targetFloor set
    IDLE --> DOOR_OPENING: request == currentFloor / clear flag, open door

    MOVING_UP --> OVERLOAD_FAULT: isOverloaded()==true / stopMotor()
    MOVING_UP --> DOOR_OPENING: target sensor==HIGH / stopMotor(), currentFloor=target
    MOVING_UP --> SENSOR_FAULT: elapsed > MOVE_TIMEOUT_MS / sensor never reached

    MOVING_DOWN --> OVERLOAD_FAULT: isOverloaded()==true / stopMotor()
    MOVING_DOWN --> DOOR_OPENING: target sensor==HIGH / stopMotor(), currentFloor=target
    MOVING_DOWN --> SENSOR_FAULT: elapsed > MOVE_TIMEOUT_MS / sensor never reached

    DOOR_OPENING --> DOOR_OPEN: elapsed >= DOOR_TRAVEL_MS / servo at open angle

    DOOR_OPEN --> OVERLOAD_FAULT: isOverloaded()==true
    DOOR_OPEN --> DOOR_CLOSING: elapsed >= DOOR_OPEN_DWELL_MS / begin close

    DOOR_CLOSING --> OBSTACLE_WAIT: checkObstacle()==true / gates close only
    DOOR_CLOSING --> OVERLOAD_FAULT: isOverloaded()==true
    DOOR_CLOSING --> IDLE: elapsed >= DOOR_TRAVEL_MS / door fully closed

    OBSTACLE_WAIT --> DOOR_CLOSING: retry timer elapsed, obstacle clear / resume close
    OBSTACLE_WAIT --> DOOR_OPEN: obstacleRetryCount >= OBSTACLE_MAX_RETRIES / give up, stay open

    OVERLOAD_FAULT --> DOOR_OPEN: isOverloaded()==false / resume from safe state

    EMERGENCY_STOP --> IDLE: ESTOP_PIN released (HIGH)

    IDLE --> EMERGENCY_STOP: e-stop pressed (unconditional, top of loop)
    MOVING_UP --> EMERGENCY_STOP: e-stop pressed
    MOVING_DOWN --> EMERGENCY_STOP: e-stop pressed
    DOOR_OPENING --> EMERGENCY_STOP: e-stop pressed
    DOOR_OPEN --> EMERGENCY_STOP: e-stop pressed
    OBSTACLE_WAIT --> EMERGENCY_STOP: e-stop pressed
    DOOR_CLOSING --> EMERGENCY_STOP: e-stop pressed
    OVERLOAD_FAULT --> EMERGENCY_STOP: e-stop pressed
    SENSOR_FAULT --> EMERGENCY_STOP: e-stop pressed

    SENSOR_FAULT --> [*]: no automatic exit -- manual reset / power cycle required

    note right of EMERGENCY_STOP
        Checked unconditionally at the
        top of loop(), before switch(state)
        runs. Motor outputs cut immediately,
        from ANY state.
    end note

    note right of SENSOR_FAULT
        Held deliberately; code has no
        automatic recovery path out of
        SENSOR_FAULT except a reset.
    end note
```

*Caption: The full enum LiftState finite state machine exactly as implemented in Version 2, with every transition labeled by triggering event/guard and resulting action. The most important diagram in the chapter.*

*Alt text: State diagram with exactly ten states (IDLE, MOVING_UP, MOVING_DOWN, DOOR_OPENING, DOOR_OPEN, OBSTACLE_WAIT, DOOR_CLOSING, OVERLOAD_FAULT, EMERGENCY_STOP, SENSOR_FAULT) and labeled transitions matching the source code exactly.*

**Figure 12.7: Floor-Request Queue and Nearest-First-in-Direction Scheduling**

![Figure 12.7: Floor-Request Queue and Nearest-First-in-Direction Scheduling](../visuals/chapter-12/figure-12-07-floor-request-queue.png)

*Caption: Shows floorRequested[NUM_FLOORS], a per-floor boolean flag array, and how chooseNextTarget() serves the nearest requested floor in the cabin's current direction of travel first.*

*Alt text: Diagram of a 4-element floorRequested boolean array with floors 1 and 3 flagged true, and a number-line showing the two-pass chooseNextTarget() selection logic.*

**Figure 12.8: Button-Debounce Timing Diagram (Version 2)**

![Figure 12.8: Button-Debounce Timing Diagram (Version 2)](../visuals/chapter-12/figure-12-08-button-debounce-timing.png)

*Caption: Raw noisy button signal versus the debounced clean signal produced by updateDebounced(), with the DEBOUNCE_MS (25 ms) stability window marked.*

*Alt text: Two stacked signal traces: a bouncy raw signal and a clean debounced signal that only changes after the DEBOUNCE_MS stability window.*

**Figure 12.9: Emergency-Stop Execution Path (Version 2)**

```mermaid
sequenceDiagram
    participant HW as ESTOP_PIN (D13)
    participant Loop as loop() top
    participant WD as Watchdog pet
    participant FSM as switch(state) dispatcher
    participant Out as Motor outputs

    loop Every loop() iteration
        Loop->>WD: pet watchdog (unconditional, first)
        Loop->>HW: digitalRead(ESTOP_PIN)
        alt estopPressed == true AND state != EMERGENCY_STOP
            Loop->>Out: stopMotor() -- cut MOTOR_UP_PIN / MOTOR_DOWN_PIN
            Loop->>FSM: stateBeforeFault = state; enterState(EMERGENCY_STOP)
            Note over Loop,FSM: Happens BEFORE readAllButtons()\nand BEFORE runStateMachine() -- every\nstate is reachable, unconditionally
        else not pressed, or already in EMERGENCY_STOP
            Loop->>FSM: readAllButtons(); runStateMachine()
        end
        Loop->>Loop: updateDisplay()
    end
```

*Caption: Sequence of operations at the top of every loop() iteration, showing the e-stop pin is read unconditionally, before button reads or the state-machine switch runs, on every iteration.*

*Alt text: Sequence diagram: loop() pets the watchdog, reads ESTOP_PIN, and if pressed (and not already in EMERGENCY_STOP) cuts motor outputs and forces EMERGENCY_STOP before anything else runs.*

**Figure 12.10: Door Obstacle-Handling Flowchart (Version 2)**

```mermaid
flowchart TD
    A[DOOR_CLOSING: servo commanded\nto DOOR_CLOSED_ANGLE] --> B{checkObstacle==true?}
    B -- "no" --> C{isOverloaded==true?}
    C -- "no" --> D{elapsed >= DOOR_TRAVEL_MS?}
    D -- "yes" --> E([IDLE: door fully closed])
    D -- "no" --> A
    C -- "yes" --> F([OVERLOAD_FAULT])
    B -- "yes" --> G([OBSTACLE_WAIT:\nservo re-opened to DOOR_OPEN_ANGLE])
    G --> H{millis-obstacleLastCheckAt\n>= OBSTACLE_RETRY_MS?}
    H -- "no, keep waiting" --> G
    H -- "yes" --> I[obstacleLastCheckAt=now;\nobstacleRetryCount++;\nsoundBuzzerNonBlocking]
    I --> J{checkObstacle==false\nnow?}
    J -- "yes, clear" --> A
    J -- "no, still blocked" --> K{obstacleRetryCount >=\nOBSTACLE_MAX_RETRIES?}
    K -- "no" --> G
    K -- "yes" --> L([DOOR_OPEN: give up,\nstay open for safety])

    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef wait fill:#FEF3C7,stroke:#D97706,color:#1A1A1A,stroke-width:2px
    classDef fault fill:#FEE2E2,stroke:#DC2626,color:#1A1A1A,stroke-width:2px
    classDef ok fill:#DCFCE7,stroke:#16A34A,color:#1A1A1A,stroke-width:2px
    class A,I normal
    class G,H,J,K wait
    class F fault
    class E,L ok
```

*Caption: How DOOR_CLOSING transitions to OBSTACLE_WAIT when blocked, retries every OBSTACLE_RETRY_MS, and either resumes closing or gives up after OBSTACLE_MAX_RETRIES.*

*Alt text: Flowchart: DOOR_CLOSING checks obstacle; if blocked, enters OBSTACLE_WAIT which retries and either resumes DOOR_CLOSING or gives up to DOOR_OPEN after max retries.*

**Figure 12.11: Overload Fault-State Flowchart (Version 2)**

```mermaid
flowchart TD
    A([Any of: IDLE / MOVING_UP /\nMOVING_DOWN / DOOR_OPEN /\nDOOR_CLOSING]) --> B{isOverloaded==true?\nOVERLOAD_PIN active LOW}
    B -- "no" --> A
    B -- "yes" --> C([enterState OVERLOAD_FAULT:\nLED_FAULT_PIN HIGH, buzzer HIGH\nmotor already stopped])
    C --> D[Movement blocked: IDLE will\nnot dispatch new moves.\nDoor-closing blocked: cannot\nproceed to DOOR_CLOSING/IDLE]
    D --> E{isOverloaded==false?\noverload cleared}
    E -- "no, still overloaded" --> D
    E -- "yes" --> F([enterState DOOR_OPEN:\nLED_FAULT off, buzzer off.\nRe-checks dwell/close from\na safe, known state])

    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef fault fill:#FEE2E2,stroke:#DC2626,color:#1A1A1A,stroke-width:2px
    classDef ok fill:#DCFCE7,stroke:#16A34A,color:#1A1A1A,stroke-width:2px
    class A normal
    class B,D,E fault
    class C fault
    class F ok
```

*Caption: How an active overload input forces OVERLOAD_FAULT from any movement/door state, blocking motion and door-closing until it clears, then returning to DOOR_OPEN.*

*Alt text: Flowchart: overload detected from any movement/door state triggers OVERLOAD_FAULT; once cleared, transitions to DOOR_OPEN to resume safely.*

**Figure 12.12: Movement-Timeout Fault Flowchart (Version 2)**

```mermaid
flowchart TD
    A([IDLE: floor request accepted]) --> B([enterState MOVING_UP\nor MOVING_DOWN\nstateEnteredAt = millis])
    B --> C{isOverloaded==true?}
    C -- "yes" --> D([OVERLOAD_FAULT])
    C -- "no" --> E{FLOOR_SENSOR_PIN\ntargetFloor == HIGH?}
    E -- "yes, arrived" --> F([DOOR_OPENING:\nstopMotor, currentFloor=target])
    E -- "no, not yet" --> G{elapsed = millis-stateEnteredAt\n> MOVE_TIMEOUT_MS\n6000 ms ?}
    G -- "no, keep polling" --> C
    G -- "yes, timed out" --> H([SENSOR_FAULT:\nLED_FAULT HIGH, buzzer HIGH,\nstopMotor -- held, no\nautomatic exit])

    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef ok fill:#DCFCE7,stroke:#16A34A,color:#1A1A1A,stroke-width:2px
    classDef fault fill:#FEE2E2,stroke:#DC2626,color:#1A1A1A,stroke-width:2px
    class A,B,C,E,G normal
    class F ok
    class D,H fault
```

*Caption: While moving, the FSM checks the target floor sensor every iteration; if MOVE_TIMEOUT_MS elapses without arrival, it transitions to SENSOR_FAULT.*

*Alt text: Flowchart: MOVING_UP/MOVING_DOWN checks overload then target sensor; if MOVE_TIMEOUT_MS is exceeded without arrival, transitions to SENSOR_FAULT.*

**Figure 12.13: Watchdog Recovery Diagram (Version 2, Conceptual)**

```mermaid
flowchart TD
    A([MCU boot / reset]) --> B[setup: init pins, Servo,\nenterState IDLE.\nWatchdog would be enabled here\ne.g. wdt_enable / HAL_IWDG_Init /\nesp_task_wdt_init -- commented\nplatform-specific in this code]
    B --> C[loop starts]
    C --> D[Watchdog pet -- FIRST line of loop,\nunconditional: wdt_reset /\nHAL_IWDG_Refresh / esp_task_wdt_reset]
    D --> E[e-stop check, readAllButtons,\nrunStateMachine, updateDisplay]
    E --> F{Did loop return\nand reach top again\nwithin watchdog timeout?}
    F -- "yes, normal" --> C
    F -- "no -- code hung:\ninfinite loop or stuck\nsensor read" --> G([Watchdog NOT pet in time])
    G --> H([Watchdog timer expires])
    H --> I([Hardware forces MCU reset])
    I --> B

    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef ok fill:#DCFCE7,stroke:#16A34A,color:#1A1A1A,stroke-width:2px
    classDef fault fill:#FEE2E2,stroke:#DC2626,color:#1A1A1A,stroke-width:2px
    class A,B,C,D,E normal
    class F normal
    class G,H,I fault
```

*Caption: The watchdog is pet only from the top of loop(); if any code path hangs, the pet stops, the watchdog times out, and the MCU resets and restarts safely into IDLE.*

*Alt text: Flowchart: MCU boots, loop() pets the watchdog first every iteration; if the loop ever hangs, the watchdog times out and forces a reset back into IDLE.*

**Figure 12.14: Firmware Module Architecture (Recommended File Split)**

![Figure 12.14: Firmware Module Architecture (Recommended File Split)](../visuals/chapter-12/figure-12-14-module-architecture.png)

*Caption: Relationships between main, lift FSM (with request scheduler), inputs/debounce, motor_control, door_control, display, and safety (e-stop/overload/obstacle/watchdog/alarm), above a hardware abstraction layer.*

*Alt text: Block diagram of firmware modules main.ino, lift_fsm, inputs, motor_control, door_control, display, and safety, above a hardware abstraction layer and physical pins.*

**Figure 12.15: Source-Code Folder Structure (Suggested Module Split)**

```text
lift-controller-v2/
|-- main.ino                  (or main.cpp)   -- setup(), loop(), e-stop check, watchdog pet
|-- lift_fsm.h
|-- lift_fsm.cpp               -- LiftState enum, enterState(), runStateMachine(), chooseNextTarget()
|-- inputs.h
|-- inputs.cpp                 -- DebouncedInput struct, updateDebounced(), readAllButtons()
|-- motor_control.h
|-- motor_control.cpp          -- stopMotor(), motor pin (D10/D11) driver functions
|-- door_control.h
|-- door_control.cpp           -- door servo (D12) open/close functions
|-- display.h
|-- display.cpp                -- updateDisplay(), 2-bit floor display (D26/D27)
`-- safety.h
    safety.cpp                 -- isEmergencyStopPressed()/ESTOP_PIN (D13), isOverloaded()/OVERLOAD_PIN (A5),
                                   checkObstacle()/OBSTACLE_SENSOR_PIN (A4), watchdog enable/pet helpers
```

*Caption: ASCII folder/file tree of the suggested modular source-file split for Version 2, using the exact file names the chapter lists.*

*Alt text: Text tree of a lift-controller-v2 folder containing main.ino, lift_fsm.h/.cpp, inputs.h/.cpp, motor_control.h/.cpp, door_control.h/.cpp, display.h/.cpp, safety.h/.cpp.*


## Comparing the two firmware versions

| Aspect | Version 1 (Polling) | Version 2 (State Machine) |
|---|---|---|
| Complexity | Low — a handful of sequential functions, no abstractions to learn. | Higher — requires understanding enums, switch-based dispatch, and non-blocking timers. |
| Readability | Very high for first-time readers — behavior order matches code order. | High once FSM concepts are understood, but requires holding "current state" in mind. |
| Responsiveness | Poor — `delay()` and busy-wait loops freeze all input handling during moves/door dwell. | Good — every loop iteration is short; inputs and e-stop are serviced continuously. |
| Scalability | Poor — each new feature adds more blocking sequential code. | Good — new states/floors extend existing enums and arrays rather than rewriting flow. |
| Reliability | Low — emergency stop and other checks can be missed while blocked. | Higher — emergency stop and timeouts are checked every cycle regardless of what else is happening. |
| Memory usage | Lower — fewer variables, no queue/state structures. | Slightly higher — state enum, request array, debounce structs, timers, but still small on any modern MCU. |
| Testing difficulty | Hard — behavior is entangled with real elapsed delay time and busy-wait loops. | Easier — discrete states and pure transition logic can be exercised with simulated time and inputs. |
| Educational value | High for a first exposure — makes cause-and-effect between hardware and code obvious. | High for a second exposure — teaches state machines, debouncing, and safety-first design patterns used in industry. |
| Industrial relevance | Low — real controllers do not use blocking delays in safety paths. | Moderate — the FSM + non-blocking pattern is directly representative of real embedded practice, though still far short of a certified product. |
**Infographic 12.2: Polling vs. State-Machine Comparison Infographic**

![Infographic 12.2: Polling vs. State-Machine Comparison Infographic](../visuals/chapter-12/infographic-12-02-comparison.png)

*Caption: Visual summary of the chapter's own 9-row comparison table (complexity, readability, responsiveness, scalability, reliability, memory, testing difficulty, educational value, industrial relevance), reusing the table's actual verdicts.*

*Alt text: Two-column comparison grid with nine rows contrasting Version 1 (Polling) and Version 2 (State Machine) verdicts, matching the chapter's table exactly.*


### Why start with polling before state machines

Version 1 exists so that students can see the **raw cause-and-effect relationship between hardware and code** — press a button, the code reads it; set a pin, the motor turns — without the added abstraction layer of states and events getting in the way. This cements the "inputs → processing → outputs" mental model introduced in Chapter 1, in its simplest possible form.

Only after that foundation is solid does the state machine's abstraction make sense as a **solution to a problem the students have personally experienced**, rather than an arbitrary pattern handed down from the textbook. Having watched Version 1 miss an emergency-stop press during a door-dwell delay, students are primed to ask "how would I fix that?" — and the answer ("stop blocking, check e-stop every loop, and track *where we are* explicitly with a state variable") is now motivated rather than abstract. This sequencing — concrete failure first, general solution second — tends to produce much stronger retention than presenting the FSM as the "correct" answer from the outset.

## Testing the lift controller

A **test plan** for an embedded system specifies, in advance, what will be tested, how, and what result counts as a pass. For a system with safety-relevant behavior (even an educational one), testing should be organized in levels:

- **Unit / module-level tests** — test individual functions in isolation (e.g., does `chooseNextTarget()` return the correct floor given a specific set of `floorRequested[]` flags and a current direction?). These can often run on a desktop, not the target hardware, by extracting logic into plain functions.
- **Integration tests with hardware** — connect real buttons, sensors, motor, and servo, and verify that signals flow correctly end-to-end (e.g., pressing a physical floor button actually starts the motor in the correct direction).
- **System-level scenario tests** — exercise complete use-cases against the assembled system (a student presses call button at floor 2, waits, cabin arrives, door opens, obstacle is introduced, door retries, obstacle removed, door closes).
- **Fault-injection tests** — deliberately introduce failures (block a floor sensor from ever triggering, hold the overload input active, disconnect a sensor, freeze the firmware) and verify the system responds safely rather than hanging or behaving unpredictably.

**Figure 12.16: Test Pyramid for Embedded Systems**

![Figure 12.16: Test Pyramid for Embedded Systems](../visuals/chapter-12/figure-12-16-test-pyramid.png)

*Caption: Layered pyramid of the four test levels described in the chapter, from most numerous at the base (unit/module tests) to fewest at the top (hardware-in-the-loop tests).*

*Alt text: Four-layer pyramid: unit/module tests (base), integration tests, system-level scenario tests, hardware-in-the-loop tests (apex).*

**Figure 12.17: Unit-Integration-System-HIL Test Workflow**

```mermaid
flowchart LR
    A([Code change to\nlift firmware]) --> B[Unit / module tests\ne.g. chooseNextTarget\nrun on desktop, simulated\ninputs and time]
    B --> C{Pass?}
    C -- "no" --> A
    C -- "yes" --> D[Integration tests\nreal buttons, sensors,\nmotor, servo on hardware]
    D --> E{Pass?}
    E -- "no" --> A
    E -- "yes" --> F[System-level scenario tests\ne.g. call floor 2, obstacle\nduring close, door retries]
    F --> G{Pass?}
    G -- "no" --> A
    G -- "yes" --> H[Hardware-in-the-loop /\nfault-injection tests\nsensor dropout, e-stop,\noverload, simulated hang]
    H --> I{Pass?}
    I -- "no" --> A
    I -- "yes" --> J([Release / merge])

    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef gate fill:#F3F4F6,stroke:#6B7280,color:#1A1A1A,stroke-width:2px
    classDef ok fill:#DCFCE7,stroke:#16A34A,color:#1A1A1A,stroke-width:2px
    class A,B,D,F,H normal
    class C,E,G,I gate
    class J ok
```

*Caption: How a firmware change flows through unit/module, integration, system-level scenario, and fault-injection/HIL test levels before release.*

*Alt text: Left-to-right flowchart: a code change passes through unit, integration, system, and HIL/fault-injection tests with pass/fail gates, ending in release.*

The following table gives representative system-level and fault-injection test cases. Because Version 1 lacks several safety and robustness features by design, it is expected — and instructive — that it **fails** a number of these tests, while Version 2 passes them.

| Test ID | Description | Steps | Expected Result |
|---|---|---|---|
| T-01 | Normal single-floor request | From IDLE at floor 0, press floor button 2. | Cabin moves to floor 2, door opens, dwells, then closes. Both versions should pass. |
| T-02 | Request while already moving (multi-request handling) | While cabin is moving toward floor 2, press floor button 3. | **Version 2 only:** request for floor 3 is queued and served after floor 2, using the SCAN-style scheduler. **Version 1:** the second press is not read while `moveCabinToFloor()` is blocking, and is lost (expected/known failure). |
| T-03 | Emergency stop during motion | While cabin is moving between floors, press the e-stop button. | **Version 2:** motor stops within one loop iteration (milliseconds); state becomes `EMERGENCY_STOP`. **Version 1:** e-stop is only detected if the busy-wait polling loop happens to exit; during the move it is not read at all (expected/known failure — this is the key demonstration test of the whole chapter). |
| T-04 | Obstacle detected during door close | Trigger the door-closing sequence, then interrupt the obstacle sensor beam before the door fully closes. | Door reopens (or halts closing), retries after a short wait, and only fully closes once the obstacle clears or a maximum retry count is reached. Both versions attempt this; Version 2 does so without blocking other inputs, Version 1 blocks everything during the retries. |
| T-05 | Overload condition | Activate the overload input/beam-break while the cabin is at a floor with the door open. | Door does not close and cabin does not move until overload input is released. **Version 2** models this as an explicit `OVERLOAD_FAULT` state; **Version 1** has no equivalent lockout unless explicitly coded (expected partial/failure depending on implementation completeness). |
| T-06 | Sensor failure / timeout (cabin never reaches expected floor) | Physically block or disconnect the destination floor's sensor so it never triggers, then request that floor. | **Version 2:** after `MOVE_TIMEOUT_MS`, transitions to `SENSOR_FAULT`, stops the motor, and signals fault via LED/buzzer rather than running the motor indefinitely. **Version 1:** the busy-wait `while()` loop never exits — the motor runs indefinitely and the system hangs (expected failure; this is a real safety concern the test is meant to expose). |
| T-07 | Simultaneous two-floor-sensor activation | (Linked to Chapter 8's discussion question.) Manually trigger two floor sensors at once (e.g., a wiring fault or a student physically bridging two sensor lines). | The firmware must **not** simply trust the first sensor read as "arrived." Expected/target behavior (see Learning Activity below): treat as a sensor-fault condition and transition to a diagnostic/fault state rather than guessing which floor is correct. Neither version as written above fully implements this without the extension described in the Learning Activity — flag it explicitly as an exercise. |
| T-08 | Watchdog recovery from a simulated hang | Temporarily insert a deliberate infinite loop (e.g., a debug `while(true);`) into a non-critical part of Version 2's code, with the watchdog enabled, then observe behavior. Remove afterward. | With the watchdog correctly enabled and pet only from the top of `loop()`, the MCU should reset itself within the configured watchdog timeout and resume normal operation from `setup()`. Without a watchdog (as in Version 1, or Version 2 with the watchdog lines commented out), the system remains frozen indefinitely. |

These eight cases are a starting point, not an exhaustive suite — a full lab package would also include button-debounce stress tests, power-loss/brown-out behavior, and long-duration soak tests. The key pedagogical point is that **T-02, T-03, and T-06 are specifically designed so Version 1 fails them and Version 2 passes them**, making the architectural difference between the two firmware versions empirically visible rather than theoretical.
**Figure 12.18: Fault-Injection Testing Diagram**

![Figure 12.18: Fault-Injection Testing Diagram](../visuals/chapter-12/figure-12-18-fault-injection.png)

*Caption: Deliberately forced fault conditions (simulated sensor dropout, e-stop, overload, firmware hang) fed into Version 2's firmware, and the expected safe response verified for each, mapped to T-06/T-03/T-05/T-08.*

*Alt text: Diagram showing four injected faults feeding into a firmware-under-test box, producing four corresponding expected safe responses (SENSOR_FAULT, EMERGENCY_STOP, OVERLOAD_FAULT, watchdog reset).*

**Figure 12.19: Test-Case Traceability Diagram (T-01 through T-08)**

![Figure 12.19: Test-Case Traceability Diagram (T-01 through T-08)](../visuals/chapter-12/figure-12-19-test-traceability.png)

*Caption: Maps each of the chapter's actual 8 test-table rows to the requirement/feature it verifies, e.g. T-03 traces to the unconditional top-of-loop e-stop check.*

*Alt text: Traceability diagram listing T-01 through T-08 with arrows to the requirement each verifies.*


## Relevant standards and references

Real passenger lift controllers are governed by a body of standards well beyond the scope of a classroom project. The European elevator safety standards **EN 81-20** (safety rules for construction and installation of lifts) and **EN 81-50** (design rules, calculations, examinations, and tests of lift components) define detailed requirements for mechanical and electrical safety, including the electronic safety-related control systems for lifts (PESSRAL), which draw on the functional-safety framework of **IEC 61508**. Coding practices for safety-adjacent embedded C in industry commonly follow **MISRA C** guidelines, and are validated through rigorous unit testing and **hardware-in-the-loop (HIL)** testing, not just bench demonstrations.

This classroom project follows **good practice inspired by these standards** — explicit state handling, unconditional safety checks, timeouts, watchdogs, and a structured test plan — but it is **not certified against them** and must not be represented as such. Students interested in the industrial context should review:

- [Lift Institute — European elevator safety standards (EN 81-20/EN 81-50)](https://www.liftinstituut.com/knowledge-center/20-standards-directives/5-european-elevator-safety-standards)
- [Infineon AURIX TC2xx family — an example of a safety-certified automotive/industrial-grade microcontroller line](https://www.infineon.com/products/microcontroller/32-bit-tricore/aurix-tc2xx)
- [Texas Instruments — Watchdog Timer white paper (SPRY178)](https://www.ti.com/lit/wp/spry178/spry178.pdf)

## Future improvements

Realistic extensions a student or instructor might pursue after this chapter, roughly ordered from software-only to hardware-involving:

- **Wireless status dashboard** — add an ESP32 (or ESP8266 co-processor) publishing current floor, door state, and fault status over Wi-Fi/MQTT to a simple web dashboard.
- **RTOS-based rewrite** — reimplement the controller using FreeRTOS tasks (one task each for input polling, motor control, door control, and safety monitoring) instead of a single superloop state machine, with queues/semaphores for inter-task communication.
- **HMI touchscreen** — replace the simple two-pin display with a small touchscreen showing floor, direction, door status, and fault diagnostics.
- **Data logging of usage patterns** — log floor requests and travel times to onboard flash or an SD card for later analysis (a lightweight precursor to real building-management analytics).
- **Predictive-maintenance sensing** — add motor current monitoring (e.g., via an INA219 current sensor) to detect abnormal load trends before a full overload or stall occurs.
- **Formal unit testing with a mocking framework** — extract pure logic (like `chooseNextTarget()`) into hardware-independent modules and test them with a framework such as Unity or GoogleTest, mocking `digitalRead()`/`millis()`.
- **Migration to a safety-certified MCU for a hypothetical "real" version** — as a design-thinking exercise only, discuss what would change if targeting an automotive/industrial-safety-certified part such as the Infineon AURIX referenced above, including redundant sensing, lockstep cores, and formal IEC 61508 development processes.
**Figure 12.20: Future Improvement Roadmap**

```mermaid
timeline
    title Future Improvement Roadmap (as listed in Chapter 12, software-only to hardware-involving)
    Step 1 : Wireless status dashboard (ESP32/ESP8266 over Wi-Fi/MQTT to web dashboard)
    Step 2 : FreeRTOS-based rewrite (tasks for input, motor, door, safety monitoring)
    Step 3 : HMI touchscreen (replace 2-pin display with floor/direction/fault UI)
    Step 4 : Data logging of usage patterns (flash or SD card, travel-time analysis)
    Step 5 : Predictive-maintenance sensing (INA219 motor current monitoring)
    Step 6 : Formal unit testing with mocking (Unity/GoogleTest, mock digitalRead/millis)
    Step 7 : Migration to a safety-certified MCU (e.g. Infineon AURIX; redundant sensing, lockstep cores, IEC 61508 process)
```

*Caption: The chapter's own Future improvements list, presented as a roadmap in original order (software-only extensions first, progressing toward hardware/certification changes).*

*Alt text: Timeline with seven steps: wireless dashboard, FreeRTOS rewrite, HMI touchscreen, data logging, predictive maintenance, unit testing/mocking, safety-certified MCU migration.*


## Learning activity

**Coding task — add a 5th floor to Version 2.** Extend the state-machine firmware to support five floors instead of four. Specifically:

1. Change `NUM_FLOORS` from `4` to `5`.
2. Add a fifth entry to `FLOOR_SENSOR_PIN[]` for the new floor's Hall-effect/limit-switch sensor.
3. Add a fifth entry to `FLOOR_BUTTON_PIN[]` (inside-cabin button) and `CALL_BUTTON_PIN[]` (hall call button) for the new floor.
4. Extend `floorRequested[]`, `floorButtons[]`, and `callButtons[]` — these are already sized from `NUM_FLOORS`, so confirm the arrays and any loop bounds (`for (int i = 0; i < NUM_FLOORS; i++)`) pick up the new value automatically rather than being hard-coded to `4` anywhere.
5. Update the floor display: the current 2-bit `DISPLAY_PIN_A`/`DISPLAY_PIN_B` encoding only represents 4 values (0-3); a 5th floor requires either a third display bit or a switch to a proper 7-segment/LCD driver.
6. Re-run the test table above (T-01 through T-08) against the extended firmware to confirm nothing regressed.
**Figure 12.21: Five-Floor Extension Impact Diagram**

![Figure 12.21: Five-Floor Extension Impact Diagram](../visuals/chapter-12/figure-12-21-five-floor-extension.png)

*Caption: What must change to extend Version 2 from four to five floors, reusing the chapter's own Learning Activity answer: extra sensor pin, extra buttons, extended array bounds, updated display range.*

*Alt text: Diagram centered on NUM_FLOORS 4-to-5 branching into four impact areas: sensor pin, button pins, array bounds, and display range, with a note to re-run the T-01-T-08 tests.*


**Discussion question — what if two floor sensors activate simultaneously?** (First raised in Chapter 8.) Concretely, in code and design terms: the firmware must **not** trust either sensor reading blindly and simply pick one. Two floor sensors both reporting "active" at once is physically inconsistent for a single cabin at a single position, and almost certainly indicates a wiring fault, a sensor fault, or magnetic/electrical interference — not that the cabin is in two places at once. The correct design response is to treat this as a **sensor-fault condition**: in `MOVING_UP`/`MOVING_DOWN`, before accepting `digitalRead(FLOOR_SENSOR_PIN[targetFloor]) == HIGH` as "arrived," also check whether any *other* floor sensor is simultaneously reporting active; if so, stop the motor immediately and transition to `SENSOR_FAULT` (or a dedicated diagnostic state) rather than guessing which reading is correct. This mirrors the general safety principle used throughout the series: when sensor data is self-contradictory, the safe response is to stop and flag, not to pick a value and continue.

**Figure 12.22: Sensor-Conflict Fault Flowchart (Dual-Sensor Discussion Answer)**

```mermaid
flowchart TD
    A([MOVING_UP or MOVING_DOWN:\nabout to check\nFLOOR_SENSOR_PIN target ==HIGH]) --> B{Does exactly ONE\nfloor sensor report\nactive at this instant?}
    B -- "yes, only target sensor" --> C([Accept as arrived:\nstopMotor, currentFloor=target,\nenterState DOOR_OPENING])
    B -- "no -- TWO OR MORE\nfloor sensors active\nsimultaneously" --> D[Physically inconsistent for a\nsingle cabin at a single position.\nDo NOT guess which reading is\ncorrect and do NOT pick one.]
    D --> E([stopMotor immediately])
    E --> F([enterState SENSOR_FAULT\nor dedicated diagnostic state])
    F --> G[LED_FAULT_PIN HIGH, buzzer HIGH.\nHeld until manual reset/inspection.]

    classDef normal fill:#EFF6FF,stroke:#2563EB,color:#1A1A1A,stroke-width:2px
    classDef ok fill:#DCFCE7,stroke:#16A34A,color:#1A1A1A,stroke-width:2px
    classDef fault fill:#FEE2E2,stroke:#DC2626,color:#1A1A1A,stroke-width:2px
    class A,B normal
    class C ok
    class D,E,F,G fault
```

*Caption: Visualizes the chapter's Learning Activity discussion-question answer: if two floor sensors report active simultaneously, the firmware must stop and transition to a sensor-fault/diagnostic state rather than guess.*

*Alt text: Flowchart: if exactly one floor sensor is active, arrival is accepted; if two or more are simultaneously active, the motor stops immediately and SENSOR_FAULT is entered rather than guessing.*

---

### Teaching Note

- **How to introduce this chapter:** run Version 1 live first. Load it onto the class hardware, let the cabin move between floors, then press the emergency-stop button *while the cabin is mid-move or the door is mid-dwell* and let the class see it get missed. This single demonstration motivates the entire rest of the chapter far more effectively than explaining the problem in words first.
- **Classroom analogy for FSMs:** a traffic-light controller (`RED` → `GREEN` → `YELLOW` → `RED`) or a vending machine (`IDLE` → `COIN_INSERTED` → `SELECTION_MADE` → `DISPENSING` → `IDLE`) are both good, low-stakes analogies students likely already have an intuition for — use one to introduce the *idea* of states and transitions before showing the lift's FSM.
- **Common misunderstandings to watch for:**
  - Students often think `delay()` is harmless because "it's just a wait" — reinforce that during a `delay()`, the microcontroller executes *nothing else at all*, including safety-critical input reads.
  - Students often confuse "a state machine" with "just more if-statements." Emphasize the defining features: a named, finite set of states; the system is in exactly one at a time; and transitions between states are explicit and centrally organized (via the `enum` + `switch`), rather than scattered conditionally throughout the code.
- **Live demonstration sequence:** (1) Version 1, trigger e-stop during a blocking move — show it is missed. (2) Version 2, trigger e-stop during a move — show the motor stops within milliseconds. The contrast is the single most persuasive piece of evidence in the whole course for why architecture matters.
- **Questions to ask during teaching:**
  - "What is the microcontroller doing, instruction by instruction, while `delay(3000)` is running?"
  - "If two floor requests come in at once, what should the system do, and why does Version 1 fail at this?"
  - "Why is the emergency-stop check placed at the very top of `loop()`, before the state machine runs, rather than inside each state?"
- **How to assess understanding:** give students a specific sequence of button presses and sensor events (e.g., "call button 2 pressed, then while cabin moves toward floor 2, floor button 3 is pressed, then obstacle sensor blocks the door once it reaches floor 2") and have them trace through the Version 2 state diagram, predicting the resulting sequence of states and outputs.
- **How to simplify further for a first exposure:** for students meeting the lift project for the first time, show only Version 1 and the concept of "why it's not enough" (via the live e-stop-miss demonstration). Defer full Version 2 code reading to a second session once the motivation is firmly established.
- **How advanced students can extend the material:** port Version 2's state machine onto FreeRTOS tasks (one task per subsystem, communicating via queues), or replace the simplified nearest-floor scheduler in `chooseNextTarget()` with a fuller SCAN/LOOK algorithm that also accounts for direction commitment and fairness across multiple simultaneous requests.

---

**Series complete.** This closes the 12-chapter series. See the series overview file for the full learning-outcomes checklist and the forthcoming laboratory package.

## Recommended future articles/chapters

The following 20 topics were touched on throughout this series but each merits its own dedicated treatment. They are organized as standalone follow-on chapters/articles that could extend this series into a second volume.

| Suggested title | Intended learning outcome | Difficulty | Connection to this series |
|---|---|---|---|
| Embedded C Programming: From Syntax to Systems | Write and reason about embedded-specific C idioms (volatile, fixed-width types, memory-mapped registers). | Beginner | Formalizes the C fundamentals used informally throughout the lift firmware in this chapter. |
| Interrupts and Timers on Microcontrollers | Replace polling with interrupt-driven input handling and hardware timer peripherals. | Intermediate | Directly extends Version 2's e-stop handling, which this chapter noted could be interrupt-driven on real hardware. |
| Real-Time Operating Systems: Concepts and Trade-offs | Explain task scheduling, priorities, and determinism in RTOS-based embedded design. | Intermediate | Sets up the "RTOS-based rewrite" future improvement listed above. |
| FreeRTOS in Practice | Build a multi-task embedded application using FreeRTOS queues, semaphores, and tasks. | Advanced | Concretely implements the FreeRTOS extension suggested for the lift controller in this chapter. |
| Communication Protocols Overview | Compare serial communication protocols by topology, speed, and use case. | Beginner | Provides the conceptual map needed before the UART/I2C/SPI/CAN/Modbus chapters below. |
| UART Communication in Embedded Systems | Implement reliable point-to-point serial communication and debug common UART issues. | Beginner | The lift's Serial.print() debug output in this chapter is a first taste of UART use. |
| I2C for Sensors and Peripherals | Interface multiple I2C devices on a shared bus, including addressing and pull-up considerations. | Intermediate | Would replace this chapter's placeholder 2-bit display with a real I2C display/LCD driver. |
| SPI for High-Speed Peripherals | Interface SPI devices (displays, SD cards, sensors) and understand SPI timing modes. | Intermediate | Supports the "data logging to SD card" future improvement listed above. |
| CAN Bus for Distributed Embedded Systems | Design a multi-node CAN network with message framing and arbitration. | Advanced | Natural next step if the lift were extended to multiple cabins/controllers communicating together. |
| Modbus for Industrial Control Integration | Integrate an embedded controller into a Modbus-based industrial monitoring system. | Intermediate | Relevant if the lift prototype were connected into a larger building-automation testbed. |
| Motor Control Systems: DC, Stepper, and Servo | Select and drive appropriate motor types with correct driver circuitry and control algorithms. | Intermediate | Deepens the cabin-drive and door-servo control introduced across Chapters 10-12. |
| PCB Design for Embedded Projects | Move from breadboard/prototype wiring to a custom PCB layout for a project like the lift controller. | Intermediate | Natural next step after the tabletop prototype described throughout this series. |
| Embedded Linux Fundamentals | Contrast microcontroller ("bare-metal") development with Linux-based embedded systems (SBCs). | Intermediate | Provides context for why the lift uses a microcontroller rather than an embedded-Linux board. |
| Functional Safety in Embedded Systems: A Deep Dive | Apply IEC 61508-style hazard analysis and safety-integrity concepts to a real design. | Advanced | Expands on the EN 81-20/IEC 61508 references made throughout this chapter's standards section. |
| Secure Embedded Systems | Apply secure-boot, encrypted communication, and firmware-update practices to a microcontroller project. | Advanced | Relevant once the "wireless status dashboard" future improvement exposes the controller to a network. |
| Internet of Things: Connecting Embedded Devices | Design an end-to-end IoT pipeline from sensor to cloud dashboard. | Intermediate | Directly extends the wireless-dashboard future improvement suggested in this chapter. |
| Edge AI for Embedded Systems | Deploy a lightweight inference model on a resource-constrained microcontroller. | Advanced | Sets up the TinyML chapter and hints at smarter obstacle/occupancy detection for the lift. |
| TinyML: Machine Learning on Microcontrollers | Train and deploy a compact ML model (e.g., for anomaly detection) on an MCU. | Advanced | Could apply directly to the predictive-maintenance future improvement (motor current anomaly detection). |
| Hardware-in-the-Loop Testing for Embedded Systems | Build an HIL test rig that exercises firmware against simulated/real hardware signals automatically. | Advanced | Extends this chapter's manual test-table (T-01 to T-08) into an automated, repeatable HIL test bench. |
| Automotive Embedded Systems | Explain domain-specific constraints (AUTOSAR, ISO 26262, real-time buses) in automotive ECUs. | Advanced | Uses the AURIX safety-MCU reference in this chapter as a jumping-off point into a full automotive domain study. |
| Medical Embedded Systems | Explain domain-specific constraints (IEC 62304, risk management) for embedded medical devices. | Advanced | Parallels the lift's safety-standards discussion (EN 81-20/IEC 61508) in a second safety-critical domain. |
