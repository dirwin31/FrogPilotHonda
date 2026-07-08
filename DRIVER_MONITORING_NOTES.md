# Driver Monitoring Tuning Notes

Review of changes to `selfdrive/monitoring/helpers.py` (2026-07-07, branch `AddHondaTweaks`).

## What changed

| Setting | Stock | New | Effect |
|---|---|---|---|
| `_AWARENESS_TIME` | 30s | 45s | Longer passive (wheel-touch) timeout |
| `_DISTRACTED_TIME` | 11s | 24s | Longer active-distraction timeout before terminal alert |
| `_DISTRACTED_PRE_TIME_TILL_TERMINAL` | 8s | 12s | Pre (green) alert window |
| `_DISTRACTED_PROMPT_TIME_TILL_TERMINAL` | 6s | 9s | Prompt (orange) alert window |
| `_EE_THRESH11` | 0.25 | 0.55 | E2E distraction threshold (uncalibrated) — less sensitive |
| `_EE_THRESH12` | 7.5 | 12.0 | E2E distraction multiplier (calibrated) — less sensitive |
| `_EE_NOT_READY_PROB_MIN` | — | 0.50 | New floor on the E2E threshold |
| `_POSE_PITCH_THRESHOLD` / `_SLACK` | 0.3133 / 0.3237 | 0.42 / 0.50 | ~34% wider allowed head pitch |
| `_POSE_YAW_THRESHOLD` / `_SLACK` | 0.4020 / 0.5042 | 0.55 / 0.70 | ~37% wider allowed head yaw |

Also refactored the EE1 check in `_get_distracted_types()` to compute `ee1_threshold`
in both branches and compare once — correct, and cleaner than the original.

## Review verdict

Nothing broken:

- Compiles clean (`py_compile`).
- Timer invariants hold: `PROMPT (9) < PRE (12) < TIME (24)`, so the
  pre → prompt → terminal escalation order is preserved.
- Pose invariants hold: `SLACK > THRESHOLD` for both pitch and yaw, which the
  `interp` in `_set_policy()` requires.
- EE1 refactor: `ee1_threshold` is assigned on both branches; no undefined path.
- `test_monitoring.py` assertions are parameterized on the settings and the new
  timeouts still fit inside the fixed test windows (worst case ~77.5s vs 120s).

Minor cleanup available (not a bug): in the uncalibrated branch,
`max(_EE_THRESH11, _EE_NOT_READY_PROB_MIN)` = `max(0.55, 0.50)` — the floor
never does anything there.


## Rules for future edits to this file

1. **Keep the ordering invariants.** `PROMPT < PRE < TIME` for both the
   `_DISTRACTED_*` and `_AWARENESS_*` groups, and `SLACK >= THRESHOLD` for pose
   pitch/yaw. Breaking these won't error — it silently scrambles the alert
   escalation order, which is worse than a crash.
2. **Check `test_monitoring.py` whenever touching timeouts.** The tests self-adjust
   to the constants, but the fixed windows (`TEST_TIMESPAN = 120`, the 60s
   red-light phase) don't. Pushing `_AWARENESS_TIME` past ~100s will index past
   the end of the simulated run.
3. **Run the DM tests before committing** (on the comma device or a Linux openpilot
   dev env — the Mac checkout has no Python env):
   `pytest selfdrive/monitoring/test_monitoring.py`
4. **Threshold refactors: compute in branches, compare once.** The EE1 pattern used
   here is the right one — avoid duplicating a comparison expression across
   branches, which lets the paths drift apart over time.
