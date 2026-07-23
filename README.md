# Volume_Control 🎚️✋

Control your system's audio volume using hand gestures — no mouse, no keyboard, just your webcam and your fingers.

This project uses **MediaPipe** for real-time hand tracking and **Pycaw** to interface with the Windows Core Audio API. The distance between your thumb tip and index finger tip is mapped to the system volume, so pinching your fingers together lowers the volume and spreading them apart raises it.

---

## Features

- Real-time hand detection and landmark tracking via webcam
- Tracks the distance between the thumb tip (landmark 4) and index fingertip (landmark 8) in 3D space (x, y, and depth)
- Maps hand distance to system volume using `numpy.interp`
- Smooths volume changes with exponential moving average (EMA) to avoid jittery/abrupt volume jumps
- Visual feedback: draws hand landmarks, a line between thumb and index finger, and a circle that turns green when fingers are pinched together
- Live FPS counter overlay

---

## Project Structure

```
Volume_Control/
│
├── HTModule.py          # Reusable hand detection module (built on MediaPipe)
├── volumetracking.py     # Main script — captures webcam feed, detects gestures, controls volume
└── README.md
```

### `HTModule.py`
A reusable hand-tracking module built as a wrapper class (`handDetector`) around MediaPipe's Hands solution. It exposes:
- `findHands(img, draw=True)` — detects hands in a frame and optionally draws landmarks/connections
- `findPosition(img, handNo=0, draw=True)` — returns a list of landmark positions `[id, x, y, z]` for a given detected hand

### `volumetracking.py`
The main driver script that:
1. Captures webcam frames
2. Uses `handDetector` to locate the thumb tip and index fingertip
3. Computes the 3D Euclidean distance between them
4. Normalizes and maps that distance to the system's volume range (via Pycaw)
5. Applies smoothing before setting the system volume
6. Displays the live camera feed with visual overlays

---

## Requirements

- Python 3.8+
- Windows OS (Pycaw relies on the Windows Core Audio API)
- A working webcam

### Dependencies

```
opencv-python
mediapipe
numpy
comtypes
pycaw
```

Install them with:

```bash
pip install opencv-python mediapipe numpy comtypes pycaw
```

---

## How to Run

1. Clone/download this repository
2. Install the dependencies listed above
3. Run the main script:

```bash
python volumetracking.py
```

4. Point your webcam at your hand
5. Pinch your thumb and index finger together to lower the volume, spread them apart to raise it
6. Press `q` to quit

---

## How It Works (Under the Hood)

- **Hand Landmark Detection:** MediaPipe detects 21 hand landmarks per hand. Landmark `4` is the thumb tip and landmark `8` is the index fingertip.
- **Distance Calculation:** The 3D distance between these two points (with depth scaled by a factor of 500 to make it comparable to pixel distances) determines the "pinch" gesture strength.
- **Normalization:** The raw distance is clipped and normalized between a `min_dist` and `max_dist` threshold to get a value between 0 and 1.
- **Volume Mapping:** This normalized value is mapped to the system's volume range (in dB) using Pycaw, then converted to a scalar (0–1) and applied via `SetMasterVolumeLevelScalar`.
- **Smoothing:** An exponential moving average (`alpha = 0.7`) blends the new target volume with the previous volume to prevent sudden, jarring volume changes.

---

## Future Improvements

- Add support for other gestures (mute/unmute, play/pause)
- Cross-platform audio control (currently Windows-only via Pycaw)
- On-screen volume bar/percentage indicator
- Gesture-based brightness control as an extension

---

## Acknowledgements

- [MediaPipe](https://google.github.io/mediapipe/) for hand tracking
- [Pycaw](https://github.com/AndreMiras/pycaw) for Windows audio control
