# MediaPipe Hand Tracker 

A real-time hand tracking project using MediaPipe and OpenCV that detects hand landmarks, visualizes them, and identifies left/right hands from webcam input.

---

##  Features
- Real-time hand detection using MediaPipe Tasks API
- 21 hand landmark tracking per hand
- Left/Right hand identification
- Live webcam processing
- Smooth real-time visualization with OpenCV

---

##  How It Works

This project uses Google's MediaPipe Hand Landmarker model to detect and track hands in video frames.

Each frame:
1. Captured from webcam
2. Converted to RGB format
3. Passed to MediaPipe model
4. Returns:
   - Hand landmarks (21 points per hand)
   - Handedness (Left / Right)
5. Results are drawn on the frame in real-time

---

## Model File

Make sure you have the model file:

hand_landmarker.task

You can download it from MediaPipe official model assets.

---

## Controls

Press ESC to exit

---

## Output Features

Green dots = hand landmarks

Yellow text = Left / Right hand label

Mirrored camera view for natural interaction
