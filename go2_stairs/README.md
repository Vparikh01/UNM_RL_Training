# Go2 stair climbing

`go2_stairs_multi.ipynb` ports the Go1 multi-staircase setup ([../go1_stairs](../go1_stairs)) to the Go2.

Playground has no Go2 locomotion package, so the model comes from MuJoCo Menagerie's `unitree_go2/go2_mjx.xml`. It's patched to match the Go1 scene: foot sites, foot contact sensors, and floor friction. Gains, nominal height (0.27 m) and a few reward weights are retuned for the Go2. Everything else is the same as the Go1 version.

## Media

- `stairs_climb.mp4`: climbing onto raised steps
- `stairs_stage1_flat.mp4`: flat-ground trot
- `stairs_stage2_bank.mp4`: training on the staircase bank
- `deploy_block0-3.mp4`: final policy on each staircase
- `generalization_plots.png`: unseen rise/run sweep

![generalization](media/generalization_plots.png)
