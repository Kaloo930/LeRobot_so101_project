# Recording Demonstration Episodes for the SO-101 Arm in LeRobot

To record demonstration episodes for the **SO-101 arm** in LeRobot, configure your hardware ports, IDs, and camera indices in the `lerobot-record` command, then use the live keyboard shortcuts to manage episode collection and object resets.

---

## 1. Pre-Recording Hardware Check [Done (If camera seems to be blurry, turn the lens until it sharpens, might take a few revolutions)]

Before running the recording script, ensure your device mappings match your calibration files:

* **Serial Ports (`--robot.port` / `--teleop.port`):** Run `lerobot-find-port` (or `ls /dev/ttyACM*`) to verify which USB port belongs to the follower arm and which belongs to the leader arm.
* **Calibration IDs (`--robot.id` / `--teleop.id`):** Use the exact same string IDs you used during `lerobot-calibrate` (e.g., `my_awesome_follower_arm` and `my_awesome_leader_arm`) so LeRobot loads the correct joint offsets.
* **Camera Indices (`index_or_path`):** Run `lerobot-find-cameras` to detect connected OpenCV webcams and verify their numeric indices (e.g., `0` for front/wrist, `2` for overhead/side). Avoid moving fixed workspace cameras once recording begins.   [Find cameras may not be able to display second camera possible because of YUYV bottleneck]



---

## 2. Run the `lerobot-record` Command [(Index/path may change so use find cameras and check the output (../lerobot/outputs/captured_images) -> (/video2) to see the index/path or use direct path)] 

Execute the recording command in your terminal, replacing the ports, IDs, camera indices, and dataset repository ID with your setup:

### 2.1 Run pip install if there is ImportError (commands may differ)
```bash
pip install 'lerobot[dataset]'
pip install 'lerobot[viz]'
```


### 2.2 Actual running of the recording
```bash
    lerobot-record \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0 \
    --robot.id=my_awesome_follower_arm \
    --robot.cameras="{ front: {type: opencv, index_or_path: /dev/v4l/by-id/usb-icSpring_icspring_camera_20240307110322-video-index0, width: 640, height: 480, fps: 30, fourcc: 'MJPG'}, side: {type: opencv, index_or_path: /dev/v4l/by-id/usb-Jieli_Technology_USB_Composite_Device-video-index0, width: 640, height: 480, fps: 25, fourcc: 'MJPG'} }" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --teleop.id=my_awesome_leader_arm \
    --display_data=true \
    --dataset.repo_id=local/so101_record_test \
    --dataset.no_stamp=true \
    --dataset.root=$HOME/lerobot_data/so101_strawberry_blue_marker \
    --dataset.push_to_hub=false \
    --dataset.num_episodes=5 \
    --dataset.single_task="Strawberry over blue marker"

```

### 2.3 To continue recording more episodes (append)
```bash
    lerobot-record \
    --robot.type=so101_follower \
    --robot.port=/dev/ttyACM0 \
    --robot.id=my_awesome_follower_arm \
    --robot.cameras="{ front: {type: opencv, index_or_path: /dev/v4l/by-id/usb-icSpring_icspring_camera_20240307110322-video-index0, width: 640, height: 480, fps: 30, fourcc: 'MJPG'}, side: {type: opencv, index_or_path: /dev/v4l/by-id/usb-Jieli_Technology_USB_Composite_Device-video-index0, width: 640, height: 480, fps: 25, fourcc: 'MJPG'} }" \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --teleop.id=my_awesome_leader_arm \
    --display_data=true \
    --dataset.repo_id=local/so101_record_test \
    --dataset.no_stamp=true \
    --dataset.root=$HOME/lerobot_data/so101_strawberry_blue_marker \
    --resume=true \
    --dataset.push_to_hub=false \
    --dataset.num_episodes=35 \
    --dataset.single_task="Strawberry over blue marker"

```


---

## 3. Episode Workflow & Varying Object Positions

The recording loop alternates between active demonstration and workspace resets:

1. **Demonstrate:** Guide the leader arm smoothly to complete the task with the follower arm. Press **Right Arrow (`→`)** upon completion to avoid idle time.
2. **Vary Objects:** During the reset phase, reposition the target object across varied workspace locations to prevent trajectory memorization and improve policy generalization. Press **Right Arrow (`→`)** to skip the remaining reset timer and launch the next episode.

---

## 4. Keyboard Controls Reference

Ensure the terminal or display window is active for hotkeys to register:

| Key | Alternate Key | Action | When to Use |
| :--- | :--- | :--- | :--- |
| **Right Arrow (`→`)** | `n` | **Save & Advance:** Skips/ends the current recording or reset phase. | Immediately after completing a grasp/place or finishing object resets. |
| **Left Arrow (`←`)** | `r` | **Discard & Re-record:** Deletes the current episode and resets the counter. | If you drop an object, collide with the workspace, or bungle a movement. |
| **Escape (`ESC`)** | `q` | **Stop Session & Save:** Ends the session and processes collected data. | To safely conclude recording while keeping finished episodes. |
