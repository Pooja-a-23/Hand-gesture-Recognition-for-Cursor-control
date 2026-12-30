# Hand Gesture Recognition for Cursor Control 🖐️

## 📌 Overview

Hand Gesture Recognition for Cursor Control is a Python-based computer vision project that allows users to control their computer mouse using real-time hand gestures.

The system uses **MediaPipe Hands** to detect and track 21 hand landmarks through a webcam. Using the coordinates of these landmarks, the application calculates finger angles and distances to recognize specific gestures and translate them into mouse operations.

The project enables touchless computer interaction, including cursor movement, left-click, right-click, double-click, and screenshot capture. It also works in remote desktop environments using AnyDesk.

## 🎯 Objectives

- Develop a touchless computer interaction system using hand gestures.
- Detect and track hand landmarks in real time.
- Recognize hand gestures using landmark angles and distances.
- Translate recognized gestures into mouse operations.
- Enable gesture-based interaction in remote desktop environments.

## ✨ Features

| Feature | Description |
|---|---|
| Hand Detection | Detects and tracks hand landmarks using MediaPipe. |
| Cursor Movement | Moves the mouse cursor based on index finger position. |
| Left Click | Performs a left mouse click using a predefined gesture. |
| Right Click | Performs a right mouse click using a predefined gesture. |
| Double Click | Executes a double-click operation through a hand gesture. |
| Screenshot Capture | Captures and saves a screenshot using a predefined gesture. |
| AnyDesk Compatibility | Supports gesture-based cursor control during remote desktop sessions. |

## 🖐️ Gesture Recognition

The application identifies gestures by analyzing the angles between finger joints and the distance between selected hand landmarks.

The following operations are supported:

1. **Cursor Movement:** Uses the index finger tip coordinates to move the mouse pointer.
2. **Left Click:** Recognizes a gesture where the index finger is bent and the middle finger is extended.
3. **Right Click:** Recognizes a gesture where the index finger is extended and the middle finger is bent.
4. **Double Click:** Recognizes a gesture where both the index and middle fingers are bent.
5. **Screenshot Capture:** Uses a gesture where both fingers are bent and the thumb is close to the index finger.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Python | Core programming language |
| OpenCV | Webcam access, image processing and visualization |
| MediaPipe | Real-time hand detection and landmark tracking |
| NumPy | Mathematical calculations for angles and distances |
| PyAutoGUI | Cursor movement, double-click and screenshot capture |
| Pynput | Mouse left-click and right-click operations |

## ⚙️ Working Methodology

The project works through the following pipeline:

**1. Webcam Input**

OpenCV accesses the webcam and captures live video frames.

**2. Hand Detection**

MediaPipe Hands processes the frames and detects a single hand with 21 landmarks.

**3. Landmark Extraction**

The coordinates of the detected hand landmarks are extracted for gesture analysis.

**4. Angle and Distance Calculation**

The utility module calculates:
- Angles between three selected hand landmarks using NumPy.
- Euclidean distance between two selected landmarks.
- Normalized distance values using NumPy interpolation.

**5. Gesture Recognition**

The application evaluates the calculated angles and distances against predefined threshold conditions to identify the intended gesture.

**6. Mouse Control**

Recognized gestures are converted into corresponding mouse operations using PyAutoGUI and Pynput.

**7. Real-Time Visualization**

OpenCV displays the webcam feed with detected hand landmarks and visual feedback for recognized mouse actions.

## 📂 Project Structure

```text
Hand-gesture-Recognition-for-Cursor-control/
│
├── hand_gesture.py
│   └── Main application for hand detection,
│       gesture recognition and cursor control.
│
├── util.py
│   └── Utility functions for calculating
│       hand landmark angles and distances.
│
├── requirements.txt
│   └── Required Python dependencies.
│
└── README.md
    └── Project documentation.
```

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Pooja-a-23/Hand-gesture-Recognition-for-Cursor-control.git
```

### 2. Navigate to the Project Directory

```bash
cd Hand-gesture-Recognition-for-Cursor-control
```

### 3. Install Dependencies

```bash
pip install opencv-python mediapipe numpy pyautogui pynput
```

Alternatively, install dependencies using:

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python hand_gesture.py
```

### 5. Exit the Application

Press **Q** to stop the application and close the webcam window.

## 📋 Requirements

- Python
- Webcam
- Internet connection for initial dependency installation
- Supported Python environment with the required libraries installed

## 🔮 Future Enhancements

- Introduce additional hand gestures for advanced mouse operations.
- Implement gesture-based scrolling.
- Improve cursor movement smoothness and responsiveness.
- Add customizable gesture mappings.
- Improve recognition robustness under varying lighting conditions.
- Extend functionality for accessibility-focused applications.

## 👩‍💻 Author

**Pooja A**

GitHub: [Pooja-a-23](https://github.com/Pooja-a-23)

---

⭐ If you find this project interesting, feel free to explore the repository!
