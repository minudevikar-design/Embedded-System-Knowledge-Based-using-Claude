# Chapter 5: How to Select a Microcontroller

## Chapter learning outcomes

- Select a microcontroller for a basic application using explicit, defensible criteria rather than familiarity or hype.
- Define what it means for a microcontroller to be "trending" using multiple measurable factors, and explain why popularity alone does not determine suitability.
- Compare current microcontroller families (STM32, ESP32, RP2040/RP2350, nRF52, RISC-V) against a consistent set of selection criteria.
- Justify a specific microcontroller recommendation for the automated-lift case study.

## Level 1 — Simple Understanding

Imagine you are choosing a kitchen knife. A big supermarket sells dozens of them: a small paring knife, a bread knife with a serrated edge, a heavy cleaver, a delicate filleting knife. If you ask "which knife is the best?", the honest answer is "it depends what you are cutting." The paring knife is wonderful for peeling an apple and useless for splitting a chicken carcass. The most popular knife on a cooking show is not automatically the right knife for your kitchen.

Choosing a microcontroller works the same way. New chips get released constantly, and social media, hobbyist forums, and YouTube channels are full of enthusiasm for whichever board is newest or cheapest that month. But a designer's job is not to pick the trendiest tool — it is to pick the tool that best fits the job, the budget, the team's skills, and the safety requirements of the project at hand.

## Level 2 — Technical Understanding

To select a microcontroller responsibly, a designer needs an explicit checklist rather than a gut feeling. The following criteria are all measurable or at least clearly explainable, and a real selection decision should weigh several of them together:

- **Recent product releases** — is the manufacturer still actively releasing new variants, or has the family stalled?
- **Industrial adoption** — is the chip designed into products sold at scale in factories, vehicles, or infrastructure, not just hobby kits?
- **Manufacturer investment** — is the vendor putting engineering resources (new silicon, new software tools) behind the family?
- **Developer ecosystem** — how many third-party libraries, example projects, and community forum answers exist?
- **Distributor availability** — can you actually buy the part in the quantity you need, in stock, without a multi-month lead time?
- **Documentation quality** — are datasheets, reference manuals, and application notes complete, accurate, and kept up to date?
- **Academic adoption** — do universities and training programs teach on this family, producing a pipeline of engineers who already know it?
- **Community activity** — are forums, chat channels, and issue trackers actively answering questions in the current year, not just archived from a decade ago?
- **Toolchain support** — are there mature, actively maintained compilers, debuggers, and IDEs (commercial or open-source)?
- **Real-time capability** — does the chip offer deterministic timers, interrupt latency guarantees, and DMA suitable for control-loop work?
- **AI support** — does the chip or vendor toolchain support on-device machine-learning inference (relevant for an increasing share of new designs)?
- **Wireless integration** — does the chip include or easily pair with Wi-Fi, Bluetooth, or another radio, if the application needs connectivity?
- **Security features** — does the chip provide secure boot, hardware cryptography, or a trusted execution environment?
- **Functional-safety features** — does the family offer certified or certifiable safety documentation (lockstep cores, safety manuals, compliance with IEC 61508 or ISO 26262)?
- **Long-term availability** — has the manufacturer committed to a multi-year (ideally 10+ year) production guarantee, important for products that cannot be easily redesigned?
- **Cost** — unit price at the production volume you actually need, not just the price of a single hobbyist breakout board.
- **Search interest, where reliable** — general public interest can be a weak signal of ecosystem momentum, but it is the least reliable criterion on this list and should never be used alone.
- **Employment/industry relevance** — does knowing this family help a graduate get hired, i.e., do job postings ask for it?
- **Suitability for the specific application** — does the chip's peripheral set, power budget, and package actually fit the product being designed?

It is important to state this plainly: **a hobby board being popular does not automatically make it the most suitable microcontroller for a given job.** A chip can dominate hobbyist forums and maker videos while being a poor fit for an industrial or safety-relevant product, and conversely a chip that is nearly invisible outside industry (like a certified safety MCU) can be the only correct choice for certain applications. "Trending" is a description of momentum and attention across the criteria above — it is not, by itself, a recommendation.

## Level 3 — Engineering Application

Applying these criteria to a real decision requires comparing specific families side by side rather than relying on general reputation. The table below compares three families that dominate current hobbyist-to-professional design (STM32, ESP32, RP2040/RP2350), with nRF52 and RISC-V (using CH32V003 as the representative low-cost example) noted as adjacent categories worth knowing.

| Criterion | STM32 (ARM Cortex-M) | ESP32 family | RP2040 / RP2350 |
|---|---|---|---|
| Recent releases | Continuous — STM32H7, G4, U5, and newer lines actively released | Continuous — S3, C3, C6 variants added recently, strong for wireless IoT | RP2040 established; RP2350 successor adds more performance and security features |
| Industrial adoption | Very strong — control systems, robotics, motor control, industrial automation | Growing — mainly low-cost wireless IoT products, less common in heavy industrial control | Limited in heavy industry; strong in cost-driven consumer and education products |
| Ecosystem / toolchain | Mature — STM32CubeIDE, HAL/LL libraries, huge third-party support, ST-Link debugging built into Nucleo boards | Mature and very approachable — Arduino-IDE and ESP-IDF support, large maker community | Mature and beginner-friendly — official C SDK and MicroPython, plus the unique PIO subsystem |
| Academic adoption | High — used across required coursework at institutions such as UC San Diego's embedded-systems extension program; Nucleo boards common in university labs | Moderate — popular in maker-oriented courses and personal projects | Growing fast in introductory courses due to low price and simple onboarding |
| Wireless integration | Requires an external module or companion chip in most variants | Built-in Wi-Fi and Bluetooth Low Energy on nearly every variant — a core strength | Not built-in on RP2040; requires an add-on module (e.g., on the Pico W board) |
| Real-time capability | Excellent — precise hardware timers, DMA, high-performance ADCs, CAN/Ethernet support on many parts | Good, but the Wi-Fi/BLE stack can introduce timing jitter if not carefully managed | Good general-purpose timing; the PIO subsystem allows custom deterministic bit-banged protocols |
| Safety-certified variants | Closest available at accessible price points — STM32H7/F7/G4 subset ships with IEC 61508 / IEC 60730-certified libraries and safety manuals | None | None |
| Cost | Low to moderate depending on variant; Nucleo boards typically $15-$25 | Very low — among the most capable IoT MCUs at their price point | Very low — aggressive pricing helped disrupt the market |
| Best-known limitation | Steeper learning curve than beginner-friendly boards; more setup overhead | Not designed for safety-relevant or hard industrial-control duty; wireless stack adds complexity and attack surface | No native wireless on RP2040; less industrial peripheral depth than STM32 |

## Level 4 — Advanced Considerations

- **"Trending" is multidimensional, not a leaderboard.** A family can lead on cost and community buzz while trailing badly on functional-safety documentation; always name which criterion you mean before calling something "trending."
- **Certification cannot be bolted on later.** STM32's safety-manual subset (H7/G4-class parts) is the closest accessible option to certified safety hardware, but it is still not equivalent to AURIX or Hercules, which are designed from silicon up for ISO 26262/ASIL-D or IEC 61508 compliance; true certified parts remain outside typical classroom budgets.
- **Wireless convenience is also a security and compliance obligation.** Choosing ESP32 or nRF52 for built-in radio means inheriting regional radio-certification requirements and an ongoing responsibility to patch the Wi-Fi/BLE stack.
- **Academic popularity shapes hiring pipelines.** Because STM32 is embedded in many university curricula (Nucleo boards with integrated ST-Link debuggers are common lab hardware), graduates are statistically more likely to already know it — a real, if indirect, industry-relevance signal.
- **Common pedagogical path matters for teaching sequencing.** Many programs start students on Arduino/AVR for conceptual foundations, then transition to STM32 within three to six months as students move toward professional-grade development — instructors should plan curriculum around this transition rather than fighting it.
- **In lift-adjacent industrial contexts, the standard — not the chip's spec sheet — often decides the shortlist.** EN 81-50 and its incorporation of IEC 61508-based methods for Programmable Electronic Systems in Safety-Related Applications for Lifts (PESSRAL) mean that, for any real (non-educational) elevator controller, the certification story of AURIX/Hercules-class hardware, not raw capability, is usually the deciding factor.

## Verdicts by category

**Most popular among hobbyists.** ESP32 wins this category clearly — its low cost, built-in wireless, and enormous maker-community content volume make it the default choice for personal and hobby projects.

**Most relevant for education.** This category splits in two directions rather than producing one winner: RP2040/RP2350 is best for absolute beginners because of its low price, simple SDK, and forgiving toolchain, while STM32 Nucleo boards are best for students who are progressing toward industry-standard, professional embedded development.

**Most relevant for industrial control.** STM32 wins general industrial control thanks to its deterministic timers, DMA, high-performance ADCs, and CAN/Ethernet support; for certified safety-critical industrial control specifically, AURIX and Hercules are the relevant families instead.

**Most suitable for wireless IoT.** ESP32 wins this category outright, because built-in Wi-Fi and Bluetooth Low Energy are core, first-class features of nearly every variant in the family.

**Most suitable for motor-control applications.** STM32 wins here, driven by its precise hardware timer arrays, dedicated motor-control peripherals, and mature control-loop libraries.

**Most suitable for safety-related applications.** None of the three low-cost boards discussed above (STM32 general-purpose parts, ESP32, RP2040) are formally safety-certified. The STM32 H7/G4 safety-manual subset is the closest option available at accessible price points, but true certified parts — AURIX and Hercules — sit outside typical classroom and hobbyist budgets.

**Best fit for the automated lift prototype specifically.** For the tabletop educational lift used throughout this series (a reminder: it is a prototype for classroom and laboratory use only, is not designed to carry people, must never be connected to a real passenger or goods lift, and is not a certified commercial lift controller), the recommended primary choice is an STM32 Nucleo board — for example the F446RE or G474RE — because of its high timer/PWM/GPIO count for simultaneous motor, door, and sensor control, its strength in motor-control peripherals, and its safety-manual documentation lineage. ESP32 is the recommended alternative if the project is extended to include wireless floor-status telemetry, and RP2040 is the recommended budget alternative where minimum cost is the priority.

## Learning activity

**Mini design challenge.** You are given three separate project briefs. For each one, select an MCU family from this chapter and justify your choice using at least four of the criteria listed in Level 2:

1. A battery-powered, wireless soil-moisture sensor that reports readings once per hour and must run for a year on a coin cell.
2. A 4-axis motor controller for a small industrial pick-and-place arm.
3. A $2 bill-of-materials blinking-LED toy for a cereal-box giveaway.

Write one paragraph per brief. Each paragraph must name the chosen family, cite the specific criteria that drove the choice, and explicitly note any criteria on which your chosen family is weak.

---

### Teaching Note

- **How to introduce the topic**: Start with the kitchen-knife analogy from Level 1 before showing the comparison table — students should internalize "fit for purpose, not fame" before being handed part numbers.
- **What analogy to use in class**: Extend the knife analogy into a short "shopping list" exercise: give students a fictitious kitchen task (carve a turkey, peel a grape, cut bread) and have them pick a knife, then map the exercise onto picking an MCU for a fictitious product brief.
- **What students commonly misunderstand**: Students frequently conflate "popular" with "best" and assume the newest or most-discussed chip online must be objectively superior; explicitly walk through the verdicts-by-category section to show that different jobs produce different winners.
- **What live demonstration can be performed**: Project the comparison table and have the class vote, criterion by criterion, on which family "wins" that row — then reveal that the overall winner changes depending on which criteria the class weighted most heavily.
- **What questions to ask during teaching**: "If cost were the only criterion, which family wins?" "If safety certification were the only criterion, does any of our three main families actually qualify?" "Why might a company still choose an 8-bit AVR chip in 2026 even though 32-bit ARM parts are more capable?"
- **How to assess whether students understood**: Have each student write a two-sentence justification for an MCU choice on an unfamiliar brief (not one used in class) and check whether they cite specific criteria rather than general reputation.
- **How to simplify further for beginners**: Reduce the eighteen-item criteria list to five for a first pass — cost, ecosystem/documentation, wireless need, real-time need, and safety need — then reintroduce the rest once students are comfortable.
- **How advanced students can extend the activity**: Have them research one criterion in depth (e.g., long-term availability commitments, or the exact scope of an STM32 safety manual) and present findings on where the chapter's summary might be incomplete or where the picture has changed since the sources were gathered.

### References

- Research and Markets, Microcontroller Market Report: https://www.researchandmarkets.com/reports/5939319/microcontroller-market-report
- Grand View Research, Microcontroller Market Industry Analysis: https://www.grandviewresearch.com/industry-analysis/microcontroller-market
- AEST Techno, RISC-V vs ARM vs x86 Market 2026: https://www.aestechno.com/en/risc-v-2026-arm-x86-market/
- FindMyChip, Top 10 Microcontrollers 2025 Comparison: https://www.findmychip.com/blog/top-10-microcontrollers-2025-comparison
- EG3, STM32 vs ESP32 vs RP2040: https://eg3.com/embedded/stm32vsesp32vsrp2040/
- Hackster.io, Embedded World 2026 Field Report: https://www.hackster.io/news/embedded-world-2026-a-field-report-on-the-latest-in-embedded-electronics-a20d0c2fa366
- OMR Global, Industrial Microcontroller Market: https://www.omrglobal.com/industry-reports/industrial-microcontroller-market
- Infineon, AURIX TC2xx Product Page: https://www.infineon.com/products/microcontroller/32-bit-tricore/aurix-tc2xx
- Texas Instruments, Hercules Safety MCU White Paper: https://www.ti.com/lit/wp/spry178/spry178.pdf
- UC San Diego Extended Studies, Introduction to Embedded Systems (ECE-40153): https://extendedstudies.ucsd.edu/courses/introduction-to-embedded-systems-ece-40153
- Academia.edu, Application of the Nucleo STM32 Module in Teaching Microprocessor Techniques: https://www.academia.edu/145282672/Application_of_the_Nucleo_STM32_module_in_teaching_microprocessor_techniques_in_automatic_control
- Piest Systems, Arduino vs STM32: https://piestsystems.com/arduino-vs-stm32/
- Lift Institute, European Elevator Safety Standards: https://www.liftinstituut.com/knowledge-center/20-standards-directives/5-european-elevator-safety-standards

> Based on the defined selection criteria and the sources available as of July 10, 2026, the STM32 family — particularly its Nucleo development boards — appears to be one of the most relevant current options for this educational automated-lift application, with ESP32 and RP2040 as strong alternatives depending on whether wireless connectivity or minimum cost is prioritized. The evidence does not support declaring one universal "most trending" microcontroller; suitability depends on the selection criteria applied.

---

**Next:** Chapter 6 shifts from the processor itself to the sensors, actuators, and communication protocols that connect a microcontroller to the physical world.
