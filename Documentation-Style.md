# Write DAPHNE documentation

Use the [Google developer documentation style guide](https://developers.google.com/style)
as the default writing reference. This is a project convention, not a claim
that Google reviewed or certified these pages.

## Write for an operator task

- Name the reader and test context.
- State whether a command is read-only, writes runtime state, or is
  destructive.
- Put prerequisites before the first command.
- Use one numbered step for each required action.
- Put the expected result directly after the command.
- Put likely failure and recovery guidance near the affected step.
- Link to a shared procedure instead of copying it into several pages.

## Use clear structure

- Use sentence case for page titles and headings.
- Give each page one unique level-one heading.
- Do not skip heading levels.
- Start task headings with an imperative verb when practical.
- Use noun phrases for conceptual sections.
- Do not number headings; use numbered lists for sequence.
- Label optional sections with `Optional:`.

## Show commands safely

- Introduce every command block with a complete sentence.
- Use placeholders that cannot be mistaken for a real board identity or IP.
- Define shell variables once and reuse them.
- Keep commands directly runnable; do not use an ellipsis for omitted code.
- Show a check command and the expected pass condition.
- Never place a password, private key, or live credential in documentation.

## Keep claims testable

Separate these results:

- source smoke/formal checks;
- Vivado synthesis and implementation;
- artifact integrity;
- board runtime checks;
- measured power and data quality.

Do not call a build `qualified` when only source or implementation checks ran.
Use `PASS`, `FAIL`, `BLOCKED`, and `NOT RUN` as defined in
[Results and recovery](Results-and-Recovery).

## Maintain diagrams and schemas

- Keep a descriptive text explanation next to each diagram.
- Provide useful image alt text.
- State whether a diagram shows hierarchy, runtime flow, or a proposed design.
- Keep register access, bit fields, reset values, and units next to the map.
- Link the schema to the test that reads or writes it.
- Update the source diagram and rendered copy in the same change.

## Review a page

Before publishing, verify:

1. A new operator can identify the correct board and mode.
2. Every write or destructive action is unmistakable.
3. Every command names where it runs.
4. Every test has an observable pass condition.
5. Failures preserve evidence and give a safe recovery action.
6. Links and image paths resolve.
7. Version-specific claims name a release, tag, or commit.
8. Historical notes are clearly marked and are not in the operator path.

The most relevant official references are Google's
[procedures](https://developers.google.com/style/procedures),
[headings and titles](https://developers.google.com/style/headings), and
[code samples](https://developers.google.com/style/code-samples) guidance.
