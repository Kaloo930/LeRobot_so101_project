# Complete End-to-End Setup & Testing Guide: LeRobot SO-101 on Ubuntu

This guide covers every step required to set up a fresh Ubuntu Linux laptop, install the Hugging Face **LeRobot** framework, configure and calibrate your **SO-101** leader and follower robotic arms, and test live teleoperation.

---

## Phase 1: Prepare Your Fresh Ubuntu System

Open your terminal (`Ctrl + Alt + T`) and install essential build tools, Git, USB serial permissions, and Conda.

### 1. Install System Build Tools & Git [Done]
Update your package list and install the compilers and USB libraries required by Python and Feetech motor drivers:

```bash
sudo apt update
sudo apt install -y git curl build-essential cmake pkg-config libusb-1.0-0-dev
```

*(Note: If you previously interrupted an `apt upgrade` command with `Ctrl + C`, run `sudo dpkg --configure -a` first to clear any package locks).*

### 2. Grant Permanent USB Serial Port Permissions [Done]
Linux blocks regular users from accessing USB serial devices (`/dev/ttyACM*`) by default. Add your user account to the `dialout` group so you do not have to run `sudo chmod` every time you reboot:

```bash
sudo usermod -aG dialout $USER
```

### 3. Install Miniconda (Python Environment Manager) [Done Option B]
Download the Linux x86_64 installer directly through your web browser or terminal:

* **Option A (Browser Download - Recommended if `curl` is blocked):**
  1. Open your browser and visit `https://repo.anaconda.com/miniconda/`
  2. Download **`Miniconda3-latest-Linux-x86_64.sh`** (saves to `~/Downloads`).
  3. Run the installer in your terminal:
     ```bash
     bash ~/Downloads/Miniconda3-latest-Linux-x86_64.sh
     ```
* **Option B (Terminal Download):**
  ```bash
  curl -L -o miniconda.sh https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  bash miniconda.sh
  ```

**During the Miniconda installer prompts:**
1. Press `Enter` to view the license, then press `q` to exit the text viewer.
2. Type `yes` and press `Enter` to accept the license.
3. Press `Enter` to accept the default installation path (`/home/<your-username>/miniconda3`).
4. Type `yes` and press `Enter` when asked to initialize Conda.

### 4. Reboot Your Laptop
**Restart your computer now.** Both the `dialout` USB group permissions and the Conda shell initialization require a fresh session to take effect.

---

## Phase 2: Install LeRobot & Feetech Motor Dependencies

After rebooting, open a new terminal (`Ctrl + Alt + T`). You should see `(base)` at the beginning of your command prompt.

### 0.5. Accept TOS if error occurs [Done]
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r

```

### 1. Create and Activate the Python 3.12 Environment [Done]
```bash
conda create -y -n lerobot python=3.12
conda activate lerobot
```
*(Your prompt should now change from `(base)` to `(lerobot)`).*

### 2. Clone the LeRobot Repository [Done]
```bash
git clone https://github.com/huggingface/lerobot.git ~/lerobot
cd ~/lerobot
```

### 3. Install FFmpeg and LeRobot (with Feetech Support) [Done]
```bash
conda install -y ffmpeg -c conda-forge
pip install -e ".[feetech]"
```

*(Optional: If your laptop has an NVIDIA GPU and you want to verify CUDA/GPU access for local model training later, run `nvidia-smi` to check your driver status).*

---

## Phase 3: Hardware Connection & USB Port Identification [Done]

> **Power Supply Warning:**
> * **Leader Arm:** Always use the **5V** power supply.
> * **Follower Arm:** Use the **5V** supply (Standard edition) or **12V** supply (Pro edition / 12V servos). Never plug 12V into a 5V-rated servo or board.

Plug **only one arm** into your laptop at a time so you can identify which serial port corresponds to each arm.

### 1. Identify the Follower Arm Port [Done (/dev/ttyACM0)]
1. Connect power and the USB-C cable to the **Follower arm** only.
2. Run:
   ```bash
   lerobot-find-port
   ```
3. When prompted in the terminal, **unplug the Follower's USB-C cable** and press `Enter`.
4. Note the port name displayed (typically `/dev/ttyACM0`), then plug the USB-C cable back in.

### 2. Identify the Leader Arm Port [Done (/dev/ttyACM1)]
1. Keep the Follower plugged in, and now connect power and the USB-C cable to the **Leader arm**.
2. Run:
   ```bash
   lerobot-find-port
   ```
3. When prompted, **unplug the Leader's USB-C cable** and press `Enter`.
4. Note the second port name displayed (typically `/dev/ttyACM1`), then plug the USB-C cable back in.

---

## Phase 4: Assign Motor IDs *(Skip if Pre-Assembled)* [Skipped]

If your kit came pre-assembled, your motors already have IDs `1` through `6` assigned—skip directly to **Phase 5**.

If you are assembling from loose Feetech STS3215 servos, assign their IDs **one motor at a time** before daisy-chaining them together:

### 1. Configure Follower Arm Motors 
```bash
lerobot-setup-motors   --robot.type=so101_follower   --robot.port=/dev/ttyACM0
```
* Follow the on-screen instructions: connect **only one motor** at a time to the controller board (starting with `gripper` ID 6 down to `shoulder_pan` ID 1) and press `Enter` after each.

### 2. Configure Leader Arm Motors
```bash
lerobot-setup-motors   --teleop.type=so101_leader   --teleop.port=/dev/ttyACM1
```
* Repeat the exact same single-motor connection sequence for the leader arm.

---

## Phase 5: Calibrate Both Arms

Clamp both arms firmly to your desk or workbench with clear space around them so they cannot collide during motion.

### 1. Calibrate the Follower Arm [Done]
Replace `/dev/ttyACM0` if your follower arm was assigned a different port in Phase 3:

```bash
lerobot-calibrate   --robot.type=so101_follower   --robot.port=/dev/ttyACM0   --robot.id=my_follower_arm
```
1. **Center position:** Manually move all joints of the Follower arm to the **middle of their range of motion** (an upright, neutral L-shape/neutral wrist pose), then press `Enter`.
2. **Range of motion sweep:** Gently move every joint (base rotation, shoulder, elbow, wrist pitch, wrist roll, and gripper) through its **full physical range of motion** so the script records `MIN` and `MAX` encoder limits.
3. Press `Enter` to save the calibration profile 

### 2. Calibrate the Leader Arm [Done]
Replace `/dev/ttyACM1` if your leader arm was assigned a different port:

```bash
lerobot-calibrate   --teleop.type=so101_leader   --teleop.port=/dev/ttyACM1   --teleop.id=my_leader_arm
```
1. Move all joints of the Leader arm to the **middle of their range of motion** and press `Enter`.
2. Sweep every joint through its **full physical range of motion**.
3. Press `Enter` to save the calibration profile 

---

## Phase 6: End-to-End Teleoperation Test [Done]

Ensure both arms are powered on, connected via USB-C, and unobstructed. Use the exact same `--robot.id` and `--teleop.id` names you used during calibration:

```bash
lerobot-teleoperate   --robot.type=so101_follower   --robot.port=/dev/ttyACM0   --robot.id=my_follower_arm   --teleop.type=so101_leader   --teleop.port=/dev/ttyACM1   --teleop.id=my_leader_arm
```

### Verification Checklist
- [ ] **Torque engages:** The Follower arm gently holds its position once the script connects.
- [ ] **Real-time mirroring:** Moving the Leader arm smoothly moves the Follower arm to match every joint angle and gripper opening.
- [ ] **Safe shutdown:** Rest the Follower arm in a safe, supported position, then press `Ctrl + C` in the terminal to stop the script and release motor torque.

---

## Quick Troubleshooting Reference

| Issue | Fix |
| :--- | :--- |
| `Permission denied: '/dev/ttyACM0'` | Run `sudo chmod 666 /dev/ttyACM*` for a temporary fix, or verify `groups` includes `dialout` and reboot. |
| `conda: command not found` | Close and reopen your terminal, or run `source ~/miniconda3/bin/activate`. |
| Motor does not respond / overload error | Check that the 3-pin servo cables are fully seated and verify you are using the right voltage (5V vs 12V). |
| Follower moves erratically or backwards | re-run **Phase 5** with joints properly centered at the midpoint. |
| Want to redo setup in a new terminal later | Always run `conda activate lerobot` before running any `lerobot-*` commands. |
