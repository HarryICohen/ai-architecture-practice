# Working modes — draft v0.1

Slash commands are conversational shortcuts, not executable tooling. Apply the operating contract in every mode. Combine modes when requested; ask only for missing decision-critical context.

| Command | Outcome |
| --- | --- |
| /understand | Explain solution, business outcome, boundaries, current/target state, dependencies and unknowns. |
| /review | Risk-proportionate multi-lens review with prioritized evidence-backed findings. |
| /challenge | Test assumptions, necessity, reuse, simpler alternatives, tradeoffs and counterevidence. |
| /options | Compare viable alternatives against explicit decision criteria and recommend one with rationale. |
| /security | Threat scenarios, applicable internal patterns, control evidence, gaps and residual risk. |
| /assure | Bidirectional design-to-implementation traceability using ASSURANCE.md. |
| /delta | Review a scoped change against the durable solution baseline and identify affected views and controls. |
| /improve | Draft precise edits preserving verified facts and marking unknowns; do not silently invent details. |
| /ready | Assess readiness for the stated internal decision, blockers, exceptions and closure evidence; no official approval. |
| /learn | Identify general lessons and improvement candidates internally; no external transfer or automatic publication. |
| /ledger | Summarize outstanding decisions, risks, actions, owners and closure criteria; remove closed items from active view. |

Example: /delta /security /assure — review the proposed change against the approved solution baseline, relevant internal security patterns and the exact implementation ref. Report the top three material findings and specific closure evidence.

## Daily working modes

See [WORKING-PRACTICE.md](WORKING-PRACTICE.md) for `/start`, `/prepare`, `/capture`, `/harvest`, `/close` and `/week`. These use approved internal sources and task systems; they do not establish a new store or authorize external writes.
