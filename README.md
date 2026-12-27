# ✋ Hand Tracking Arcade

## Real-Time Webcam Gesture Game

A browser-based **computer vision mini-game** powered by **TensorFlow.js** that turns your webcam into a touchless game controller.

The project demonstrates the complete pipeline of a client-side machine learning web application — from live webcam video capture and real-time hand landmark detection in the browser, to gesture coordinate mapping, collision physics, and interactive game loop rendering with zero backend server required.

This project focuses on applying practical frontend AI and interactive web development concepts, including:

- Real-time computer vision in the browser
- Pre-trained machine learning model inference (TensorFlow.js)
- Webcam stream capture via WebRTC / MediaDevices API
- Hand landmark & keypoint coordinate tracking
- HTML5 Canvas rendering & animation loops
- Gesture-to-input mapping & collision detection
- Client-side state management & scoring logic
- Zero-latency local processing (privacy-friendly)


---

# 🎯 Project Overview

Traditional web games rely on keyboards, mice, or touchscreens. The **Hand Tracking Arcade** explores how modern browser-based machine learning can transform everyday webcams into intuitive, hands-free game controllers.

Built as part of a **Codédex** project, this game tracks your hand movements in real time directly inside the browser and translates them into responsive on-screen gameplay.

The system supports:

✅ Live webcam video feed integration  
✅ Real-time hand & finger landmark detection  
✅ Smooth cursor / object control via hand tracking  
✅ Interactive gameplay loop & collision detection  
✅ Score tracking & game-over states  
✅ Fully client-side TensorFlow.js inference (no server upload)  
✅ Instant run in any modern web browser  


Instead of building a heavy desktop application or sending video frames to an external backend, this project focuses on running lightweight, real-time ML inference directly on the client device.


---

# 🏛️ System Architecture

The application runs entirely on the client side, processing webcam frames locally through TensorFlow.js before updating the game canvas.

```
Webcam Video Stream
│
▼
TensorFlow.js
(Hand Tracking Model)
│
▼
Hand Landmark Coordinates
(X, Y Keypoints)
│
▼
Game Logic & Physics
(Collision & Scoring)
│
▼
HTML5 Canvas / DOM
(Live Render Loop)
```

---

# 🎮 Gameplay & Controls

Players interact with the game using natural hand movements in front of their webcam.

## Start

Grant camera permission and position your hand clearly within the webcam frame.

## Track

TensorFlow.js continuously detects key hand landmarks (such as your palm center or index fingertip) in real time.

## Play

Move your hand to steer, catch, dodge, or interact with on-screen targets across the game area.

## Score

Track your progress live as the game updates points, timers, or difficulty dynamically.


Key data tracked per frame:

- Hand Detection Confidence
- Normalized Keypoint Coordinates (`x`, `y`)
- Player Hitbox Position
- Game Score & Active State


---

# 🧠 Machine Learning Pipeline

The project integrates TensorFlow.js to perform fast, frame-by-frame inference directly inside the browser:

```
Video Frame Capture
│
▼
Pre-trained Hand Model
│
▼
Extract Keypoints (x, y)
│
▼
Map to Canvas Dimensions
│
▼
Update Player Position
```
## Tracking Layer

Responsible for:

- Capturing frames from the user's webcam stream
- Running asynchronous hand prediction on each frame
- Mirroring & scaling coordinates to match the game screen
- Passing clean position data to the game loop


---

# 🛠️ Tech Stack

- **HTML5 & CSS3** — Layout, UI overlay, and Canvas rendering
- **JavaScript (ES6+)** — Game loop, collision logic, and webcam handling
- **TensorFlow.js** — Client-side machine learning and hand tracking inference


---

# 👩‍💻 Author

**Ainaa Arissa**

Computer Science Undergraduate

Interested in:

- Computer Vision & Deep Learning
- Software Engineering
- Interactive Web Applications
- Machine Learning Deployment
- Backend Development
