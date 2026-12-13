# AI PCB Design Skill

An agent skill for designing, reviewing, and releasing a printed circuit board. It tells the agent how to act as the lead electrical engineer for one requested milestone: an architecture decision, an engineering prototype quote, fabrication of a first article, or a production release.

The procedure is in [`skills/pcb-design-review-release/SKILL.md`](skills/pcb-design-review-release/SKILL.md). Supporting checks, the release checklist, and the worked examples live next to it. The wording is the source workflow, converted to Markdown.

## What it is for

Use it when an agent is designing or revising a board, checking an engineering change order, or deciding whether a package can be ordered or a batch can be built. The cases it is written to catch are in [`examples/review-examples.md`](skills/pcb-design-review-release/examples/review-examples.md): a proof for a different release, an assembler's alternate that fits the cart, a connector that looks accessible in plan view, startup current that meets the limit after enable, a rule check that passes while the copper path is weak.

The agent pins the files, works to the milestone you name, and stops when a required check is missing, stale, or failed.

It covers KiCad schematics and layouts, engineering change orders, assembler sourcing, BOM and component placement list (CPL) checks, PCBPA and ngspice analysis, firmware regression, fabrication approval, and first-article or batch release. Each check is recorded as PASS, FAIL, BLOCKED, or N/A, with the tool, input revision, limit, margin, and evidence. N/A is only for a check that does not apply to the milestone you named.

The agent returns a short decision and a table: revision, check, limit, worst result, margin, status, evidence. A hold names the exact input or measurement that clears it. Evidence is labeled file-verified, calculated or simulated, bench-verified, or supplier-confirmed. A quote snapshot establishes what was displayed on that date.

## What is in the repo

```text
skills/pcb-design-review-release/
├── SKILL.md
├── references/
│   ├── independent-board-review.md
│   ├── release-checklist.md
│   └── tool-selection.md
└── examples/
    ├── example-system.md
    └── review-examples.md
```

| File | What it contains |
| --- | --- |
| `SKILL.md` | Gates, the eight design stages, and how to close a milestone. This is the file agents load from the skill description. |
| `references/independent-board-review.md` | Second-opinion and ECO review: pin the SHA-256, protection and power margins, copper a DRC can miss, assembly and bench setup. |
| `references/release-checklist.md` | One pass over the frozen candidate: assembly, outputs, electrical, firmware, first article, and the verdict. Includes the finding-record format. |
| `references/tool-selection.md` | Which claims KiCad ERC/DRC cover, and which need a separate checker. |
| `examples/example-system.md` | Test-plan pattern for an ESP32, a display, a Particle module, and one analog sensor. Swap in equivalent parts. Release decisions use the real project's numbers. |
| `examples/review-examples.md` | Twelve failure patterns: alternates that only fit the cart, jumpers that cannot be built, startup that passes only after enable, and the rest. |

## Install

The skill folder is `skills/pcb-design-review-release/`. The `name` in `SKILL.md` is `pcb-design-review-release` and must stay the same as that folder name. Cursor, Claude Code, and Codex load skills from the directories below. A top-level `skills/` path is not on those lists, so symlink or copy the folder into one of them. Link the whole folder. The procedure points at the other files.

From the root of a project that vendors this repo (or from this repo itself):

```bash
# Cursor, project scope. Cursor also reads .agents/skills and .claude/skills.
mkdir -p .cursor/skills
ln -s ../../skills/pcb-design-review-release .cursor/skills/pcb-design-review-release

# Claude Code, project scope
mkdir -p .claude/skills
ln -s ../../skills/pcb-design-review-release .claude/skills/pcb-design-review-release

# Codex and other agents that follow the .agents/skills layout
mkdir -p .agents/skills
ln -s ../../skills/pcb-design-review-release .agents/skills/pcb-design-review-release
```

The `../../` path is correct when the symlink lives in `.cursor/skills/` (or `.claude/skills/`, or `.agents/skills/`) at the project root and the skill folder is `skills/pcb-design-review-release/`. If you keep the skill repo somewhere else, point the symlink at that absolute path, or copy the folder instead of linking it.

User-wide, same folder, different parent:

| Agent | User directory |
| --- | --- |
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/`. Cursor also loads `~/.claude/skills/` and `~/.codex/skills/`. |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |

Commit a project symlink when everyone who clones the hardware repo should get the skill. A second committed copy of the Markdown will drift from this repo.

In Cursor or Claude Code, start a session in that project and invoke `/pcb-design-review-release`, or describe the board task in normal language. The description is what triggers automatic use. Name the milestone in the first message: architecture decision, prototype fabrication quote, first-article fabrication, or batch release.

### Use it as a prompt

Paste `SKILL.md` into the chat. If the task is a review, an ECO, or a release decision, also paste the matching file under `references/`. For a test plan or a failure-pattern pass, paste the matching file under `examples/`. Then give the milestone, the revision you want judged, and the files that are actually in front of the agent.

State that you have not approved a fabrication order. Stage 7 requires that approval before an order, and stage 8 requires approval again before a batch. A draft quote supports only the decision you can name from it.

## Example prompts

Design, before footprints freeze:

> We need 20 boards, receipt by 2027-03-15 (receipt, not shipment). Here are the schematic and the assembler's available parts. Set acceptance limits, check every fitted MPN against a house that can build it, and freeze the architecture. Hold routing until that is done. Mark anything unresolved.

ECO:

> ECO against `rev-c` (SHA-256 in the release manifest). We moved J3 and accepted the assembler's alternate for U2. Compare to the predecessor, say which earlier evidence is now invalid, and write a disposition. Do not close unrelated holds.

Independent review:

> Independent review of this KiCad project for a first-article fab package. Pin the revision, use the independent board review, check the copper a clean DRC can still miss, and return a release or a named hold.

Fabrication approval:

> The fabrication zip, BOM, CPL, and the supplier's saved quote are attached. Reconcile designators, exact MPNs, side, and attachment IDs. Tell me exactly which decision a draft quote would support. Stop before any order. I have not approved one.

First article and batch:

> Here are the first-article scope shots and the limit table. Compare startup, rails, temperature, and the sensor path, including uncertainty. Do not release the batch. Batch release needs this unit accepted and my approval.

A specific failure mode, when you already suspect it:

> Startup current meets the source limit only after the converter enables. Budget from first energized contact, including input capacitor charge, and compare each stage with the current allowed in that stage.

## Workflow

Work stops at the current gate when a required check fails, is skipped, uses stale inputs, or has no agreed limit. A design, model, firmware, stackup, or supplier-file change invalidates evidence that depended on it. If PCBPA is the required tool and it is not available, the checks it was supposed to cover stay blocked. Other KiCad or electrical tools can still collect evidence. Say which checks they cover.

1. **Acceptance and circuit design.** Write quantity, the needed-by date, and whether that date is shipment or receipt. Give each critical requirement a stimulus, a limit with units and a time window, and the evidence this milestone needs. A missing limit is bounded where possible and assigned to a person who can settle it. Before footprints or routing, pick an assembler and process that can build the board. Check high-risk parts first, then every fitted reference. Freeze the simplest architecture that meets the contract. Record the simpler option you rejected and why.
2. **Pre-layout simulation.** ngspice DC operating point and transients: startup, shutdown, load steps, reverse polarity, backfeed, opens, shorts, logic, sensing. Python for steady and transient dissipation across supply, load, tolerance, and temperature. Tolerance-sensitive metrics get 10,000 seeded Monte Carlo trials. Keep the seed, the distributions, and the limiting cases. Record what the models do not represent.
3. **Placement and routing.** Start at the mating faces. Check pin 1, contact engagement, and insertion with the real plug, latch, overmold, and cables. Route differential segments between the actual transceivers. Keep high-di/dt loops short. Look for a same-net copper path around a protection pad. Then run ERC, DRC, and schematic-to-PCB parity on that revision, with current zone fills.
4. **Post-layout margins.** Extract parasitics from the routed board and rerun the electrical cases, including cables and connectors where they move the result. Decide plug-in and restart, delivered power, faults, and measurement noise at the endpoints. For a first estimate, average charging current is C × ΔV / Δt. That average can hide a much higher contact peak.
5. **Firmware and interfaces.** Host tests with g++ for portable logic. Arduino CLI, or the native toolchain, for every supported profile. Record the exact programming image. Match pins, ADC scaling, voltage domains, and startup states to the schematic.
6. **Feedback and regression.** One record per finding: source, revision, mechanism, disposition. Credit the person who found it. Label an AI review as an AI review. After a circuit, PCB, or firmware change, one command rebuilds and runs the full applicable suite before the candidate advances.
7. **Fabrication package.** On the frozen candidate, regenerate the archive and reopen it. Check outline, stack, copper, mask, paste, legend, and plated and non-plated drills. Match the supplier's saved quote, BOM, and placement preview by designator, exact MPN, footprint, quantity, process, and side. Present the package and the open evidence. Wait for explicit approval before an order. A draft quote supports only the decision you can name from it.
8. **First article.** One unit, current-limited, with the intended cables and loads for the final integration. Record unit ID, local returns, instruments, and uncertainty. Resolve an uncertainty interval that reaches a limit, then rerun the affected checks. Release a batch only after this acceptance and user approval.

Later-stage tests can travel with a prototype release when the agreed criteria allow it. Each exception stays visible as owner, action, the evidence that clears it, and the milestone it must clear before. Stop there. Resume only for a failed requirement or evidence that changes the decision.

## When a person decides

The skill prepares the package and the decision record. A person still has to supply the evidence below, and to approve the actions the procedure will not take by itself.

- **Unsettled limits.** If a pass/fail limit is missing, bound the design where possible and record who can settle it. Changing a limit, or retiring a fault case the requirements still name, waits for the system owner.
- **Fabrication orders.** Stage 7 ends by presenting the candidate, the open evidence, and the proposed scope. The order waits for your explicit approval.
- **Batch release.** Stage 8 releases a batch only after first-article acceptance and your approval. A supplier confirmation can block purchasing while a first-article noise or temperature check gates the pilot.
- **Bench data.** Bench-verified means a unit and revision, the actual parts and harness, the setup, stimulus, instrument, raw result, and limit. Report inherited measurements as historical. Identify planned tests and estimates explicitly. A visual spacing check or a stable filtered reading cannot establish accuracy.
- **Supplier confirmation.** Name the supplier, revision, quantity, scope, and the dated confirmation. Keep promised operations and timing separate from engineering verification. Missing scope or date can hold ordering while independent engineering proceeds.
- **Fixtures and tools.** An implausible fixture can motivate a better test. Its release status changes only with the system owner's disposition. Geometry heuristics miss custom pads, plated-span exceptions, text extents, and installed bodies. Saved zones may be stale. Reconcile a tool finding with the native geometry and the assembled part before reporting a defect.
- **PCBPA.** Where the project requires PCBPA and it is not available, those checks stay blocked.

A human electrical engineer still has to review anything that depends on a measurement you have not made, a supplier acceptance you do not have in writing, or a limit nobody has agreed.

## Contributing

Edit the skill in `skills/pcb-design-review-release/`. Keep a new rule in the file that already owns that subject: procedure and gates in `SKILL.md`, review methods in `references/`, worked cases in `examples/`. Link it from `SKILL.md` if an agent will not find it otherwise.

Do not weaken a gate in passing. A change to what counts as PASS, what blocks a milestone, or what may be marked N/A should say so in the pull request, with the reason. Formatting fixes and extraction cleanup are ordinary changes.

Keep the frontmatter `name` equal to the directory name `pcb-design-review-release`. The description is the trigger text. It should keep saying what the skill does and when to use it.

This repository has no `LICENSE`. The source workflow did not specify one. Do not add a license file unless the owner chooses one.
