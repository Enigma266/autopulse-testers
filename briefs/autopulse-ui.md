# Brief: AutoPulse OBD UI/UX audit (no Bluetooth hardware)

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes.

AutoPulse OBD is an Arabic-first OBD-II diagnostics app. It normally talks to a
Bluetooth ELM327 adapter plugged into a car. The test phone has NO Bluetooth
adapter, NO ELM327 and NO car. This is expected.

## Do not test the hardware
- Do not try to enable Bluetooth, pair, scan for devices, or "fix" a connection.
- Do not report "Bluetooth unavailable", "no adapter found", "no car data" or
  "cannot connect" as bugs. They are outside this test.
- If a flow is completely blocked by the missing adapter, note it once, go back,
  and spend your actions on the screens that work without it.

## Focus on what the phone can show
1. First launch and the dashboard as a new user: empty state, clarity, layout.
2. Settings: language switching (Arabic <-> English), theme, text size, any other
   preferences that work without a connection.
3. Arabic / RTL: check that text, icons, arrows, progress indicators and dialogs
   are mirrored correctly. Report mixed-direction text and untranslated strings.
4. Large text and small screens: cut text, overlapping controls, buttons hidden by
   the navigation bar, content behind the status bar.
5. Dark mode: contrast of text, cards, charts, disabled states, dialogs.
6. Accessibility: controls with no name, touch targets under 48 dp, colour-only
   status indicators.
7. Empty, error and loading states that do not need an adapter.

## Reporting
- Use the persona's own words and device for the score.
- Every issue: screenshot number(s), steps, actual result, expected result,
  severity (blocker / major / minor / cosmetic).
- Keep the report about UI, copy, layout, translation and accessibility. The team
  will test the OBD protocol separately on a real phone and adapter.
