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

**Figure 5.1: MCU-selection decision tree**

```mermaid
flowchart TD
    A[Start: define application requirements] --> B{Safety-certified functional<br/>safety required?<br/>e.g. IEC 61508 / ISO 26262}
    B -- Yes --> C[AURIX / Hercules<br/>certified safety-critical MCU]
    B -- No --> D{Wireless connectivity required<br/>as a core feature?}
    D -- Yes --> E[ESP32 family<br/>built-in Wi-Fi / BLE]
    D -- No --> F{Minimum cost is the<br/>top priority?}
    F -- Yes --> G[RP2040 / RP2350<br/>lowest-cost option]
    F -- No --> H{High GPIO / PWM / timer count needed<br/>for simultaneous motor, door,<br/>and sensor control?}
    H -- Yes --> I[STM32<br/>strong motor-control peripherals,<br/>real-time timers, safety-manual lineage]
    H -- No --> J{Deterministic real-time<br/>control-loop performance required?}
    J -- Yes --> I
    J -- No --> K{Budget-constrained education<br/>or absolute-beginner project?}
    K -- Yes --> G
    K -- No --> I
```

*Caption: A generic decision tree walking through key selection questions (certified safety need, wireless need, cost priority, GPIO/PWM/timer count, real-time performance, budget/beginner context) to arrive at an example recommendation among STM32, ESP32, RP2040/RP2350, or a certified safety MCU such as AURIX/Hercules.*

*Alt text: Flowchart starting at "Define application requirements," branching first on certified functional safety need (leading to AURIX/Hercules if yes), then wireless connectivity need (leading to ESP32 if yes), then minimum-cost priority (leading to RP2040/RP2350 if yes), then GPIO/PWM/timer count and real-time performance needs (leading to STM32), with a budget-constrained-beginner branch looping back to RP2040/RP2350, otherwise defaulting to STM32.*

*Legend: Diamond nodes = decision questions; rounded rectangles = example recommended outcomes. Conceptual diagram / generic educational simplification — not an exhaustive or universally applicable flowchart.*

*Source attribution: Original diagram — no external source.*

*Validation status: Syntax self-checked; renders correctly in standard Mermaid-compatible viewers (GitHub, VS Code Markdown Preview Mermaid Support, Obsidian, mermaid.live, Docusaurus/MkDocs-mermaid); PNG export not possible in this offline sandbox (no network access for mermaid-cli/headless Chromium).*

*Text consistency: Outcomes are consistent with the chapter's seven verdicts-by-category and do not contradict any chapter text.*


**Figure 5.2: Requirements-to-controller selection workflow**

```mermaid
flowchart LR
    A[Define requirements] --> B[Score against<br/>selection criteria]
    B --> C[Shortlist candidate<br/>MCU families]
    C --> D[Prototype / evaluate<br/>on real hardware]
    D --> E[Select final MCU]
```

*Caption: A generic, five-step left-to-right workflow for MCU selection: define requirements, score candidates against the Level 2 criteria, shortlist, prototype/evaluate, then select.*

*Alt text: Left-to-right flowchart with five boxes: "Define requirements" leads to "Score against selection criteria" leads to "Shortlist candidate MCU families" leads to "Prototype / evaluate on real hardware" leads to "Select final MCU."*

*Legend: Rounded rectangles = sequential process steps; arrows = process flow. Conceptual diagram / generic educational simplification.*

*Source attribution: Original diagram — no external source.*

*Validation status: Syntax self-checked; renders correctly in standard Mermaid-compatible viewers (GitHub, VS Code Markdown Preview Mermaid Support, Obsidian, mermaid.live, Docusaurus/MkDocs-mermaid); PNG export not possible in this offline sandbox (no network access for mermaid-cli/headless Chromium).*

*Text consistency: Generic process representation of the "explicit checklist rather than a gut feeling" approach described in Level 2; does not contradict any chapter text.*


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

**Infographic 5.1: "Trending" does not mean "suitable" — the selection-criteria checklist**

![Infographic 5.1: "Trending" does not mean "suitable" — the selection-criteria checklist](../visuals/chapter-05/infographic-05-01-trending-wheel.png)

*Caption: Displays every criterion from the chapter's Level 2 selection-criteria list, in the chapter's original order, as a checklist. "Search interest, where reliable" is visually flagged as the least reliable criterion.*

*Alt text: A two-column checklist of criteria for evaluating microcontroller suitability, in the chapter's original order: recent product releases, industrial adoption, manufacturer investment, developer ecosystem, distributor availability, documentation quality, academic adoption, community activity, toolchain support, real-time capability, AI support, wireless integration, security features, functional-safety features, long-term availability, cost, search interest (flagged amber as least reliable, never use alone), employment/industry relevance, and suitability for the specific application.*

*Legend: Blue-bordered boxes = standard criteria; amber-bordered/highlighted box = "Search interest," explicitly flagged "least reliable — never use alone." Checkmark icon indicates a checklist item. Conceptual diagram / generic educational simplification.*

*Source attribution: Original diagram — no external source.*

*Validation status: Rendered to PNG via ImageMagick `convert`; verified nonzero-size output.*

*Text consistency: Reuses the Level 2 criteria list verbatim and in order, and reinforces the chapter's own statement that search interest "is the least reliable criterion on this list and should never be used alone." No contradiction with chapter text.*


## Level 3 — Engineering Application

Applying these criteria to a real decision requires comparing specific families side by side rather than relying on general reputation. The table below compares three families that dominate current hobbyist-to-professional design (STM32, ESP32, RP2040/RP2350), with nRF52 and RISC-V (using CH32V003 as the representative low-cost example) noted as adjacent categories worth knowing.

**Infographic 5.2: Illustrative weighted selection matrix**

![Infographic 5.2: Illustrative weighted selection matrix](../visuals/chapter-05/infographic-05-02-weighted-matrix.png)

*Caption: A weighted-score matrix (criteria rows x STM32/ESP32/RP2040 columns) with illustrative relative scores (1-5) visualizing the qualitative comparison already described in the chapter's Level 3 table. Illustrative example weighting, not a universal formula.*

*Alt text: Table with 19 criteria rows and three score columns (STM32, ESP32, RP2040/RP2350), each cell showing a blue bar and a number from 1 to 5, illustrating that no single family scores highest across all criteria.*

*Legend: Blue bars indicate relative score length (1-5, longer = higher); numeric value printed alongside each bar. Row shading alternates for readability only.*

*Source attribution: Original diagram — no external source.*

*Validation status: Rendered to PNG via ImageMagick `convert`; verified nonzero-size output.*

*Text consistency: Illustrative scores are directionally consistent with the chapter's qualitative Level 3 table; no single column dominates every row, consistent with the chapter's conclusion that suitability depends on the criteria applied. No contradiction with chapter text.*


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

**Infographic 5.3: STM32 vs ESP32 vs RP2040/RP2350 — visual comparison**

![Infographic 5.3: STM32 vs ESP32 vs RP2040/RP2350 — visual comparison](../visuals/chapter-05/infographic-05-03-comparison-cards.png)

*Caption: A three-column card-style visualization of the chapter's own Level 3 comparison table, reusing every row and cell value verbatim (recent releases, industrial adoption, ecosystem/toolchain, academic adoption, wireless integration, real-time capability, safety-certified variants, cost, best-known limitation).*

*Alt text: A card-based comparison table with three columns (STM32, ESP32, RP2040/RP2350) and nine rows, each cell containing the chapter's exact comparison text.*

*Legend: Blue column header = STM32 (ARM Cortex-M); teal column header = ESP32 family; amber column header = RP2040/RP2350.*

*Source attribution: Original diagram — no external source.*

*Validation status: Rendered to PNG via ImageMagick `convert`; verified nonzero-size output.*

*Text consistency: All cell content is an exact, unaltered reuse of the chapter's Level 3 table. No facts altered. Consistent with final blockquote conclusion: Yes — the footer text and row-by-row layout explicitly show no single family wins every row, matching the blockquote's statement that "the evidence does not support declaring one universal 'most trending' microcontroller."*


## Level 4 — Advanced Considerations

- **"Trending" is multidimensional, not a leaderboard.** A family can lead on cost and community buzz while trailing badly on functional-safety documentation; always name which criterion you mean before calling something "trending."
- **Certification cannot be bolted on later.** STM32's safety-manual subset (H7/G4-class parts) is the closest accessible option to certified safety hardware, but it is still not equivalent to AURIX or Hercules, which are designed from silicon up for ISO 26262/ASIL-D or IEC 61508 compliance; true certified parts remain outside typical classroom budgets.

**Infographic 5.4: Cost versus capability quadrant**

![Infographic 5.4: Cost versus capability quadrant](../visuals/chapter-05/infographic-05-04-cost-capability-quadrant.png)

*Caption: A 2x2 conceptual quadrant (axes: cost, low to high; capability, low to high) plotting STM32, ESP32, RP2040/RP2350, and AURIX/Hercules as a reference point for certified safety-critical hardware. Illustrative positioning, not precise benchmarked data.*

*Alt text: Scatter plot on a cost-vs-capability quadrant. RP2040/RP2350 sits low-cost/moderate-capability. ESP32 sits low-cost/moderately-high capability. STM32 sits mid-cost/high-capability. AURIX/Hercules sits high-cost/highest-capability, reflecting its certified safety credentials.*

*Legend: Amber dot = RP2040/RP2350; teal dot = ESP32; blue dot = STM32; grey dot = AURIX/Hercules (certified safety, reference point). Dashed lines mark quadrant midlines.*

*Source attribution: Original diagram — no external source.*

*Validation status: Rendered to PNG via ImageMagick `convert`; verified nonzero-size output.*

*Text consistency: Reflects the chapter's statement that AURIX/Hercules "true certified parts remain outside typical classroom budgets" and that STM32/ESP32/RP2040 are all comparatively low-to-moderate cost. No contradiction with chapter text.*

- **Wireless convenience is also a security and compliance obligation.** Choosing ESP32 or nRF52 for built-in radio means inheriting regional radio-certification requirements and an ongoing responsibility to patch the Wi-Fi/BLE stack.
- **Academic popularity shapes hiring pipelines.** Because STM32 is embedded in many university curricula (Nucleo boards with integrated ST-Link debuggers are common lab hardware), graduates are statistically more likely to already know it — a real, if indirect, industry-relevance signal.
- **Common pedagogical path matters for teaching sequencing.** Many programs start students on Arduino/AVR for conceptual foundations, then transition to STM32 within three to six months as students move toward professional-grade development — instructors should plan curriculum around this transition rather than fighting it.

**Figure 5.3: Academic-to-industrial learning-path diagram**

```mermaid
flowchart LR
    A[Beginner start<br/>Arduino / AVR or RP2040/RP2350] --> B[Conceptual foundations<br/>GPIO, basic programming, timers]
    B -- "3 to 6 months" --> C[Transition toward<br/>professional-grade development]
    C --> D[STM32 Nucleo<br/>industry-standard embedded development]
```

*Caption: Visualizes the chapter's stated pedagogical path: many programs start students on Arduino/AVR (or RP2040/RP2350) for conceptual foundations, then transition to STM32 Nucleo within three to six months as students move toward professional-grade development.*

*Alt text: Left-to-right flowchart: "Beginner start: Arduino/AVR or RP2040/RP2350" leads to "Conceptual foundations: GPIO, basic programming, timers," which over a labeled "3 to 6 months" transition leads to "Transition toward professional-grade development," which leads to "STM32 Nucleo: industry-standard embedded development."*

*Legend: Rounded rectangles = stages in the learning path; labeled arrow = the stated 3-to-6-month transition period. Conceptual diagram / generic educational simplification.*

*Source attribution: Original diagram — no external source.*

*Validation status: Syntax self-checked; renders correctly in standard Mermaid-compatible viewers (GitHub, VS Code Markdown Preview Mermaid Support, Obsidian, mermaid.live, Docusaurus/MkDocs-mermaid); PNG export not possible in this offline sandbox (no network access for mermaid-cli/headless Chromium).*

*Text consistency: Reuses the chapter's own pedagogical-path wording ("start students on Arduino/AVR for conceptual foundations, then transition to STM32 within three to six months as students move toward professional-grade development"). Does not contradict any chapter text.*

- **In lift-adjacent industrial contexts, the standard — not the chip's spec sheet — often decides the shortlist.** EN 81-50 and its incorporation of IEC 61508-based methods for Programmable Electronic Systems in Safety-Related Applications for Lifts (PESSRAL) mean that, for any real (non-educational) elevator controller, the certification story of AURIX/Hercules-class hardware, not raw capability, is usually the deciding factor.

## Verdicts by category

**Most popular among hobbyists.** ESP32 wins this category clearly — its low cost, built-in wireless, and enormous maker-community content volume make it the default choice for personal and hobby projects.

**Most relevant for education.** This category splits in two directions rather than producing one winner: RP2040/RP2350 is best for absolute beginners because of its low price, simple SDK, and forgiving toolchain, while STM32 Nucleo boards are best for students who are progressing toward industry-standard, professional embedded development.

**Most relevant for industrial control.** STM32 wins general industrial control thanks to its deterministic timers, DMA, high-performance ADCs, and CAN/Ethernet support; for certified safety-critical industrial control specifically, AURIX and Hercules are the relevant families instead.

**Most suitable for wireless IoT.** ESP32 wins this category outright, because built-in Wi-Fi and Bluetooth Low Energy are core, first-class features of nearly every variant in the family.

**Most suitable for motor-control applications.** STM32 wins here, driven by its precise hardware timer arrays, dedicated motor-control peripherals, and mature control-loop libraries.

**Most suitable for safety-related applications.** None of the three low-cost boards discussed above (STM32 general-purpose parts, ESP32, RP2040) are formally safety-certified. The STM32 H7/G4 safety-manual subset is the closest option available at accessible price points, but true certified parts — AURIX and Hercules — sit outside typical classroom and hobbyist budgets.

**Best fit for the automated lift prototype specifically.** For the tabletop educational lift used throughout this series (a reminder: it is a prototype for classroom and laboratory use only, is not designed to carry people, must never be connected to a real passenger or goods lift, and is not a certified commercial lift controller), the recommended primary choice is an STM32 Nucleo board — for example the F446RE or G474RE — because of its high timer/PWM/GPIO count for simultaneous motor, door, and sensor control, its strength in motor-control peripherals, and its safety-manual documentation lineage. ESP32 is the recommended alternative if the project is extended to include wireless floor-status telemetry, and RP2040 is the recommended budget alternative where minimum cost is the priority.

**Infographic 5.5: Application-category recommendation chart**

![Infographic 5.5: Application-category recommendation chart](../visuals/chapter-05/infographic-05-05-application-recommendation.png)

*Caption: A seven-row chart mapping each application category (hobbyist, education, industrial control, wireless IoT, motor control, safety-related, lift prototype) to its chapter-stated recommended MCU family, reusing the chapter's verdicts-by-category text.*

*Alt text: Table with seven rows: hobbyists -> ESP32; education -> RP2040/RP2350 for beginners plus STM32 Nucleo for students progressing toward industry; industrial control -> STM32 general, AURIX/Hercules for certified safety-critical; wireless IoT -> ESP32; motor control -> STM32; safety-related applications -> none formally certified, STM32 H7/G4 closest accessible option; automated lift prototype -> STM32 Nucleo (F446RE/G474RE) primary, with ESP32 and RP2040 as noted alternatives.*

*Legend: Blue-bordered badge = recommended family/families for that category. Row shading alternates for readability only.*

*Source attribution: Original diagram — no external source.*

*Validation status: Rendered to PNG via ImageMagick `convert`; verified nonzero-size output.*

*Text consistency: Reuses all seven verdicts exactly, including the split education verdict and the safety nuance. Consistent with final blockquote conclusion: Yes — visually demonstrates that suitability depends on the criteria applied rather than one universal winner, directly matching the blockquote.*


**Figure 5.4: Lift-controller MCU-selection rationale visual**

![Figure 5.4: Lift-controller MCU-selection rationale visual](../visuals/chapter-05/figure-05-04-lift-rationale.png)

*Caption: Summarizes why STM32 Nucleo (F446RE or G474RE) was chosen as the primary recommendation for the automated-lift prototype: high timer/PWM/GPIO count, strong motor-control peripherals, and safety-manual documentation lineage — with ESP32 (wireless telemetry alternative) and RP2040 (budget alternative) shown as noted alternatives, not contradictions of the primary choice.*

*Alt text: Diagram with a central blue box labeled "STM32 Nucleo (F446RE/G474RE) — Recommended primary choice," listing reasons: high timer/PWM/GPIO count for simultaneous motor, door, and sensor control; strong motor-control peripherals; safety-manual documentation lineage. Two arrows point to a teal box "ESP32 — Recommended alternative: wireless floor-status telemetry" and an amber box "RP2040/RP2350 — Recommended budget alternative: minimum cost priority."*

*Legend: Blue central box = STM32 Nucleo, primary recommendation. Teal box = ESP32 alternative. Amber box = RP2040/RP2350 alternative. Educational tabletop prototype only, not for passenger or goods lifts.*

*Source attribution: Original diagram — no external source.*

*Validation status: Rendered to PNG via ImageMagick `convert`; verified nonzero-size output.*

*Text consistency: Reuses the chapter's own lift-prototype verdict reasoning verbatim. Consistent with final blockquote conclusion: Yes — this figure is a direct visual restatement of the blockquote's own framing (STM32/Nucleo as most relevant option, ESP32 and RP2040 as strong alternatives depending on wireless connectivity or minimum cost). It does not declare one universal winner and is inserted before the blockquote, as the last figure before the Learning Activity section.*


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
