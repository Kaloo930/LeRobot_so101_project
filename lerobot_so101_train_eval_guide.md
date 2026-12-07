# LeRobot SO-101: Dataset Verification, Training, and Evaluation Guide

This guide walks through the end-to-end workflow for verifying recorded demonstrations, training an Action Chunking Transformer (ACT) policy, and evaluating the trained model on your physical SO-101 follower arm.

---

## Step 1: Verify Your Recorded Dataset

Before spending GPU time on training, confirm that your episodes, camera feeds, and joint trajectories recorded cleanly without dropped frames or frozen video.

### 1A. Replay an Episode on the Physical Arm [Done]
Run `lerobot-replay` pointing to your dataset to make sure the follower arm reproduces your recorded motion smoothly:

```bash
lerobot-replay \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_follower_arm \
  --dataset.repo_id=local/so101_record_test \
  --dataset.root=$HOME/lerobot_data/so101_strawberry_blue_marker \
  --dataset.episode=0
  
```

* **Local-only datasets:** If your dataset has not been pushed to the Hugging Face Hub, add `--dataset.root=~/.cache/huggingface/lerobot/${HF_USER}/your_dataset_name` (or your custom dataset directory).
* **Port variations:** Replace `/dev/ttyACM0` with your follower arm's port (e.g., `/dev/tty.usbmodem...` on macOS or `COM3` on Windows).
* **Spot-checking:** Test `--dataset.episode=0`, a middle episode, and your last episode to confirm consistent motion across the recording session.

### 1B. Inspect Video and Sensor Alignment
* **Visualize locally:** Use 
`lerobot-dataset-viz \
  --repo-id=local/so101_record_test \
  --root=$HOME/lerobot_data/so101_strawberry_blue_marker \
  --episode-index=0` 
  to open Rerun and inspect synchronized camera streams alongside joint states and actions.

* **Check metadata:** Open `meta/info.json` inside your dataset folder to note your exact camera keys, image resolutions, and FPS—you will need these exact values during evaluation.

---

## Step 2: Train the Policy (`lerobot-train`)

Action Chunking Transformer (**ACT**) is the recommended starting policy for single-task SO-101 manipulation.


1. **Start training:** Run `lerobot-train` on a machine with an NVIDIA CUDA GPU (or set `--policy.device=mps` on Apple Silicon):

```bash
lerobot-train \
  --dataset.repo_id=local/so101_record_test \
  --dataset.root=$HOME/lerobot_data/so101_strawberry_blue_marker \
  --policy.type=act \
  --output_dir=outputs/train/act_so101_strawberry \
  --job_name=act_so101_strawberry \
  --policy.device=cuda \
  --policy.push_to_hub=false \
  --save_freq=10000
```

### Key Training Flags to Adjust
* `--dataset.root=/path/to/local/dataset`: Required if training strictly from a local dataset not uploaded to the Hub.
* `--steps`: Defaults to `100000`. For ~50 short pick-and-place episodes, strong checkpoints typically emerge between **15,000 and 50,000 steps** (roughly 1–4 hours on a mid-range NVIDIA GPU).
* `--batch_size`: Defaults to `8`. Reduce to `4` if you hit CUDA out-of-memory errors, or increase to `16`–`32` on higher-VRAM GPUs.
* `--save_freq`: Controls how often checkpoints are saved inside `outputs/train/act_so101/checkpoints/`.
* `--wandb.enable=true` or `--trackio.enable=true`: Logs training loss curves so you can monitor convergence.

---

## Step 3: Locate Your Trained Checkpoint

Once training finishes—or reaches an intermediate checkpoint step you want to test—locate the `pretrained_model` directory:

* **Local checkpoint path:** `outputs/train/act_so101/checkpoints/last/pretrained_model` (or a numbered step folder such as `020000/pretrained_model`).
* **Hugging Face Hub repo ID:** `${HF_USER}/act_so101_policy` (if pushed during training).

---

## Step 4: Evaluate on the Real SO-101 Arm

To run autonomous inference on the physical robot, connect **only the follower arm** (disconnect or omit `--teleop` flags). Keep `--robot.id`, `--robot.cameras`, and your task prompt identical to what you used during recording.

### Option A: Current LeRobot (`lerobot-rollout`)
In current LeRobot releases, use `lerobot-rollout` and prefix the evaluation dataset name with `rollout_` (or `eval_`):

```bash
lerobot-rollout \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_follower_arm \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30} }" \
  --dataset.repo_id=${HF_USER}/rollout_act_so101 \
  --dataset.num_episodes=10 \
  --dataset.single_task="Pick up the object and place it in the bin" \
  --policy.path=outputs/train/act_so101/checkpoints/last/pretrained_model
```

### Option B: Legacy LeRobot (`lerobot-record --policy.path`)
In earlier LeRobot versions, evaluation runs through `lerobot-record` with `--policy.path` and an `eval_` dataset prefix:

```bash
lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_follower_arm \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30} }" \
  --dataset.repo_id=${HF_USER}/eval_act_so101 \
  --dataset.num_episodes=10 \
  --dataset.single_task="Pick up the object and place it in the bin" \
  --policy.path=outputs/train/act_so101/checkpoints/last/pretrained_model
```

---

## Step 5: Troubleshooting Common Evaluation Issues

* **Inaccurate grasps or hovering:** Usually caused by shifted camera angles or lighting changes since data collection. Re-align your camera mounts to match the recorded frames.
* **Poor generalization to new object spots:** Record additional episodes covering the missed object positions and orientations, merge or resume recording (`--resume=true`), and retrain.
* **Camera schema mismatch errors:** Confirm that the camera dictionary keys (e.g., `front`, `wrist`), resolutions, and FPS in your command match `meta/info.json` in your training dataset.
* **Jerky or jittery motion:** Try testing an earlier checkpoint (e.g., `020000` or `030000` instead of `100000`) in case the policy overfit to later training steps.
