# Go2 + Unitree D1 arm

A Unitree D1 arm mounted on the Go2, built from the D1 MJCF and the meshes in `d1meshes/`. Upload that folder to Drive, or point the mesh path in the notebooks at it.

| Notebook | What it does |
|---|---|
| `go2_arm.ipynb` | Go2 joystick base (part 1), then joystick walking with the arm attached, arm-command policies, a chained walk/arm routine, and two-robot scenes. |
| `go2_arm_figure8_grasp.ipynb` | Streamlined version focused on end-effector figure-8 tracking and grasping. |
| `go2_arm_cartesian_figure8.ipynb` | Cartesian (IK-based) figure-8 tracking, and a payload curriculum up to 5 kg at the gripper. Also has a two-robot carry env (`Go2DuoCarry`, two robots welded to one bar), but that training run diverged and there's no working policy yet. |

## Media

- `arm_reach.mp4`, `arm_poses.mp4`: reaching a target, cycling through arm poses
- `multi_robot.mp4`: several robots walking in pairs
- `chained_routine.mp4`: walking and arm motions chained in one rollout
- `arm_command_*.mp4`, `arm_targets.mp4`: arm reaching commanded poses
- `ik_figure8.mp4`, `figure8_grasp.mp4`: end-effector figure-8
- `ik_payload.mp4`, `payload_curriculum.mp4`: tracking with a payload
- `two_robots_*.mp4`, `duet_*.mp4`: two robots in one scene, (from `go2_arm.ipynb`)
- `routine_timeline_arm.png`: commands over a routine
