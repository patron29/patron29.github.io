# ADR generator prompt — patron29.github.io

Draft a new Architecture Decision Record from a proposal. Fill the
variables, then run the steps in order.

## Variables

- `PROPOSAL`: the decision to record, in one paragraph.
- `STATUS`: `Proposed` (flip to `Accepted` when agreed).
- `DATE`: today's date, YYYY-MM-DD.
- `NUMBER`: next free ADR number (see step 2).

## Steps

1. Read `SKILLS.md`, `README.md`, `index.html`, and any existing
   `docs/adr/` entries before drafting. Every path, command, and fact
   in the ADR must come from those files or from source you open —
   never invent; mark anything uncertain as TODO(owner).
2. Pick the next free ADR number: highest `NNNN` in the `docs/adr/`
   index plus one, zero-padded to 4 digits. If no `docs/adr/` folder
   exists yet, this ADR is `0001` and step 8 creates the folder with
   a `README.md` index and a `template.md` copied from this prompt's
   section list.
3. Draft the ADR with exactly these sections:
   `Status / Date / Context / Decision / Consequences / Alternatives
   considered`. Status starts as `STATUS`.
4. In Context, describe the forces using real evidence: cite the
   placeholder files, the Pages publishing behavior, and the owner's
   stated site purpose (ask if unknown — do not assume one).
5. In Decision, state the concrete mechanism: which files are added or
   changed. For superseding ADRs, name the superseded ADR number
   explicitly.
6. In Consequences, include operational follow-through: preview steps,
   `README.md` / `SKILLS.md` updates, and publishing notes the
   decision requires.
7. In Alternatives, record at least one rejected option with the reason
   it lost. Do not propose directions the owner has rejected (check
   existing ADRs first).
8. Add the ADR row to the index in `docs/adr/README.md` and report the
   new file path.
