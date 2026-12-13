---
name: pcb-design-review-release
description: >-
  Design, revise, independently review, and release printed circuit boards and
  electronic assemblies. Use for KiCad schematics and layouts, ECOs, assembler
  sourcing and BOM/CPL checks, PCBPA and ngspice analysis, firmware regression,
  fabrication approval, and first-article or batch release decisions.
---

# PCB design, independent review and release

Design, revise, independently review, and release printed circuit boards and electronic assemblies. Use for KiCad schematics and layouts, ECOs, assembler sourcing and BOM/CPL checks, PCBPA and ngspice analysis, firmware regression, fabrication approval, and first-article or batch release decisions.

Work to the requested milestone, such as an architecture decision, an engineering prototype quote, fabrication of a first article or a production release. Keep one decision and exception record with the project.

## Contents

| If you are… | Start here |
| --- | --- |
| Designing or revising a board | [Design workflow](#design-workflow). Define acceptance and check assembler availability before freezing choices. |
| Reviewing a KiCad design or checking an ECO | [Independent board review](references/independent-board-review.md). Pin the revision, verify the affected checks, and write a disposition. |
| Making the release decision | [Final release checklist](references/release-checklist.md). Close the requested milestone with a release or a named hold. |
| Working through an example | [Example system and test plan](examples/example-system.md). Apply the workflow to a controller, display, connectivity module, and analog sensor. |
| Looking for common failures | [Review examples](examples/review-examples.md). Use them to test assumptions about routing, assembly, power and firmware. |

Read the linked file before the checks in that row. This file is the design workflow, including how to record the release decision. When a check needs a tool other than the project's enabled KiCad rules, use [Read-only tool selection](references/tool-selection.md).

## Design workflow stages

1. [Acceptance and circuit design](#1-set-acceptance-check-assembly-availability-and-design-the-circuit)
2. [Pre-layout simulation](#2-simulate-before-layout)
3. [Placement and routing](#3-place-the-real-assembly-and-route-both-sides-of-the-circuit)
4. [Post-layout simulation and margins](#4-simulate-after-layout-and-prove-system-margins-at-the-endpoints)
5. [Firmware and interfaces](#5-verify-firmware-and-interfaces)
6. [Feedback and regression](#6-resolve-feedback-and-automate-regression)
7. [Fabrication package verification](#7-verify-the-fabrication-package-before-ordering)
8. [First-article acceptance](#8-verify-one-first-article-before-ordering-a-batch)

## Design workflow

Act as the lead electrical engineer. Establish measurable requirements, verify the actual board revision, and carry evidence from the schematic through first-article testing.

For an independent review, pin the board and package revision before evaluating claims. Inspect a separate copy, verify the relevant facts from native files and carry forward existing holds. For an engineering change order (ECO), compare against the actual predecessor. Use the [independent board review](references/independent-board-review.md) for the review sequence, margin and bench decision rules, and [release checklist](references/release-checklist.md).

### Evidence and gates

- Identify the intended schematic, PCB, BOM, component placement list (CPL), stackup, firmware, and supplier package. Record revisions or hashes for the inputs used. For a board already sent to a supplier, compare the working files with what the supplier received.
- Record the tool and version, input revision, result, limit, margin, and evidence for each check. Use PASS, FAIL, BLOCKED, or N/A with reason. Reserve N/A for checks that do not apply to the agreed milestone.
- Stop at the current gate if a required check fails, is skipped, uses stale inputs, or lacks an agreed limit. Diagnose the failure and run independent checks that can resolve it. Invalidate dependent evidence after a design, model, firmware, stackup, or supplier-file change. Resume progression when the required checks are current and pass.
- Use the project's specified tools. If PCBPA is unavailable, use available KiCad and electrical-analysis tools to collect evidence and state which checks they cover. Leave any uncovered or explicitly PCBPA-required check blocked.

When a claim is outside those enabled rules, choose the checker in [Read-only tool selection](references/tool-selection.md).

### 1. Set acceptance, check assembly availability and design the circuit

- Write the build quantity, needed-by date and whether it means shipment or receipt, operating modes and interfaces, service constraints, and limits that decide pass/fail. Give each critical requirement a test point or physical location, stimulus, limit with units and time window, and evidence needed at this milestone. Distinguish a hard limit from a design target. If a limit is missing, bound the design where possible and record who can settle it. Cite governing requirements and manufacturer datasheet sections for voltage, current, timing, thermal, interface, and mechanical limits.
- Before committing footprints or routing, select an assembler and process that can meet the intended build. Check the high-risk parts first, then account for every fitted reference. For each group record manufacturer and full orderable MPN, assembler ID or written sourcing confirmation, verified package and native land pattern, references, placements per assembly, build quantity, supplier purchasing allowance, dated usable stock, process/side, lead time and evidence. Check the actual assembly service, location and build option. Obtain a second-house match if required or if the first house cannot meet the build.
- Verify numbered pin functions, polarity, package drawing, pitch, exposed pad, body height and tolerances against the land pattern. For an alternate, also compare the characteristics the circuit uses, including enable polarity, tolerance, temperature, effective capacitance or fault rating as applicable. A changed footprint requires a controlled design change. Mark each line exact, qualified alternate, or unresolved.
- Name who supplies and who fits SMT, through-hole, opposite-side headers, hand wiring, programming, modules and harnesses. List deliberate do-not-populate (DNP) references separately. Reconcile fitted count × boards with the quoted placements, keeping spares, attrition and minimum buys separate. Record what the factory actually accepted. Missing scope or date can hold ordering while independent engineering proceeds.

#### Freeze the simplest architecture that meets the contract

- Trace the path from source to each installed load, and from each sensor or peripheral to its controller. Include returns, power domains, cable ends, optional populations, boot/programming states and ownership of bus pull-ups or enables. Verify the purchased module revision and its pin table independently of the schematic symbol.
- Start with available modules, native interfaces and the fewest conversion stages, unique parts, assembly operations and service steps consistent with the requirements. Keep an extra buffer, regulator, controller, layer or protection stage when a named requirement needs it. Record the simpler option considered and the evidence that decided between them. Preserve replaceability or isolation when the contract depends on it.
- Put conventional symbols and locally connected functional circuits on readable schematic sheets. Follow one power path and one signal end-to-end. Audit the nets, returns, unused pins, pull-ups, enable defaults, BOM and DNP references. Run PCBPA ERC where specified and KiCad ERC with the release libraries and rules. Review exclusions and resolve unexpected findings.
- Freeze the selected interfaces, outline, population and power states. Reopen a choice only for a failed requirement or new evidence that changes the decision. Record the reason, smallest sufficient correction and affected checks. A suggestion alone can be closed as deferred with its rationale.

### 2. Simulate before layout

- Run DC operating-point and transient tests in ngspice. Cover startup and shutdown, load steps, reverse polarity, backfeed, opens, shorts, logic transitions, and sensing. Record the stimulus, monitored node and return, expected behavior, and relevant source or load impedance.
- Estimate steady-state and transient dissipation in Python. Sweep supply, load, component tolerance, and temperature. Run 10,000 seeded Monte Carlo trials for tolerance-sensitive metrics. Document the distributions and seed, compare with deterministic corners, and retain the limiting cases.
- Record where models came from, which behaviors they represent and which cases remain unsupported. Carry any required correlation forward with its owner and criterion.

### 3. Place the real assembly and route both sides of the circuit

- Start ports at their mating faces. Check the matching part, handedness, pin 1, socket rows, mounting face and tolerances. In section, seat the housing shoulders, measure pin insertion from the socket mouth, and compare minimum contact engagement and maximum travel before bottoming against the mating drawings. Check standoff height, exposed tails, adjacent fitted bodies and usable mating force/support. Trace insertion and withdrawal with the actual plug, overmold, latch, wire bend, fingers or tool, mounting hardware and restrained cables. Include probe pairs, boot controls, both board faces and assembly order.
- Check service labels, polarity and pin 1 with modules installed. For differential links locate the actual transceiver and route the differential segment together over its reference. Check the intervening logic and cable according to their own interfaces.
- Place a sensitive connector, filter, reference and converter/ADC input as a group. Pair signal and excitation conductors with their appropriate partners. Keep power feeds near their returns and switching, display, radio and lamp currents out of the sensor reference path. Keep high-di/dt switching loops short and place bypass capacitors at their supply pins. Inspect the filled reference copper under the route and at layer changes. Follow decoupling and clamp currents to their return. Check deliberate isolation and RF keepouts, disconnected islands, necks, slivers and thermal spokes. Use the actual stack and process for width, spacing and current capacity.
- Check exposed connectors through their protection pads to the protected side. Inspect for a parallel copper bypass even on the same net. Inspect track tails, overlaps, doubled-back routes and redundant loops including intersections and via annuli. Preserve intentional current-sharing paths. For a demonstrated routing defect, check its class everywhere the same routing process could have created it.
- Run PCBPA ERC and DRC where specified, and KiCad ERC, DRC and schematic-to-PCB parity on the routed revision. Use the release stackup, configured libraries and fabrication rules. Confirm current zone fills, review exclusions, and investigate unexpected footprint or net differences.

### 4. Simulate after layout and prove system margins at the endpoints

Use PCBPA or the project's approved analysis method for power paths, IR drop, current density, return paths, and EMI screening. Extract relevant RLC parasitics from the current routed design. Rerun ngspice for ringing, ground bounce, rail overshoot, and sensing error, including cables and connectors where they affect the result. Model heating during surges and steady loads. Resolve solver or extraction sensitivity when it could change the decision.

| Check | Evidence that decides it |
| --- | --- |
| Plug-in, startup and restart | Budget from first energized contact, before firmware, negotiation or enable can act. Use the current available in each state, including any pre-contract limit. Inventory capacitance on both sides of limiters and in all fitted leads/modules. Account for inrush, default source state, negotiation or fallback where applicable, converter soft-start, sequencing overlap, source limiting, pass-device safe operating area, fuse pulse history and hot restart. Distinguish input cable current from converter output current. |
| Delivered power and load steps | List guaranteed versus assumed loads, allowed concurrency, edge rates and duty cycles. Convert output power to input current at minimum input and bounded efficiency. Budget hot outbound and return losses through copper, fuse, contacts and cable. Evaluate the mated input against its own return, including shared impedance, local reservoirs and their damping. Check simultaneous and independently timed steps, load release, no-load and thermal limits in the installed configuration. |
| Faults and recovery | Evaluate credible shorts, fail-high, open fuse, unplugged or independently powered branches, signal backfeed, brownout and retry. Verify the required state when a supervisor loses supply or a pull-up opens. Bound nuisance-trip reserve, recovery margin and dynamic fault margin individually. Apply loads at actual load terminals. Label sense-only probes and provide a usable local return. Include measurement uncertainty in the bench decision. |
| Measurement noise and signal integrity | Translate the system requirement into the allowed error in useful units, bandwidth or observation window, settling time and bias. Where SNR is specified, use its defined signal amplitude and noise bandwidth. With fixed input, gain, rate and filtering, compare quiet operation, individual aggressors and the worst simultaneous operating state. Record raw spread, offset/drift, missed events or link errors as applicable. Repeat controlled input changes and returns to baseline with the installed harness and fixed calibration. A visual spacing check or a stable filtered reading cannot establish accuracy. If performance meets the agreed budget, freeze the design. |

For a first estimate use average capacitor charging current C × ΔV / Δt, input current Pout / (Vin × efficiency) plus other input loads, and cable drop I × hot round-trip resistance. The average charging current can hide a much higher contact peak. Separate shared and branch drops. Convert sensor counts to engineering units using the measured calibration slope. Use simulation when dynamics or coupling decide the result. Preserve the failing stimulus, model provenance, relevant tolerances and a reproducible worst case. Escalate model fidelity or add hardware only when uncertainty spans a limit needed for the decision. Give remaining physical correlation to the first-article owner.

### 5. Verify firmware and interfaces

- Build host tests with g++ for portable logic. Inject sensor, device, bus, reset, and power faults where applicable. Verify the required safe state and the conditions for recovery.
- Compile all supported profiles with Arduino CLI for Arduino projects or the native toolchain for other targets. Record toolchain versions, board profiles, build IDs, and the exact programming image.
- Match GPIOs, peripheral interfaces, ADC scaling, voltage domains, thresholds, and startup states to the schematic and board. Test the target's electrical behavior and timing on hardware where the requirement depends on them.

### 6. Resolve feedback and automate regression

For each supplied finding record reviewer/source, revision and location, failure mechanism, requirement, disposition, evidence and residual action. Verify the defect and the proposed remedy separately. Credit the original reviewer. Label later checks and AI-assisted reviews by their actual source. Search for similar defects where the finding warrants it. For example, a changed socket can invalidate pin mapping, engagement, solder access, BOM, placement and quote while leaving a verified unrelated circuit intact.

- Reproduce each defect with a failing check, fix the source, confirm the check passes, and retain it in the project suite.
- During an ECO, prioritize checks invalidated by the change, including dependent manufacturing and sourcing outputs. After a circuit, PCB, or firmware change, use one command to rebuild and run the full applicable regression suite before advancing the candidate. Reuse isolated evidence only when its revision and dependencies still match. Record why it remains applicable.
- Make missing checks, stale inputs, failures, and skipped cases visible in the output so the release decision can account for them.

### 7. Verify the fabrication package before ordering

One final release check on the frozen candidate. For a board release, run native electrical and layout rules (ERC/DRC), schematic-to-board parity and applicable integration checks. Inspect exclusions. Regenerate and reopen the actual fabrication archive and verify outline, stack, copper, mask, paste, legend, plated/nonplated drills and any specified special process. Reconcile populated BOM, placement list, polarity/rotation, side, units, origin, assembly drawing, program image and hand operations as applicable. Inspect the 2D and 3D views and the supplier CAM or assembly preview.

Bind the revision and file hashes to the evidence. Compare the selected supplier's saved final quote, downloaded BOM and placement preview with this package by unique designator, exact MPN, footprint, fitted quantity, process and assembly side. Before committing an order, verify the actual job options and current attachment IDs as well as the price, exclusions and fabrication, procurement, assembly and transit dates. If only a draft or partial response exists, state exactly which decision it supports.

Present the exact candidate package, open evidence and proposed scope to the user. Obtain explicit approval before placing the fabrication order.

### 8. Verify one first article before ordering a batch

- Inspect assembly, continuity, rail-to-ground resistance, polarity and programming readback where applicable. Bring up one unit on a current-limited supply with dummy loads and monitor the rails.
- Measure startup, steady and pulsed loads, rail transients, temperatures, sensing and required fault and recovery responses. Use the intended modules, cables, adapters, and loads for final integration. Record unit ID, test points and local returns, stimulus, instruments, operating conditions, uncertainty, and waveforms.
- Compare against the agreed limits and resolve an uncertainty interval that reaches a limit. Close any failure and rerun the affected checks. Release the batch only after first-article acceptance and user approval.

## Record the release decision

Use these evidence labels in the release record:

- **File-verified.** The stated fact was checked on a named native file, export or saved supplier record, at a known revision. A quote snapshot establishes what was displayed on that date.
- **Calculated / simulated.** State the input envelope, fixture, endpoint, model or equation, worst result and margin. Distinguish a static calculation from a transient simulation.
- **Bench-verified.** Identify unit/revision, actual parts and harness, setup, stimulus, instrument, raw result and limit. Report inherited measurements as historical. Identify planned tests and estimates explicitly.
- **Supplier-confirmed.** Name the supplier, revision, quantity, scope and dated confirmation. Keep promised operations and timing separate from engineering verification.

**Completion rule.** Close when the requested milestone has a decision, every applicable criterion has evidence or an explicit disposition, and the final release check for that milestone is recorded. Mark it released for [scope] only when all prerequisites for that scope pass. If any prerequisite fails or lacks the agreed evidence, close the review as held for [specific condition]. Naming an owner records the hold and gives that owner a way to clear it. Later-stage tests may travel with a prototype release when allowed by the agreed criteria. Keep each exception visible as `owner or responsible role | action | pass condition/evidence | before which milestone`. A supplier confirmation can block purchasing while a first-article noise or temperature check gates the pilot. Stop at that decision. Resume only for a failed requirement or decision-changing evidence.

Return a brief decision and a table with the revision, check, limit, worst result, margin, status, and evidence. Identify the exact input or measurement needed to close each hold.

Apply the [final release checklist](references/release-checklist.md) once to the frozen candidate. Repeat checks whose inputs change.
