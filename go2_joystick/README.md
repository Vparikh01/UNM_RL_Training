# Go2 joystick locomotion

`go2_joystick.ipynb` trains a velocity-command policy for the Go2, starting from MuJoCo Playground's Go1 joystick task and the Menagerie Go2 model. The policy follows commanded forward, lateral and yaw velocities.

It also trains walk, trot and run gait variants from the base checkpoint, and chains them in a scripted routine.

## Media

- `walk_and_turn.mp4`: walking and turning on joystick commands
- `walk.mp4`, `trot.mp4`, `run.mp4`: gait variants
- `episode_reward.png`, `reward_terms.png`, `episode_length.png`: training curves
- `routine_timeline.png`: commands and velocities over a chained routine

![reward terms](media/reward_terms.png)
