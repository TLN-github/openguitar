# OpenGuitar roadmap

Last updated: 2026-12-15

## Current state

The public repository and initial project documentation exist. No application code, hardware verification, releases or adoption have been established.

## Milestone 1 — MIDI discovery (next)

Build a small browser-based diagnostic tool, with no backend or account requirement.

- [ ] Add a simulated MIDI input mode for repeatable testing.
- [ ] Request Web MIDI access from an explicit user action and list available inputs.
- [ ] Display timestamp, channel, note number, velocity, note-on/off, pitch bend and control changes.
- [ ] Handle note-on with zero velocity, overlapping notes and device disconnects.
- [ ] Test the AeroBand Guitar over a USB data connection on macOS and Chrome.
- [ ] Document observed channel assignments, tuning, note lifecycle and expression support, including firmware and connection type.
- [ ] Determine whether physical string/fret inference is reliable. If it is not, show pitch-only data and clearly label uncertainty.

Exit criterion: repeatable simulated tests and a real-device test that establishes what OpenGuitar can and cannot infer. Hardware claims must follow observations.

## Milestone 2 — Interactive fretboard (first useful release)

- [ ] Map MIDI notes onto a configurable guitar tuning and fretboard.
- [ ] Highlight active notes and, when verified, physical string/fret locations.
- [ ] Detect common chord types, including inversions where possible, and show alternatives for ambiguous voicings.
- [ ] Provide a simple explore mode with note names, intervals and chord tones.
- [ ] Test strummed chords, muted notes, sustained notes and connection loss.
- [ ] Publish a browser demo over HTTPS, setup instructions, compatibility notes and a tagged release.

Exit criterion: a guitarist can connect a supported device, play and obtain understandable feedback; a newcomer can reproduce setup without maintainer assistance.

## Milestone 3 — Feedback and compatibility

- [ ] Invite real guitarists and developers to test the release.
- [ ] Prioritize reported issues over speculative feature growth.
- [ ] Add reproducible MIDI fixtures and regression tests.
- [ ] Improve accessibility, latency and device compatibility based on evidence.
- [ ] Document contributions and release changes.

## Later directions (not scheduled)

Interactive theory lessons; ear training; song practice with authorized content; responsive backing musicians; composition tools; musical games; a reusable MIDI guitar engine if the code and external demand justify extraction.

## Maintenance

Keep work in small, independently useful increments. Use issues and release notes to track real work, not artificial activity. Reassess priorities after each release. No fixed delivery calendar or adoption claims.
