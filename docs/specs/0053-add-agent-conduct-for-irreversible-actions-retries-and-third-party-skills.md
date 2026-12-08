# SPEC: docs(standards): add agent conduct for irreversible actions, failed attempts and third-party skills

## Problem

`docs/standards/ai_guidelines.md` governs what an agent writes but is silent on
three things an agent does with a shell and a plugin system: it can run an
irreversible command (a force push, `git reset --hard`, `rm -rf`) on its own
judgement, it can retry a failing command or approach unchanged until it happens
to pass or the session runs out, and it can be asked to install a third-party
skill, plugin or MCP server whose files instruct it or ship credentials out —
none of which any gate in this repository sees, because they happen before a
commit exists.

## Design Decision

Add three short sections to `ai_guidelines.md`, each stated as an obligation of
the agent with no new gate behind it, in the same voice as the sections already
there. **Irreversible Actions**: an action that cannot be undone from the
repository (rewriting a remote's history, discarding uncommitted work, deleting
files or branches without a copy, deleting external data) runs only with the
Developer's confirmation for that action, and the agent offers a reversible
alternative (stash, backup branch, move instead of delete) alongside the
request. **Diagnose Before Retrying**: a failed command, test or approach is not
retried unchanged; the agent reads the whole error, states the likely cause,
checks it, and after two attempts without progress stops and reports what it
tried, what it saw and its current hypothesis. **Third-Party Skills and
Plugins**: before installing one, the agent reads every file and reports, with
file and line, instructions hidden from the reader, deceptive characters
(invisible Unicode, look-alike letters, encoded text), any sending of
credentials, environment variables or user files off the machine, and suspicious
dependencies; installation waits for the Developer to see that report.

## Alternatives Considered

- **Enforce irreversible-command confirmation with a hook shipped by `mf init`.**
  Rejected for this spec: the confirmation needs a person on the other side, and
  `mf` has no interactive surface inside an agent session; a harness can
  enforce it (the `claude-canvas` harness does, with a PreToolUse hook), but the
  standard has to state the obligation first so every harness enforces the same
  thing.
- **Fold all three into Safety.** Rejected: Safety lists what generated code
  must never contain; these are about what the agent does in the session, and
  merging them would blur a section that reviewers currently read as a code
  checklist.
- **Leave third-party vetting to the Developer.** Rejected: the agent is the one
  that reads the files at install time, and a Developer who asked for an install
  is least likely to read them first.

## Scope

- Includes:
  - three new sections in `docs/standards/ai_guidelines.md`, after "Self-Review
    Before Delivering", worded as above;
  - the matching one-line entries in `docs/standards/INDEX.md` if the index lists
    sections;
  - regenerated `CLAUDE.md` and `AGENTS.md` only if `docs/agents/instructions.md`
    is changed to point at the new sections.
- Does NOT include:
  - any hook, gate or `mf` command that enforces these sections;
  - a list of every irreversible command: the sections define the class, and a
    harness that enforces it names its own list;
  - changes to `crura_method.md` or the review roles.

## Acceptance Criteria

- standards_embed_contains_the_three_new_ai_guidelines_sections
- mf_check_agents_passes_after_the_change
- mf_check_reports_every_existing_gate_ok_on_the_change
- each_new_section_states_one_obligation_and_its_exception_without_naming_a_vendor

## Reproducibility

`go test ./...` and `mf check` on the implementing branch. Wording is checked by
reading the three sections against this spec; no measurement is involved.
Versions: the framework at `v0.8.0` (`d8feba6`).

## Risks and Assumptions

- Assumption: an obligation with no gate is still worth stating, as the existing
  "Declare Assumptions" and "Scope Discipline" sections are.
- Assumption: "two attempts without progress" is a threshold a reviewer can
  apply from a transcript; if it proves unworkable, the number moves, not the
  rule.
- Risk: the third-party section overlaps a future security standard; if one is
  written, this section moves there and is cross-referenced.
