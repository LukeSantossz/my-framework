# SPEC: feat(config): let a project declare the language of its written output

## Problem

The rule "All output in English" is fixed text in `docs/agents/instructions.md`,
`docs/standards/INDEX.md` and `docs/standards/ai_guidelines.md`, so a team whose
code, commits and documentation are written in another language (Portuguese, in
the case that prompted this) cannot adopt the framework without either breaking
that rule on every commit or editing standards it does not own — and an edit to a
vendored copy is discarded by the next update.

## Design Decision

Add one optional key to `.framework.toml`, `[language] output = "<BCP 47 tag>"`,
defaulting to `"en"` when absent, so every existing repository keeps today's
behaviour byte for byte. The key changes only the language of prose the project
writes — comments, commit subjects and bodies, PR and Issue text, documentation —
and never the structure the gates read: Conventional Commits types, scopes,
section headings of the templates and `# SPEC:` headers stay as they are, so no
gate needs a translated vocabulary. `mf agents sync` renders the language clause
of the generated instruction files from the key instead of from the fixed
sentence, and `mf check agents` keeps comparing the generated file with what the
key says it should contain.

## Alternatives Considered

- **A per-repository override file of the standards.** Rejected: it forks the
  standards text, which is exactly the drift `mf check agents` and `mf upgrade`
  exist to prevent, and every later standards release would have to be merged by
  hand.
- **Translating the standards themselves.** Rejected: two copies of every rule
  to keep in step, for a need that is only about the language of the project's
  own output, not of the rules.
- **Leaving it to each repository's instruction file.** Rejected: the generated
  files are not to be edited, so a local sentence is overwritten on the next
  sync and `mf check agents` fails in the meantime.

## Scope

- Includes:
  - the `[language] output` key, its default, and validation of its value as a
    BCP 47 tag, with an actionable error naming the key on an invalid value;
  - `mf agents sync` rendering the language clause from the key;
  - the standards that state the English rule saying "in the project's
    configured output language (English unless `[language] output` says
    otherwise)";
  - the guard that pins the English clause pinning the rendered clause instead.
- Does NOT include:
  - translating any standard, template heading or gate message;
  - letting commit types, scopes or `# SPEC:` headers be written in another
    language;
  - any language detection in `mf check commit`: the key declares intent, it
    does not police prose.

## Acceptance Criteria

- config_without_language_section_defaults_to_en
- config_rejects_output_value_that_is_not_a_bcp47_tag_and_names_the_key
- agents_sync_renders_english_clause_byte_identical_when_key_is_absent
- agents_sync_renders_configured_language_in_the_language_clause
- check_agents_fails_when_generated_file_states_a_language_other_than_the_key
- check_commit_still_requires_canonical_types_when_output_is_not_en

## Reproducibility

`go test ./...` and `mf check` on this branch once implemented; the default
path is checked by regenerating `CLAUDE.md` and `AGENTS.md` with no `[language]`
section and diffing them against `main` (expected: no diff). Versions: the
framework at `v0.8.0` (`d8feba6`).

## Risks and Assumptions

- Assumption: the language clause appears as one sentence in each file that
  states it, so rendering it from the key is a replacement, not a rewrite.
- Assumption: adopters want the gates' structural vocabulary in English even
  when prose is not; a request to translate commit types would invalidate this
  spec.
- Risk: a reviewer backend prompted in English may comment in English on a
  Portuguese diff; out of scope here and harmless to the gates.
