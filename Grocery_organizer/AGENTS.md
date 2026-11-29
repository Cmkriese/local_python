# Project Layout

This project is a single-file web app. Keep project files in these locations:

- `index.html` at the top level for the app and GitHub Pages.
- `AGENTS.md`, `prompts.md`, and `spec.md` at the top level.
- `00_planning/` for plans, sketches, and design decisions.
- `01_data/` for source data and sample inputs.
- `02_validation/` for test cases and validation results.
- `03_output/` for screenshots and exported results.

Add a README to each numbered folder describing what belongs there. Keep the
detailed requirements in `spec.md`; do not implement app behavior until it is
defined there.

## Project Status

The starter files and folder structure are in place. The app's purpose is to
turn a weekly meal plan into a combined grocery list; detailed behavior is
still being defined.

## Working Rules

- Read `spec.md` before making any change.
- Pull the latest changes before starting work.
- Keep the specification synchronized with agreed requirements.
- After each request, update `prompts.md` with the prompt author's name from
  `git config user.name`, what they asked, what changed, and whether it worked.
- After each change passes validation, push it to `origin/master`.
- Use US customary units and label every number shown to the user.
- Rerun the validation cases in `spec.md` after every change.
- After meaningful project or folder changes, add a dated entry to this
  file's change log.
- Keep the app in `index.html` unless the specification calls for additional
  source files.

## Change Log

- 2026-11-29: Added the requested specification, workflow, units, and validation rules.
- 2026-11-29: Defined the app purpose as generating a combined grocery list
  from weekly meals.
- 2026-11-26: Added the standard project starter files and numbered folders.