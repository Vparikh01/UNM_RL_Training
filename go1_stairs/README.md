# Go1 stair climbing

| Notebook | What it does |
|---|---|
| `go1_stairs_single.ipynb` | Reference-tracking trot on one staircase (4 steps, 8 cm rise, 30 cm run). Stage 1 is a flat-ground trot, stage 2 a stair-height curriculum. |
| `go1_stairs_multi.ipynb` | Same policy setup, but each episode picks one of several staircases with different rise/run (a geometry bank) so it doesn't overfit one layout. Ends with a generalization sweep over unseen rise/run values. |

## Method

- The reference is a periodic trot: diagonal leg pairs half a cycle apart, swing-foot paths turned into joint angles with planar leg IK.
- Swing clearance target is `step_rise + margin`. There is a clearance reward and a penalty for feet touching down mid-swing.
- A forward velocity command, trunk height above the local ground, and a forward-progress reward drive the climb.
- Stairs are boxes added to the flat-terrain XML, with an analytic `ground_height(x)` used by the rewards and fall checks.

## Media

- `stairs_stage1_final.mp4`, `stairs_stage2_final.mp4`, `stairs_deploy_final.mp4`: single staircase
- `deploy_block0-3.mp4`: multi-staircase policy on each staircase in the bank
- `diagA_stairs4.mp4`: open-loop reference replay before training
- `generalization_plots.png`: results on unseen stair geometry

![generalization](media/generalization_plots.png)
