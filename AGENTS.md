# OpenGuitar — development instructions

## Mission

Build an enjoyable, accessible, open-source musical environment centered on guitar playing. Prioritize useful software and genuine musical experiences over feature count or repository activity.

## Working context

Read README.md and ROADMAP.md at the beginning of development sessions. Inspect the actual code, branch and relevant issues before making claims or changes. The roadmap is the durable source of current priorities; update it when material progress or decisions change.

The project is a lightweight hobby project. Keep it independent of other repositories, businesses, customer data and private infrastructure. Prefer small sessions and avoid expanding scope without maintainer agreement.

## Initial technical direction

Start with a simple browser application using standard Web MIDI APIs, plain web technologies and minimal dependencies. Use JavaScript modules and pure functions where practical. A build system, framework, server, database or AI service is not required for the diagnostic prototype. Revisit these decisions only when an actual need arises.

Separate MIDI input, event normalization, active-note state, device profiles, musical analysis and UI as the application grows. Do not publish a separate library until there is a demonstrated reason to do so.

## MIDI and musical correctness

- Test with simulated events before hardware testing; label simulated results.
- Treat AeroBand as the first intended test device, not confirmed supported hardware.
- Verify real device and firmware behavior before relying on string/channel mappings, expression, tuning or note-off semantics.
- MIDI pitch alone does not determine a physical guitar string or fret. Report ambiguity rather than inventing precision.
- Handle zero-velocity note-on, overlapping notes, device disconnects and state resets.
- For strummed chords, account for notes arriving at different times; distinguish possible chord labels from certainty.
- Use explicit, configurable tuning and device mappings.
- Prefer deterministic analysis and repeatable tests. Do not introduce paid or generative AI dependencies by default.

## Engineering and collaboration

- Keep changes focused and review existing files before editing.
- Preserve the MIT license and respect dependency and asset licenses. Use original, public-domain or appropriately licensed musical examples; do not bundle unauthorized songs or tablature.
- Default to processing MIDI locally. No analytics, uploads or accounts without explicit maintainer approval. Never commit secrets, personal details or private data.
- Provide clear errors, keyboard-accessible controls and useful fallbacks for unsupported browsers or denied MIDI permissions.
- Add tests for new parsing and theory logic; run available checks before claiming success. Report limitations and hardware tests that remain outstanding.
- Commit with descriptive messages. Never fabricate tests, community adoption, hardware compatibility, maintenance history or contributor activity.
- Do not force-push, change repository visibility, publish releases, or alter licenses without explicit authorization.

## Checkpoint

At the end of a meaningful work session, summarize what actually changed, what was tested, open questions and the next actionable step. Update ROADMAP.md if priorities or milestone status changed. Keep durable notes concise; no elaborate project management system is necessary.
