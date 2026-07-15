# Planning Note: Publishing Format & Microcontroller Selection

Prepared 2026-07-10, before drafting the final article/series on Embedded Systems, Microcontrollers, and the Automated Lift Case Study.

---

## 1. One Article vs. a Series — Evaluation

The requested scope spans 14+ major topics (fundamentals, history, MCU architecture/families, market trends, hardware design, firmware, safety, the lift case study, two firmware versions with full code, testing, standards, references) plus cross-cutting additions (learning outcomes, 4-level explanations, per-section activities, instructor "Teaching Notes," a full lab package, and future-article recommendations). Below is an honest comparison of the two ways to publish this.

### Option A: One Complete Long-Form Article

| Item | Estimate |
|---|---|
| Word count | ~22,000–30,000 words (code listings add ~2,000–4,000 words on top) |
| Reading time | ~100–135 minutes straight through (at ~220 wpm), longer with activities/code |
| Best format | Word document (.docx) or PDF with a table of contents, bookmarks, and anchor navigation — not a blog-style web article |

**Advantages**
- Single source of truth — no cross-referencing between files.
- Good as a reference manual or a printed handbook for a lab course.
- Narrative continuity: history → architecture → hardware → firmware → case study flows as one story.
- Easier to search (Ctrl+F) once open.

**Disadvantages**
- At 25,000+ words it exceeds what most readers finish in one sitting; risk of skimming or abandoning.
- Progressive levels (1–4), Teaching Notes, and activities scattered every few pages become visually exhausting rather than pedagogically useful.
- Hard to assign as weekly coursework — an instructor can't cleanly assign "week 3" from a monolithic file.
- Any future edit (e.g., updating the MCU comparison) means re-touching one giant file.
- Two full firmware versions plus a lab-package explanation inside the same document makes it feel like three deliverables stapled together.

**Suggested section order if chosen** (16 sections): Learning Outcomes → Introduction & Embedded Systems Fundamentals (Level 1–4) → History & Evolution → Microcontrollers vs Microprocessors → MCU Architecture → MCU Families & Market Trends (research conclusion) → Sensors/Actuators/Protocols → Hardware Design for the Lift Prototype → Safety & Standards → Automated Lift Case Study (tabletop prototype) → Firmware v1 (Polling) → Firmware v2 (State Machine) → Comparison Table → Testing → Laboratory Package Overview → References & Future Articles.

### Option B: Structured Series (Chapters)

Using your suggested 12-chapter outline, each chapter would run **1,500–3,000 words** (8–15 min reading time), with its own learning outcomes, progressive levels, activities, and one Teaching Note. The firmware chapters (11–12) would carry the bulk of the code.

**Advantages**
- Matches how graduate courses and labs are actually taught: one chapter ≈ one week/session.
- Each chapter can be assessed, revised, or re-issued independently (e.g., update Chapter 4 when a new MCU family launches without touching Chapter 1).
- Progressive levels and activities land naturally at chapter scale instead of being crammed into a mega-document.
- Easier to hand students only what they need for a given lab session.
- Chapters can later be compiled into a single handbook (PDF/docx) as a "collected edition" — you get both formats from one investment.

**Disadvantages**
- More files to manage; requires a consistent template across chapters to avoid drift.
- Narrative continuity between chapters has to be deliberately maintained (recaps, forward references).
- Slightly more overhead up front (front matter, index, per-chapter references).

### Recommendation

**Option B (structured series) is the better fit for graduate students**, especially since you're teaching this material, not just publishing it. Reasons: it matches weekly lab pacing, keeps each Teaching Note and activity tied to a digestible unit, allows independent updates (e.g., the MCU trend chapter ages faster than the history chapter), and still lets you assemble a compiled single-document "course handbook" afterward from the same content — so choosing the series doesn't cost you Option A's benefit.

That said, **per your original instructions, the article will not be split into a series unless you approve that format.** If you don't approve, the default is Option A, built to the original single-article structure with the section order above.

---

## 2. Microcontroller Selection — Research Conclusion (Requirement 5)

### Defining "trending"

For this article, *trending* is defined as a composite of measurable/observable signals as of **2026-07-10**: recent product releases, industrial design-win activity, manufacturer investment, developer ecosystem size, distributor stock availability, documentation quality, academic adoption, community activity, toolchain maturity, real-time capability, AI/ML support, wireless integration, security features, functional-safety certification, long-term availability commitments, unit cost, and (where available) search/employment demand. No single hobbyist popularity ranking is treated as sufficient evidence on its own.

### Three-family comparison

| Criterion | STM32 (ARM Cortex-M) | ESP32 (Xtensa/RISC-V) | RP2040 / RP2350 (Cortex-M0+/Hazard3) |
|---|---|---|---|
| Recent releases | Continuous (G4, H7, U5, N6 lines active) | ESP32-S3/C3/C6 shipping in volume | RP2350 (2024) adds RISC-V option |
| Industrial adoption | Strong — motor control, robotics, automation | Growing in IoT gateways/sensors | Niche — PIO used for custom protocol/timing tasks |
| Ecosystem/toolchain | Mature: STM32CubeIDE, HAL/LL, large forum base | Mature: ESP-IDF, Arduino, MicroPython | Mature but newer: Pico SDK, MicroPython, Arduino core |
| Academic adoption | High and rising (Nucleo boards standard in several university programs) | High for IoT-focused courses | High for intro/low-cost courses |
| Wireless integration | Requires companion module | Native Wi-Fi + BLE | None on-die (needs companion module) |
| Real-time capability | Strong — advanced timers, DMA, deterministic interrupts | Adequate — dual-core lets radio and app separate | Strong for bit-banged/precise timing via PIO |
| Safety-certified variants | Yes for a subset (STM32H7/G4 families have IEC 61508/IEC 60730 safety manuals) | No | No |
| Cost (dev board) | $15–$25 (Nucleo) | $5–$10 | $4–$8 |
| Best-known limitation | Steeper learning curve than Arduino-style boards | Not deterministic enough for hard real-time safety loops | No native wireless; smaller peripheral set than STM32 |

*(RISC-V MCUs such as CH32V003 and Infineon's automotive RISC-V AURIX line are noted as a fast-growing fourth category — approaching ~25% combined market share across processors/MCUs/AI accelerators by some 2026 market estimates — but are not yet the default choice for a classroom lift prototype due to a thinner beginner-education toolchain today.)*

### Category verdicts (not a single winner)

- **Most popular among hobbyists:** ESP32, on the strength of its Arduino/ESP-IDF ecosystem and built-in wireless.
- **Most relevant for education:** Split — RP2040 for absolute beginners (lowest cost, simplest toolchain), STM32 Nucleo for students progressing toward professional/industrial practice.
- **Most relevant for industrial control:** STM32, and for safety-rated industrial control, Infineon AURIX or TI Hercules (outside hobbyist price range).
- **Most suitable for wireless IoT:** ESP32.
- **Most suitable for motor-control applications:** STM32 (advanced timers, dedicated motor-control peripherals/libraries).
- **Most suitable for safety-related applications:** None of the three low-cost boards carry formal safety certification; STM32's H7/G4 safety-manual subset is the closest available at this price point, and true certified safety MCUs (AURIX, Hercules) sit outside typical classroom budgets.
- **Best fit for the automated lift prototype:** **STM32 (Nucleo line, e.g., F446RE or G474RE)** — best match for the timer/PWM/GPIO count needed to drive cabin motor + door actuator + multiple sensors simultaneously, strongest motor-control peripheral set, and good safety-manual documentation to teach safety concepts even without certification. **ESP32 is the recommended alternative** if the project is extended with a wireless floor-status dashboard. **RP2040 is the recommended budget alternative** for a first pass with fewer peripherals.

### Required hedged phrasing for the article

"Based on the defined selection criteria and the sources available as of July 10, 2026, the STM32 family — particularly its Nucleo development boards — appears to be one of the most relevant current options for this educational automated-lift application, with ESP32 and RP2040 as strong alternatives depending on whether wireless connectivity or minimum cost is prioritized. The evidence does not support declaring one universal 'most trending' microcontroller; suitability depends on the selection criteria applied."

---

Sources consulted: [RISC-V in 2026 market share](https://www.aestechno.com/en/risc-v-2026-arm-x86-market/), [Microcontroller Market Report 2026](https://www.researchandmarkets.com/reports/5939319/microcontroller-market-report), [Best Microcontrollers 2025/2026 comparison](https://www.findmychip.com/blog/top-10-microcontrollers-2025-comparison), [STM32 vs ESP32 vs RP2040 2026 Decision Tree](https://eg3.com/embedded/stm32vsesp32vsrp2040/), [EN 81-20/EN 81-50 lift standards](https://www.liftinstituut.com/knowledge-center/20-standards-directives/5-european-elevator-safety-standards), [Infineon AURIX functional safety](https://www.infineon.com/products/microcontroller/32-bit-tricore/aurix-tc2xx), [TI Hercules safety MCUs](https://www.ti.com/lit/wp/spry178/spry178.pdf), [UC San Diego embedded systems curriculum](https://extendedstudies.ucsd.edu/courses/introduction-to-embedded-systems-ece-40153), [STM32 Nucleo academic use](https://www.academia.edu/145282672/Application_of_the_Nucleo_STM32_module_in_teaching_microprocessor_techniques_in_automatic_control).
