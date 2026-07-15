# Chapter 8: Embedded System Safety and Reliability

## Chapter learning outcomes
- Identify basic safety risks in an embedded electromechanical system and propose mitigations.
- Explain core functional-safety concepts: hazard, risk, fault vs. failure, fail-safe vs. fail-operational, redundancy, and diagnostic coverage.
- Relate the standards landscape (IEC 61508, EN 81-20/EN 81-50, PESSRAL) to why safety-critical lift firmware is engineered the way it is.
- Apply safe-state design thinking to a tabletop automated-lift prototype.

## Level 1 — Simple Understanding

Think about a household iron. If it is left face-down and unattended, it can start a fire — that is a **hazard** (a source of potential harm) combined with a realistic chance it actually happens, which together make up a **risk**. A well-designed iron has a feature that automatically switches itself off if it stays still for too long. That auto-off is a **fail-safe**: when something goes wrong (or is simply left unattended), the device falls back to a state that cannot hurt anyone, rather than continuing to do whatever it was doing.

Embedded systems that move things, heat things, or carry weight — like an elevator — need this same instinct built in from day one, but far more rigorously, because the consequences of getting it wrong are more serious than a scorched shirt. This chapter is about the engineering discipline, called **functional safety**, that exists specifically to make sure a device behaves safely even when parts of it fail.

## Level 2 — Technical Understanding

Functional safety uses a precise vocabulary that is worth learning exactly, because mixing these terms up is one of the most common mistakes in early-career discussions of safety:

- **Hazard** — a potential source of harm (e.g., a lift cabin in motion with the doors open).
- **Risk** — the combination of the probability that a hazard leads to harm and the severity of that harm.
- **Fault** — an abnormal condition that *could* lead to an error (e.g., a sensor wire has come loose).
- **Failure** — the actual loss of a system's ability to perform its required function (e.g., the lift no longer stops at the correct floor because of that loose wire).
- **Fail-safe** — on detecting a fault, the system moves to a state known to be safe, even if that means it stops functioning (e.g., the lift halts and holds position rather than risking an uncontrolled movement).
- **Fail-operational** — the system continues to perform its function correctly despite a fault, typically by switching to a redundant backup (used in systems like aircraft flight controls, where simply "stopping" is not itself safe).
- **Redundancy** — providing more than one independent means of performing a critical function (e.g., two separate floor sensors, or a mechanical brake in addition to motor control) so that a single fault does not cause a single failure.
- **Diagnostic coverage** — the proportion of possible faults that a system's self-checks can actually detect; no diagnostic system catches 100% of possible faults, so this is always expressed as a percentage and is central to how a system is safety-rated.

These concepts did not emerge in isolation — they come from an established standards landscape. **IEC 61508** ("Functional Safety of Electrical/Electronic/Programmable Electronic Safety-related Systems") is the foundational, industry-agnostic parent standard. It defines a life-cycle approach to safety (hazard analysis, safety requirements, design, verification, validation) and introduces **Safety Integrity Levels (SIL)** that quantify how reliably a safety function must perform. Many industry-specific standards are built on top of IEC 61508's methodology rather than reinventing it — automotive has ISO 26262, and, relevant to this series, the lift industry has **EN 81-20** and **EN 81-50**.

EN 81-20 (technical/safety requirements for the lift itself — car dimensions, lighting, door operation, safe working areas, and more) and EN 81-50 (requirements for testing and verifying individual safety components — brakes, buffers, doors, overspeed governors, and control systems) replaced the older EN 81-1/EN 81-2 standards as of 31 August 2017, and are harmonized under the EU Lifts Directive 2014/33/EU ([Lift Institute — European elevator safety standards](https://www.liftinstituut.com/knowledge-center/20-standards-directives/5-european-elevator-safety-standards); [Lift Institute — EN 81-20 and EN 81-50](https://www.liftinstituut.com/knowledge-center/20-standards-directives/4-new-standards-en-81-20-and-en-81-50-harmonized-and-effective)). Critically for this course, EN 81 standards incorporate IEC 61508's methods, which has led to a specific classification for programmable electronics used in lift safety functions: **PESSRAL** — *Programmable Electronic Systems in Safety-Related Applications for Lifts*. PESSRAL is the formal recognition that a microcontroller-based circuit, not just relays and mechanical switches, can legally implement a lift safety function, provided it is designed, verified, and documented to the required integrity level.

**This is background/conceptual knowledge only.** *(Reminder: the automated lift used throughout this series is a tabletop educational prototype for classroom and laboratory use, not intended to carry people, and never connected to a real passenger or goods lift.)* The classroom prototype built across this series is **not** certified to IEC 61508, EN 81-20, EN 81-50, or PESSRAL, and none of the exercises in this course constitute a certification pathway. Understanding these standards is valuable because it tells you *what a real, certified lift controller must satisfy* and *why* real industrial designs look the way they do — redundant sensors, independently wired emergency-stop circuits, watchdog-supervised firmware, documented failure analysis — even though our prototype only borrows the ideas, not the certification.

## Level 3 — Engineering Application

Translating these concepts into a real design means applying a handful of concrete safety design patterns, all of which are directly applicable to the tabletop lift prototype even without formal certification:

**Emergency-stop handling.** The emergency-stop (E-stop) input must be read with the highest possible priority in firmware — ideally wired to a hardware interrupt pin rather than polled in the main loop, so that it is guaranteed to be noticed within microseconds regardless of what else the firmware is doing (recall Chapter 7's discussion of why a blocking `delay()` anywhere near this logic would be unacceptable). Beyond firmware, best practice is to wire the E-stop so that it can cut power to the motor driver *independently of the microcontroller's logic* — for example, through a relay or motor-driver enable line that is physically opened by the E-stop switch, not merely a GPIO pin the firmware reads and then decides to act on. This way, even if the firmware has crashed or hung, pressing the button still stops the motor.

**Obstacle detection before door closing.** Before commanding the door motor to close, the firmware should check an obstacle sensor (e.g., an IR break-beam or ultrasonic sensor) and refuse to proceed if the doorway is not clear, then re-check continuously while closing so that something entering mid-close still halts and reverses the door.

**Overload simulation and response.** A weight or current-sensing input can simulate an overloaded cabin; the firmware's required response is to refuse to move (or to stop and hold) rather than attempt motion under an unsafe load, mirroring how real lift controllers must respond to overload switches.

**Watchdog timers.** As introduced conceptually in Chapter 7, a hardware watchdog timer resets the MCU if the firmware fails to periodically "pet" it, providing a recovery path from an unanticipated firmware hang (e.g., an infinite loop caused by an unexpected sensor value) — turning "the system is frozen and unresponsive forever" into "the system reboots into a known, safe startup state."

**Sensor redundancy and plausibility checking.** A single floor sensor failing (stuck on, stuck off, or intermittent) should never silently produce incorrect behavior. Where two sensors could physically indicate the same or adjacent conditions, the firmware should check that their reported states are *plausible together* — and if two floor sensors report activation simultaneously in a way that should be physically impossible (e.g., the cabin appears to be at two floors at once), the firmware should treat this as a fault condition rather than trusting either reading, and move to a safe state instead of guessing.

**Safe-state design.** Every safety-relevant fault path in the design should have a clearly defined answer to "what does the system do now?" For the lift prototype, the general answer is: stop motor motion immediately, hold the current position if mechanically possible, do not attempt to open or close doors, and signal a fault condition (e.g., an LED or message) rather than silently continuing — this is the safe state the system falls back to on any detected fault, directly supporting outcome 11 of this course.

## Level 4 — Advanced Considerations

- **No system is 100% safe** — safety engineering is about reducing risk to an acceptable, documented, and justified level, not eliminating it; every SIL/ASIL rating is a probabilistic claim about failure rates, not a guarantee.
- **Diagnostic coverage has diminishing returns** — catching the last few percent of possible fault modes is disproportionately expensive, which is why real certified systems document exactly which faults are covered and which are explicitly out of scope.
- **Software-only safety has limits** — a firmware check can be defeated by the very fault (e.g., a hung CPU) it is meant to catch; this is why the E-stop should cut power via hardware, independent of software logic, rather than relying solely on the MCU reading a pin and "deciding" to respond.
- **Redundancy must be independent** — two sensors that share the same power rail, the same connector, or the same firmware read-routine are not truly independent; a single fault (e.g., a brown-out) can take both out simultaneously, defeating the purpose of redundancy.
- **Certification is a process, not a checkbox** — achieving a PESSRAL-recognized or IEC 61508-compliant design involves documented hazard analysis, traceable requirements, independent verification, and often third-party assessment; it is a substantial engineering and business undertaking, well beyond a single classroom project.
- **Commercial safety-rated MCUs exist for a reason** — parts such as Infineon AURIX (TriCore), which is ISO 26262-compliant and ASIL-D-capable with up to three independent 32-bit cores and dual-core lockstep ([Infineon AURIX TC2xx](https://www.infineon.com/products/microcontroller/32-bit-tricore/aurix-tc2xx)), and TI's Hercules TMS570/RM4 family, which uses dual-core lockstep and targets ISO 26262 applications such as safety PLCs and protection relays ([TI Hercules white paper](https://www.ti.com/lit/wp/spry178/spry178.pdf)), build redundancy into the silicon itself; a subset of STM32 H7/F7/G4 parts also ship with IEC 61508/IEC 60730-certified libraries and safety manuals, making them the closest safety-relevant option at hobbyist/education price points, useful context for why our prototype's STM32/Arduino-class hardware is a reasonable *teaching* platform even though it is not itself certified.

## Learning activity

**Discussion / troubleshooting question:** Identify what should happen if two floor sensors activate simultaneously in a way that should be physically impossible (e.g., "floor 1" and "floor 2" sensors both report the cabin present at the same instant). Walk through: (a) how the firmware could detect this as implausible, (b) what safe state it should enter, and (c) what information should be logged or signaled to help a technician diagnose the underlying fault afterward.

**Mini design challenge:** Define the safe state for the lift prototype if the emergency-stop button is pressed while the cabin is moving between floors. Specify, step by step: what happens to the motor, what happens to the doors, what (if anything) can safely be re-armed automatically versus what must require manual reset, and how your answer would change if the E-stop cuts motor power through hardware versus only through a firmware-read GPIO pin.

---

### Teaching Note

- **How to introduce the topic**: Start from a device students already trust without thinking about it — a microwave that won't run with the door open, a car that won't start in gear — and ask "what is that feature actually doing, and what would happen if it silently failed?"
- **Analogy to use in class**: The unattended iron's auto-off (Level 1) for fail-safe; a building's fire alarm system with two independent smoke detectors for redundancy and plausibility checking.
- **What students commonly misunderstand**: That "redundant" automatically means "safe" — emphasize that redundancy only helps if the backup is genuinely independent (separate power, separate wiring, separate failure modes), otherwise it is a false sense of security. Also common: confusing "fault" (an abnormal condition) with "failure" (the resulting loss of function) — a fault does not always become a failure if it is caught in time.
- **What live demonstration can be performed**: On a breadboard lift-prototype rig (or any motor + two switches setup), physically disconnect one "floor sensor" wire while the system is running and have students observe what the firmware does — ideally showing the difference between a naive version that misbehaves and a version with plausibility checking that enters a safe state.
- **Questions to ask during teaching**: "What's the difference between the system stopping and the system doing nothing wrong?" "If a sensor could fail in two different ways — stuck on or stuck off — does your fault check catch both?" "Who or what resets the system after a safe-state fault — should that ever happen automatically?"
- **How to assess whether students understood**: Give them a short fault scenario (e.g., "the door obstruction sensor's wire is cut") and ask them to state the hazard, the risk, the correct fail-safe behavior, and one plausibility check that could help detect it.
- **How to simplify further for beginners**: Reduce to a single rule: "when in doubt, stop and hold — never guess and keep moving." Skip the SIL/ASIL/PESSRAL vocabulary entirely for a first pass and revisit it once fail-safe vs. fail-operational is solid.
- **How advanced students can extend the activity**: Have them sketch (not implement) a basic hazard analysis table for the lift prototype — hazard, cause, current mitigation, residual risk — and compare it conceptually to what a real EN 81-20/50 assessment would additionally require.

---

**Next:** Chapter 9 surveys where embedded systems and microcontrollers are used across industry today, and grounds current market and technology trends — including the building-automation context of the lift case study — in cited 2026 research.
