# Part 2 data (2026-12-12)

Start `home`, goal `reach_low`, group `arm`, 5 trials per planner, 2 s budget.
Means cover successful trials only. Raw rows: `results.csv`; chart: `results_charts.png`.

| scene | planner | success | mean planning time (s) | mean path length (rad) |
|-------|---------|---------|------------------------|------------------------|
| free  | RRTConnect | 5/5 | 0.011 | 1.027 |
| free  | RRT        | 5/5 | 0.007 | 1.027 |
| free  | RRTstar    | 5/5 | 2.001 | 1.023 |
| free  | PRM        | 5/5 | 0.016 | 1.030 |
| bar   | RRTConnect | 5/5 | 0.036 | 2.734 |
| bar   | RRT        | 5/5 | 0.455 | 2.665 |
| bar   | RRTstar    | 3/5 | 2.019 | 2.142 |
| bar   | PRM        | 4/5 | 0.037 | 2.881 |
| overhang | RRTConnect | 5/5 | 0.018 | 2.247 |
| overhang | RRT        | 5/5 | 0.226 | 2.308 |
| overhang | RRTstar    | 3/5 | 2.006 | 2.205 |
| overhang | PRM        | 5/5 | 0.069 | 2.786 |

## Evidence for the write-up questions

1. Only Revolute_2 differs between the two poses: 2.6 - 1.5708 = 1.029 rad,
   with a 0.01 rad goal tolerance per joint.
2. Both RRTstar `bar` failures were `Planning timed out: 2.0s`
   (`logs/bar_move_group.log`).
3. Planning time standard deviation with the bar: RRT 0.196 s, RRTConnect 0.010 s.
4. `bar` with `--time 0.2` (`results_bar_0.2s.csv`):
   RRTConnect 5/5, RRT 1/5, RRTstar 0/5, PRM 5/5. All 9 failures were timeouts.
5. Bar at z = 0.15 (`logs/bar_z0.15_move_group.log`): all four request adapters ran
   without an error, then `Calling Planner 'OMPL'`, then a contact between `bar` and
   `Link_3`.
   - RRTConnect: `Unable to sample any valid states for goal tree`,
     `GOAL_STATE_INVALID`, after about 30 ms.
   - RRT: used the full 2 s, then `TIMED_OUT`.
   - The bar is back at z = 0.33 in `scenes.yaml`.

The one PRM `bar` failure was not a timeout. The planner returned a path, then
`ValidateSolution` rejected it: 1 of 15 points had `Link_LFinger` touching `bar`
(`INVALID_MOTION_PLAN`).
