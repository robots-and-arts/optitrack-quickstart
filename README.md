# OptiTrack – Quick Start Guide (Dance Studio)

![OptiTrack Motion Capture](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTEubCkl_6_7z7zCbeFsCF4c7QaEJ59nkpqVQ&s)

**Author:** Aarya Sumuk  
**Last Updated:** January 2026  

This repository provides a **quick-start guide** for students using the **OptiTrack motion capture system** in the dance studio.  
It is intended to help first-time users **set up the system, open the correct project, and run the demo** with minimal confusion.

---

## Official Documentation & Tutorials (Recommended)

Before operating the system, users are **strongly encouraged** to review the official OptiTrack and SRC documentation below.

### OptiTrack (Official)

- **Motive Quick Start & Tutorial Videos**
Comprehensive walkthroughs covering Motive UI, calibration, skeleton setup, and streaming.
👉 https://docs.optitrack.com/quick-start-guides/quick-start-guide-tutorial-videos

### Stanford Robotics Center (SRC)

- **SRC OptiTrack Onboarding & Policies**
👉 https://github.com/robots-and-arts/optitrack-onboarding

These resources cover:
- Studio access policies and user authorization
- System configuration and licensing (Motive Unlimited – Dance Studio)
- Network and streaming setup (NatNet, ROS2, VRPN)
- Calibration and data management best practices


---

## What This Guide Covers

- Studio startup & system checks
- Running the OptiTrack humanoid demo
- Streaming MoCap data
- Safe shutdown procedure

---

## Studio Startup (Required)

### 1. Open TinyPilot for All Rooms

Open the remote interfaces to ensure no other spaces are streaming:

- Dance Studio: https://SRC-KVM-Dance.stanford.edu  
- Kitchen: https://SRC-KVM-Kitchen.stanford.edu  
- Field Bay: https://SRC-KVM-Fieldbay.stanford.edu  

(Log in using SRC-provided credentials.)

---

### 2. Disable Streaming in Other Rooms (Critical)

For **Kitchen** and **Field Bay**:

1. Open **Motive**
2. Locate the **Streaming icon** (bottom-left)
3. Ensure **Streaming is DISABLED**

> Only the **Dance Studio** may stream at a time.

---

### 3. Studio Safety Check

- Studio floor is clear
- Cameras have not been moved
- Marker suits are available

Do **not** recalibrate or move cameras.

---

## Humanoid Marker Suit (41 Markers)

Wear **all components**:
- Jacket
- Pants
- Shoes
- Headpiece

Ensure all markers are visible and securely attached.

---

## Launch Motive (Dance Studio)

1. Open **Motive** via TinyPilot
2. **Devices panel (right):**
   - Shift + Click all cameras
   - Click **Enable** (blue lights on)

---

## Skeleton Setup

### Option A: Use Existing Skeleton (Recommended)
- Assets panel (on the right side) → select a skeleton  
  Example: `Skeleton_002`

### Option B: Create New Skeleton
- Build panel (on the left side) → ensure markers are detected → **Create**

Confirm skeleton follows performer motion.

---

## Enable Streaming (Dance Studio Only)

1. Streaming icon (bottom-left) → enable streaming
2. Confirm IP: **172.24.68.67**

---

## Streaming MoCap Data

### Start Redis

```bash
redis-server
```
Leave this running.

### Start NatNet Sample Client

```bash
cd ~/external/NatNet_SDK_4.1_ubuntu/samples/SampleClient/build
export LD_LIBRARY_PATH=~/external/NatNet_SDK_4.1_ubuntu/lib/
./SampleClient
```
Press `1`

Confirm stream from `172.24.68.67`

## Run OpenSai Demo

```bash
cd ~/OpenSai/projects/optitrack_dance_demo/bin/optitrack
```

Run in separate terminals:

```bash
./simviz_2dancers
```
```bash
./toro_controller --name Hannah
```

### Humanoid Motion Mapping

The humanoid simulation mirrors the movement of the performer wearing the OptiTrack suit in real time.

```bash
cd ~/OpenSai/projects/optitrack_dance_demo/optitrack
sudo python3 delayed_keyboard_inputs.py
```
### Performer Ready Position

- Stand in the **center of the studio**
- Face the **transparent outer wall**
- Arms out, **palms facing down**

---
## Shutdown (Required)

### Stop All Processes

- Press `Ctrl + C` in all running terminals


### Disable Streaming & Cameras

1. **Settings → Streaming → Disable**
2. **Devices panel**:
   - Shift + Click all cameras
   - Click **Disable**
3. Confirm **no blue camera lights** are visible


### Final Steps

- Close **Motive**
- Return **marker suits and accessories**

---

## Important Notes

- Never stream from **multiple MoCap rooms**
- Do not recalibrate or change **network settings**
- Always disable streaming **after use**
- Report issues to **SRC staff**
