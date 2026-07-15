# Embedded Systems and Microcontrollers with an Automated Lift Case Study

**Series overview, published 2026-07-10**

This series was planned instead of a single long-form article; see `planning-publishing-format-and-mcu-selection.md` for the full evaluation of Option A (single article) vs. Option B (series) and the reasoning behind the choice. Each chapter is self-contained enough to be assigned as one lab/lecture session, while the series as a whole builds toward a complete automated-lift embedded-systems case study.

## How this series is structured

Every chapter follows the same template:

1. **Chapter learning outcomes** — a subset of the outcomes below, specific to that chapter.
2. **Level 1 – Simple Understanding**: a daily-life analogy, no jargon.
3. **Level 2 – Technical Understanding**: the real electronic/software concept.
4. **Level 3 – Engineering Application**: how the concept is used in real system design.
5. **Level 4 – Advanced Considerations**: limitations, safety, performance, reliability, scalability, industry practice.
6. **Learning activity/activities**: a classroom activity, thought experiment, coding task, hardware observation, discussion question, mini design challenge, or troubleshooting question.
7. **Teaching Note**: instructor-facing guidance (how to introduce the topic, classroom analogy, common misunderstandings, a live demo idea, questions to ask, how to assess understanding, how to simplify further, and an extension for advanced students).

## Student learning outcomes (series-wide)

By the end of this series, students should be able to:

1. **Define** an embedded system and distinguish it from a general-purpose computer.
2. **Identify** the major hardware and software parts of an embedded system.
3. **Explain** the difference between a microcontroller and a microprocessor.
4. **Classify** microcontrollers by architecture, bit-width, and target application.
5. **Select** a microcontroller for a basic application using explicit, defensible criteria.
6. **Explain** how sensors, processors, and actuators work together in a control loop.
7. **Describe** a basic embedded product-development lifecycle (requirements → design → prototype → test → release).
8. **Interpret** block diagrams, flowcharts, and state diagrams for embedded systems.
9. **Distinguish** polling-based and state-machine/interrupt-driven firmware and choose appropriately.
10. **Design** a basic automated-lift prototype at block-diagram and component level.
11. **Identify** basic safety risks in an embedded electromechanical system and propose mitigations.
12. **Create and execute** a system test plan, including fault-injection tests.
13. **Suggest** concrete improvements to an existing embedded design.

## Chapter index

| # | Chapter | Primary outcomes covered |
|---|---|---|
| 1 | Introduction to Embedded Systems | 1, 2 |
| 2 | History and Evolution of Embedded Systems | 1, 7 |
| 3 | Understanding Microcontrollers | 2, 3 |
| 4 | Types and Families of Microcontrollers | 4 |
| 5 | How to Select a Microcontroller | 5 |
| 6 | Sensors, Actuators, and Communication Protocols | 6 |
| 7 | Embedded Firmware and Real-Time Systems | 8, 9 |
| 8 | Embedded System Safety and Reliability | 11 |
| 9 | Current Applications and Market Trends | 4, 7 |
| 10 | Automated Lift Controller Case Study | 10 |
| 11 | Hardware Design and Circuit Integration | 6, 10 |
| 12 | Firmware, Testing, and Future Improvements | 9, 12, 13 |

## Mandatory disclaimer for the case study (applies to every chapter that touches the lift)

The automated lift used throughout this series is a **tabletop educational prototype** for classroom and laboratory use. It:

- demonstrates embedded-systems concepts only;
- is **not** intended to carry people or any living being;
- must **never** be connected to, or used as, a real passenger lift or goods lift;
- is **not** a certified commercial lift controller and meets none of the certification requirements (e.g., EN 81-20/50) that a real lift installation requires.

## Related documents

- `planning-publishing-format-and-mcu-selection.md` — Option A/B analysis and the microcontroller research conclusion (Requirement 5).
- A laboratory package (BOM, wiring tables, test plans, rubrics, student/instructor material) follows this series as a separate deliverable.
