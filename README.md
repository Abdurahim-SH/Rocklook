# 🎸 RockLook — Control Music with Your Head

RockLook is a real-time computer vision project that allows you to control music playback using your head movement.

## 🚀 Features

* 👇 Look DOWN → Play music
* 👆 Look UP → Pause music
* 🎥 Real-time face tracking using webcam
* ⚡ Fast and lightweight system

## 🧠 Technologies Used

* Python
* OpenCV
* MediaPipe
* Pygame

## 🖥️ How It Works

The system detects facial landmarks and calculates the position of your eyes relative to your nose.

If your gaze goes below a certain threshold, the program interprets it as "looking down" and plays music.

## ▶️ Installation

```bash
pip install opencv-python mediapipe pygame
```

## ▶️ Run the Project

```bash
python main.py
```

## 📁 Project Structure

```
rocklook/
│
├── main.py
├── music.mp3
├── README.md
└── requirements.txt
```

## 🌍 Why This Project Matters

This project demonstrates how computer vision can be used to build hands-free control systems, similar to real-world AI applications.

## 👨‍💻 Author

Abduraxim

---

⭐ If you like this project, consider giving it a star!
