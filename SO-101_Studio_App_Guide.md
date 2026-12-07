# Guide on how to use the App

## Home Page
![HomePage](/assets/0_Home.jpeg)

This page gives an overview of what has been done and links to the other pages

---
## Connecting the LeRobot Arms
![Connect the Arms](/assets/1_Connect.jpeg)

**Find which port:** Used to detect which port belongs to the leader/follower arm to select for connection

**Calibrate Leader/Follower:** Used to calibrate the arms to their minimum and maximum range of motion (If calibration file/recalibration is required)

**Try Teleoperation:** Used to test if leader arm can control follower arm


---

## Check/Setup Cameras

![Cameras](/assets/2_Cams.jpeg)

**Test cameras:** Checks if cameras are connected

**Live Preview:** Displays the camera views


---

## Record Episodes

![Record](/assets/3_Record.jpeg)

**Dataset:** Dataset name

**Task:** Task name

**How many this time:** Number of additional episodes that you want to record

**Max length of one demo (s)** Length of episode

**Time to reset betwen demos:** Time given to reset the environment

**<u>While Recording</u>**
<br>
**Left Arrow:** Re-record episode
<br>
**Right Arrow:** Next

---

## Review Data

![Review](/assets/4_Review.jpeg)

**Datasets:** A list of datasets that can be selected which has been recorded

**Demonstration Number:** Selected Episode Number

**Watch it:** Replays the selected episode in the 'live view' window

**Replay it on the Arm:** Replays the actions of the follower arm from the selected episode

---

## Train Model

![Train](/assets/5_Train.jpeg)

**Learn from:** Dataset name to be trained

**How Long:** Training length of the model (The longer the better the model will be)

**Episode length??** Duration of recording time for episode (can be cut short by using next button)

**Time between episodes:** Time to reset the environment


## Test/Deploy Model

![Test](/assets/6_Test.jpeg)

**Model:** Select model to deploy

**Saved version:** Version of model to deploy

**Task:** Model's task name

**Quick Try:** One run of the model for set duration

**Recorded Test:** Runs for a number of attempts which can be viewed at a later time

---





