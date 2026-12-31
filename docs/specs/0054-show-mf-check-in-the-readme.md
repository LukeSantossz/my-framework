# SPEC: docs(readme): show mf check running in the README

## Problem

The README describes the seven deterministic gates but shows no run of them, so a
first-time reader cannot see what the tool prints before cloning it.

## Design Decision

Add one PNG under docs/screenshots/ with the real output of mf version and
mf check, captured from a clone of this repository built from main, and place it
in the README directly after the paragraph that points to the build-and-run
section. The image is a record of one run, not a generated illustration.

## Alternatives Considered

- **An asciinema or GIF recording.** Rejected: the output is a static list of
  seven lines, and a still image is enough to show it without a player.
- **A fenced code block with the output.** Rejected: it reads as documentation
  text rather than as the terminal, and nothing distinguishes a transcribed
  block from a real run.

## Scope

- Includes: docs/screenshots/mf-check.png and the README image with its caption.
- Does NOT include: any change to mf, the gates, the standards or the exempt
  path list.

## Acceptance Criteria

- readme_renders_the_mf_check_screenshot_near_the_top
- screenshot_shows_the_seven_gates_reporting_ok
- mf_check_passes_on_the_branch

## Reproducibility

go build -o mf ./cmd/... && ./mf version && ./mf check, from a clone of main at
d8feba6. mf check spec on the branch.

## Risks and Assumptions

- Assumes the captured output stays representative; if the gate list changes,
  the image should be recaptured.
