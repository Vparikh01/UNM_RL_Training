# UNM RL Training

Reinforcement-learning policies for Unitree quadrupeds (Go1 and Go2), trained in simulation with [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) (MJX + Brax PPO). Work done summer 2026.

Tasks covered:

| Folder | Robot | Task |
|---|---|---|
| [go1_jump](go1_jump) | Go1 | Forward jumps, obstacle jumps, jumping onto a platform |
| [go1_stairs](go1_stairs) | Go1 | Stair climbing, single staircase and a bank of varied staircases |
| [go2_stairs](go2_stairs) | Go2 | Stair climbing on the multi-staircase bank (port of the Go1 version) |
| [go2_joystick](go2_joystick) | Go2 | Velocity-command (joystick) locomotion, gait variants |
| [go2_arm](go2_arm) | Go2 + Unitree D1 arm | Walking with an arm: arm commands, figure-8 tracking, grasp, payload curriculum, two robots |

## Results

| | |
|---|---|
| ![Go1 jump onto platform](docs/gifs/go1_jump_platform.gif) <br> Go1 jumping onto a platform | ![Go1 jump 50 cm](docs/gifs/go1_jump_50cm.gif) <br> Go1 jump, 50 cm target |
| ![Go1 stairs](docs/gifs/go1_stairs.gif) <br> Go1 climbing stairs | ![Go2 stairs](docs/gifs/go2_stairs.gif) <br> Go2 on one of the bank staircases |
| ![Go2 joystick](docs/gifs/go2_joystick.gif) <br> Go2 joystick trot | ![Go2 arm routine](docs/gifs/go2_arm_routine.gif) <br> Go2 + D1 chained routine |
| ![Go2 arm figure-8](docs/gifs/go2_arm_figure8.gif) <br> End-effector figure-8 (IK) | ![Two robots](docs/gifs/go2_arm_two_robots.gif) <br> Two Go2 + arm robots |

Full-length videos and plots are in each folder's `media/`.

## Approach

Most of the tasks use the same recipe:

- **Reference tracking with a residual action.** An analytic reference motion (a jump trajectory or a trot gait from leg IK) gives target joint angles `q_ref(t)`. The policy outputs a correction, so the PD target is `q_des = q_ref + scale * a`. The gait phase is part of the observation.
- **Exp-kernel rewards.** Tracking terms of the form `w * exp(-err^2 / sigma^2)`, plus task terms (forward progress, height, clearance) and small regularizers.
- **Reference state initialization.** Episodes start at random points along the reference, so later phases get trained early.
- **Curricula.** Training runs in stages (e.g. jump distance, obstacle height, stair rise), each warm-started from the previous checkpoint.

The first Go1 jump notebook (`go1_jump_ppo_curriculum`) is plain PPO with a curriculum and no reference. It's kept because it shows why the reference-tracking version was needed.

## Running

Every notebook is a self-contained Colab notebook. Open it with the "Open in Colab" badge at the top and use a GPU runtime. The setup cells install MuJoCo, MJX, Brax and Playground. Checkpoints and videos are saved to Google Drive (`/content/drive/MyDrive/...`), so mount Drive or change the paths in the config cell.

Trained checkpoints aren't in the repo because of their size.

## Credits

- [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground): Go1 environments and training setup (Apache 2.0)
- [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie): Go2 model (`go2_mjx.xml`)
- Unitree D1 arm model adapted from Unitree's published description files
