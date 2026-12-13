# Homework data (simulation runs, 2026-12-13)

Raw output is in `logs/`.
This file holds numbers and log evidence, not write-up answers.

## Poses (in `buzz_arm.srdf`)

| pose | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|
| pick_hover  | 0.0065 | 1.2067 | 2.5400 | 2.5365 | 1.5708 |
| pick_grasp  | 0.0065 | 2.1092 | 3.0413 | 1.1327 | 1.5708 |
| place_hover | 1.2282 | 1.2067 | 2.5400 | 2.5365 | 1.5708 |
| place_grasp | 1.2282 | 2.1092 | 3.0413 | 1.1327 | 1.5708 |
| retreat     | 1.2282 | 1.1961 | 2.3305 | 2.7566 | 1.5708 |

`grab` is Revolute_RFinger = 0.04. Place poses are the pick poses with Revolute_1
turned 70 degrees, so tool0 is 0.12 m up at both grasps.

## Section 3: waiting and checking

- Right after move_group reported success for `reach_low`, Revolute_2 was 0.043 rad
  from its final value and moving at 0.47 rad/s. It took about 0.3 s to get within
  0.01 rad (`settling_after_success.txt`).
- Original script: `pick_grasp` failed with CONTROL_FAILED in 3 of 3 runs, the script
  attached the block anyway and printed "done" (`unfixed_run*.txt`). Reason:
  `start point deviates from current robot state more than 0.01`.
- Fixed script, no wall: 3 of 3 runs placed the block upright.

## Section 4: the wall

| | carry path length, pick_hover to place_hover | result |
|---|---|---|
| without `planner_attach()` | 1.21 to 1.22 rad (3 runs) | block hit the wall, 3 of 3 |
| with it, plus 1.5 cm margin | 1.59 to 3.78 rad, median 2.10 (20 runs) | block placed, 20 of 20 |

Before the margin was added: 9 of 12 placed, 3 of 12 hit the wall.

## Section 5

A. `ik_check`, same result for pick_grasp and place_grasp, with and without collision checking:
- works: radial out, radial 20 down, radial 20 up
- no solution: radial 45 down, down, up, radial in, tangent, 45 off radial

B. `cartesian_check` (wall loaded):

| pair | straight line | Cartesian fraction | joint-space plan | tool0 strays |
|---|---|---|---|---|
| pick_hover to pick_grasp  | 16.9 cm | 0.38 | found, 1.74 rad | 2.6 cm |
| pick_hover to place_hover | 20.6 cm | 0.00 | found, 1.22 rad | 3.0 cm |

## `tf2_echo base_link tool0` at pick_grasp

See `logs/tf2_echo_pick_grasp.txt`. Translation (0.381, 0.148, 0.121).

## Problems met on the way

1. Grasping at 8 cm jammed in 4 of 10 descents, and at 10 cm in up to 6 of 10: a finger landed on top of the block
   (tool0 stopped at 0.151 m, block top is at 0.150 m). MoveIt still reported success.
   At 12 to 13 cm: 0 jams in 90 descents.
2. `grab` = 0.2 twisted the block by about 24 degrees, so the planner's copy did not match it.
3. `reset_block` did not always release the weld. After a failed run the block could still be
   hanging from the arm when the next run started.
4. `check_sim` sometimes reports move_group or controller_manager as missing when they are
   running. It named different nodes on repeated runs. Run it again before relaunching.

## Changes beyond what HW.md asks for (`pick_place.py`)

- `ARRIVAL_TOLERANCE`: stops if the arm comes to rest more than 0.05 rad from its goal.
- `CARRY_MARGIN`: the planner's block is 1.5 cm wider on each side.
