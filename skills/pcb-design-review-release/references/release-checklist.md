# Final release checklist

Part of the [pcb-design-review-release](../SKILL.md) skill.

Mark each area pass, hold, or not applicable, with evidence and the decision scope. Apply it once to the frozen candidate and repeat checks whose inputs change. Apply the fabrication approval and first-article gates in the [design workflow](../SKILL.md#design-workflow) at their respective milestones.

| Area | Evidence to record |
| --- | --- |
| Buildable assembly | Selected supplier and job, exact MPN and land pattern, all fitted references and job quantity, alternates and exclusions, actual operation/site acceptance, cost and receipt or shipment commitment as required. |
| Revision and outputs | Matching board/checksum, schematic and rule files, external package and export identities, artwork and plated/nonplated drill agreement, BOM/CPL/board agreement and supplier placement preview where needed. Check the actual order fields for finished outer and inner copper, stack, finish, via treatment, assembly sides and special instructions. Match every attachment to the correct job and revision. |
| Electrical and layout | Relevant native and independent checks, actual rule coverage, intentional exclusions, filled copper and return path, approved limits and worst margins at endpoints. Include fault recovery, electrical side effects of changes, and fit/solder/wire evidence when applicable. |
| Firmware and first article | Verify required build and test evidence, the exact programming image and target readback where applicable. For batch release, record the accepted first-article measurements including uncertainty, unit/revision, and the user's approval. |
| Remaining work and verdict | One status for each finding and one decision for the requested milestone. State severity and concrete consequence for blockers. Keep agreed later work visible with owner, action, acceptance evidence and milestone. |

A practical finding record contains ID · severity · revision · ref/pin/net/layer or file · reproducible evidence · effect · smallest viable fix · closure check · owner if open. Give coordinates with the origin and axis convention when useful. Use verified, partial, open, gated on outside evidence, accepted deferral, or withdrawn with a reason. A verified CAD change and an open bench gate can coexist.

Summarize the strongest verified results and decision blockers. Correct a mistaken finding explicitly.

Record the decision with the evidence labels and completion rule in [SKILL.md](../SKILL.md#record-the-release-decision).
