# Zetamac performance data

Start with [summary.json](summary.json) for overall results and the split between complete and interrupted sessions. [Operations](operation-stats.json) and [patterns](pattern-stats.json) combine individual observations across both types of session. Use the [monthly session folders](../sessions/) to analyze recent games or compare drills with the same settings.

The [practice index](../../index.json) and [chart](../progress.svg) count completed rounds. Only rounds with observed questions contribute to these analytics. Historical scores and manual entries have no reconstructed answers. A session with no numerical edits is skipped.

## Reading a session

- `day` is the local practice date at the end of the session. `startedAt` and `at` use UTC. `duration` is the selected timer in seconds. Other times are in milliseconds.
- `status` is `complete` at timer expiry or `interrupted` on navigation, restart or recovery of a saved checkpoint. `score` is the site's observed score. `stats.solved` counts observed solutions. If tracking started mid-game, `lateStart` is true and the first partial question is excluded from speed and clean-answer estimates.
- Question `startMs` and `endMs` are relative to the start of observation. `hidden` contains intervals when the game tab was hidden. Timing includes these intervals because the game timer continues. Use `hiddenMs` to filter distractions.
- Each `events` row contains `[ms since question appeared, numeric field value, edit type]`. An empty string means the field was cleared. A pasted number is one observation. `digitGapsMs` measures the gaps between edits that add digits.
- `firstDigitMs` measures time to the first digit, including on unfinished questions. `entryMs` is time from there to a correct answer. Unfinished questions have a null `solveMs`. `unfinishedAtExpiry` distinguishes a timeout from an interruption.
- `wrongAttempts` lists numeric values inconsistent with the correct answer's prefix. For 167, entering 1 and 16 is normal. Entering 168 is an error. `wrongToCorrectMs` measures time from the first error through the solve. `recoveryMs` sums time outside a valid prefix, ending each interval on a valid prefix or clear. An open interval ends at the last observation for this sum.
- `corrections` counts editing actions, including deletions, replacements and undo. `backspaces` counts backward deletions that changed the numeric field. `cleanPct` uses solved questions with fully observed answers. A clean solve has no error or correction.

## Comparing performance

Solve distributions use population standard deviation and linearly interpolated percentiles. Missing measurements are null. The 30-second intervals group questions by end time. A delayed timer tick extends the last interval. Cumulative means use individual observations, so a longer game contributes more observations.

Pattern groups overlap. Near-ten means within 1–2 of a nonzero multiple of ten and near-hundred means within 1–5 of a nonzero multiple of 100. Exact multiples get separate tags. Multiplication contributes once per distinct factor, division once per divisor. Shortcut tags indicate opportunities and cannot tell which strategy the player used.
