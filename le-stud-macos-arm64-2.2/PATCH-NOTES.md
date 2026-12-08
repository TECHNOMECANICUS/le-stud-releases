# Le stud’ 2.2 — Patch notes

# New features

- Integrated Software Update presents release artwork, highlights, and full patch notes, with a direct installer download.
- Completion and shipping celebrations appear after their events are successfully saved.
- Task deadline notifications include identifiers and routing to their related task or Tasks view when activated.
- Project cards include contextual actions for opening, editing, archiving, restoring, and deleting projects.

## Improvements

- Project progression more accurately reflects production stages and completed tasks.
- Shipping updates project visibility while preserving its actual progress and saved export.
- Public version labels omit a zero patch component, while internal versions retain all three components.
- Dialog coordination and keyboard focus are more consistent.

## Stability and reliability

- Project and reference deletion preserve workspace data when confirmation or persistence fails.
- Native asynchronous confirmation now waits for an explicit affirmative response.
- Workspace persistence safeguards preserve the last saved state when a write fails.
- Automated regression coverage now includes deletion, shipping, dialogs, and release metadata.
