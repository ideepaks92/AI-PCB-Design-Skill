# Review examples

Part of the [pcb-design-review-release](../SKILL.md) skill.

Use these patterns to diagnose comparable problems. Reproduce the issue on the current revision before treating it as a finding.

| Pattern | What to verify |
| --- | --- |
| Schematic connectivity obscures functional intent | Draw readable power, sense, and protection circuits with recognizable symbols and local connections. Compare the before/after pin and net assignments and trace the power and signal paths in the rendered schematic. |
| An assembler's proposed alternate fits the cart | Verify the exact manufacturer and orderable suffix, pad assignment, land pattern, height, and behavior such as enable polarity or fault rating. Reconcile quote lines with fitted references and unique placement counts, then separately confirm hand operations and programming. |
| A connector looks accessible in plan view | Check insertion and withdrawal in section with the mating plug, latch, overmold, wire bend, enclosure, and tools. Confirm contact engagement and mechanical stop clearances. Inspect installed silk, fuse ratings and probe access with modules fitted. |
| A hand jumper appears easy in CAD | Locate actual solder access and a usable path across sides. Check insulation, wire restraint, nearby components, and supplier acceptance. A filled or capped via cannot serve as a wire feedthrough. |
| The proof shows matching numbers for a different release | Compare native and production hashes, enabled rule severities, netclass coverage, selected factory options and attachment IDs. Review the actual saved quote, BOM, CPL and preview for the intended revision and scope. |
| A rule check passes while copper has weak or unintended paths | Examine pad-to-via overshoots, interior crossings, loops, via annuli, reference-plane splits, mounting hardware envelopes, disconnected islands, and copper necks. Verify actual plated-layer connections after pad-stack changes. At an exposed connector, confirm the intended protection path and screen for parallel same-net copper around the protection landing. |
| Moving a transceiver changes the electrical boundary | Follow the actual differential link between transceivers. Check the separate single-ended logic segment and its reference, and verify pair, termination, bias and waveform in the real cable where relevant. |
| An optional branch is unpopulated but still loads a bus | Trace the default-populated copper from the active branch to the unpopulated links. Review stub delay against signal edge rate. Check idle levels, powered-off pull-up ownership, backfeed, and bus recovery when modules reset or lose power. |
| Startup meets the limit only after enable | Capture the initial powered contact, input-capacitor charge, negotiation if applicable, converter enable and load wake in order. Changes after enable cannot reduce an earlier peak. Compare each stage with the current allowed during that stage. |
| A protection trip improves on paper while recovery or fault margin shrinks | Evaluate nuisance trips, latch/recovery and dynamic faults separately. Follow sense and turn-off delays, body-diode paths, stored energy, actual load ratings, and substitute device limits. Establish the behavior when the supervisor, pull-up, or reference is lost. |
| A static reading or a probe-point simulation looks stable | Separate static threshold tests from transient peak measurement. Apply the stimulus at the actual load and use a reachable local return. Review probe loading, bandwidth and uncertainty, especially where a small margin could change the release decision. |
| A sensor appears quiet in a filtered readout | Compare raw readings and engineering units with the input held fixed. Exercise display switching, connectivity transmission, and worst-case simultaneous loads. Inspect shared returns, reference movement, supply headroom, offset and drift as distinct checks. |

The worked controller, display, module, and sensor plan is in [Example system and test plan](example-system.md). Margin and bench methods are in [Independent board review](../references/independent-board-review.md).
