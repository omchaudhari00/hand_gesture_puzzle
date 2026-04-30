# 🧩 Live Camera Puzzle — Hand Gesture Game

A real-time interactive puzzle game controlled entirely by **hand gestures** using your webcam. No mouse, no keyboard — just your hands!

Built with Python, OpenCV, and MediaPipe.

---

## 📸 Demo

> Use two hands to select any area of your camera feed, then solve the shuffled puzzle using pinch gestures!

---

## ✨ Features

- 📷 **Live camera feed** as the puzzle image — unique every time
- 🤏 **Pinch gesture** to pick up and swap tiles
- ✌️ **Two-hand selection** to choose the puzzle area
- 🔀 **Auto shuffle animation** after capturing
- ⏱️ **Live timer** that stops when puzzle is solved
- ✅ **Solved detection** with celebration message
- 🌿 **Smooth pointer trail** while dragging

---

## 🗂️ Project Structure

```
camerapuzzel/
├── main.py           # Main game loop and logic
├── hand_tracker.py   # MediaPipe hand detection & gesture recognition
├── puzzle.py         # Puzzle grid creation, tile swapping, solved check
└── requirements.txt  # Dependencies
```

---

## ⚙️ Installation

### Prerequisites
- Python 3.8 – 3.11 (recommended)
- A working webcam

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/camerapuzzel.git
cd camerapuzzel
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> ⚠️ If you get a `mediapipe has no attribute 'solutions'` error, install a compatible version:
> ```bash
> pip install mediapipe==0.10.7
> ```

### 3. Run the game

```bash
python main.py
```

---

## 🎮 How to Play

### Step 1 — Select puzzle area (Camera Mode)
- Hold both hands up in front of the webcam
- Your **two index fingers** act as the corners of a selection box
- A **green rectangle** appears between your fingers
- **Pinch** (touch thumb + index finger) to capture that area as your puzzle

### Step 2 — Solve the puzzle (Puzzle Mode)
- The captured image is cut into a **3×3 grid** and shuffled automatically
- **Pinch** over a tile to select it (highlighted in green)
- **Release** your pinch over another tile to swap them
- The **timer** starts after shuffling completes
- Solve all tiles to see **"SOLVED! 🎉"**

### Controls

| Gesture | Action |
|---------|--------|
| Two index fingers apart | Draw selection box |
| Pinch (thumb + index) | Confirm selection / Grab tile |
| Release pinch | Drop tile / Swap |
| `ESC` key | Quit game |

---

## 📦 Dependencies

| Package | Purpose |
|---------|---------|
| `opencv-python` | Camera feed, image processing, display |
| `mediapipe` | Hand landmark detection |
| `numpy` | Image array manipulation |

Install all with:
```bash
pip install opencv-python mediapipe numpy
```

---

## 🛠️ Troubleshooting

**`AttributeError: module 'mediapipe' has no attribute 'solutions'`**
```bash
pip uninstall mediapipe
pip install mediapipe==0.10.7
```

**Camera not opening**
- Make sure no other app is using your webcam
- Try changing `cv2.VideoCapture(0)` to `cv2.VideoCapture(1)` in `main.py`

**Laggy / slow performance**
- Make sure you have good lighting
- Close other heavy applications
- Lower resolution in `main.py`: change `1280, 720` to `640, 480`

---

## 🧠 How It Works

1. **MediaPipe** detects 21 hand landmarks per hand in real time
2. `hand_tracker.py` calculates pinch distance between thumb tip (landmark 4) and index tip (landmark 8)
3. Two-hand index positions define a bounding box for puzzle area selection
4. `puzzle.py` slices the captured frame into a grid, shuffles tiles, and checks if they match the original order
5. `main.py` ties everything together in a frame-by-frame OpenCV loop

---

## 🚀 Future Ideas

- [ ] 4×4 and 5×5 grid modes
- [ ] High score leaderboard
- [ ] Sound effects on tile swap and solve
- [ ] Custom image upload as puzzle source
- [ ] Difficulty levels (easy / medium / hard shuffle)

---

## 📄 License

MIT License — free to use, modify, and share.

---

## 🙌 Acknowledgements

- [MediaPipe](https://mediapipe.dev/) by Google for hand tracking
- [OpenCV](https://opencv.org/) for camera and image processing
