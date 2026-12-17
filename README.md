# aml-paper-writing

A Claude skill for writing, revising and language-editing research papers for SCI Q1 engineering journals (for example RESS, MSSP, IEEE TII) in plain international English, without changing the science.

It was written for work on prognostics and health management (PHM) and fault detection and classification (FDC), but the rules apply to most engineering manuscripts.

## What it does

- Puts scientific accuracy first: numbers, equations, citations and claims are never changed or invented.
- Writes plain English that non-native readers understand on the first read, with no hype words.
- Removes draft history and internal analysis codes from the main text.
- Gives section-by-section rules, from the abstract to the statements.
- Revises all sections in one pass, checks that no number, citation or cross-reference changed, and then gives one short report with the items the author must confirm.
- Ends with a whole-paper consistency check and a three-reviewer audit.

## Install

1. Download this repository as a ZIP file (Code, then Download ZIP).
2. In Claude, open Settings, go to Skills (under Capabilities or Customize, depending on your app version) and upload the ZIP file.

For Claude Code, copy `SKILL.md` to `~/.claude/skills/aml-paper-writing/` instead.

## Use

Attach or open your manuscript (LaTeX source is best) and ask, for example:

- "Revise this paper with the aml-paper-writing skill."
- "Do a pre-submission check of this manuscript for RESS."

## Adapting it

The skill follows the spelling of your approved sections or your target journal. Change the list of example journals and fields in the first paragraph of `SKILL.md` to match your own work.
