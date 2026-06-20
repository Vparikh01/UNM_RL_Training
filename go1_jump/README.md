# Go1 jumping

Three notebooks, in the order they were written:

| Notebook | What it does |
|---|---|
| `go1_jump_ppo_curriculum.ipynb` | First attempt: plain PPO with a staged curriculum (vertical jump, then forward jump with increasing distance, then an obstacle). No reference motion. |
| `go1_jump_reference_tracking.ipynb` | Main approach: an analytic jump reference (crouch, push-off, flight, landing) and a residual policy that tracks it. Stages go from imitation to forward jumps, obstacles and higher arcs. |
| `go1_jump_platform.ipynb` | Extends the reference-tracking policy to land on a raised platform, plus a sweep over platform height and friction. |

## Method

- Target joints `q_des = q_ref(phase) + scale * a`, with the phase in the observation.
- Exp-kernel rewards on joint, trunk height and orientation tracking, plus task terms for distance and landing.
- Random start phase (RSI), so the landing gets trained from the start.
- "Diagnostic A" replays the reference open-loop (zero action) before training, to check the reference is physically reasonable.
- Each stage warm-starts from the previous checkpoint.

## Media

- `ref_stage1_final.mp4`, `ref_stage3_final.mp4`, `ref_stage6v2_final.mp4`: stage results
- `platform_jump.mp4`, `platform_jump_side.mp4`: platform jump, two camera angles
- `deploy_final.mp4`, `deploy_platform.mp4`: final policies
- `h25cm_side.mp4` ... `h50cm_side.mp4`: jumps at different target heights
- `sweep_heatmap.png`, `sweep_lines.png`: platform height x friction sweep
- `ppo_stage*.mp4`, `ppo_stage2_training.png`: the earlier plain-PPO attempt

![sweep](media/sweep_heatmap.png)
