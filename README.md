# 🧠 NeuroTask v2 — Multi AI Desktop System

## 📌 Project Overview

NeuroTask is a Python-based AI desktop application that combines multiple artificial intelligence modules into a single interactive system.

The project includes:

* 🎤 Voice Search Assistant
* 🖐 Hand Gesture Recognition
* 😊 Face Emotion Detection

The application uses Computer Vision, Speech Recognition, Artificial Intelligence, and Machine Learning libraries to provide real-time interaction using webcam and microphone.

---

# 🚀 Features

## 🎤 Voice Search Module

* Voice-controlled web searching
* Continuous listening mode
* Speech-to-text conversion
* Opens browser automatically
* Uses Google Speech Recognition API

### Example Commands

* “Search Python tutorials”
* “Google AI projects”
* “Find weather updates”

---

## 🖐 Gesture Recognition Module

* Real-time hand tracking using MediaPipe
* Detects multiple hand gestures
* Webcam-based interaction
* Runs fully offline after installation

### Supported Gestures

| Gesture             | Output    |
| ------------------- | --------- |
| ✊ Closed Fist       | Fist      |
| 🖐 All Fingers Open | Open Palm |
| 👍 Thumb Only       | Thumbs Up |
| ✌ Index + Middle    | Peace     |
| ☝ Index Only        | Pointing  |
| 🤘 Index + Pinky    | Rock On   |
| 🤙 Thumb + Pinky    | Call Me   |

---

## 😊 Emotion Recognition Module

* Detects facial emotions in real-time
* Uses DeepFace and OpenCV
* Displays confidence percentages
* Detects emotions like:

  * Happy
  * Sad
  * Angry
  * Neutral
  * Fear
  * Surprise
  * Disgust

---

# 🏗 Technology Stack

## Programming Language

* Python 3.10+

## Libraries Used

| Library               | Purpose                             |
| --------------------- | ----------------------------------- |
| OpenCV                | Camera and image processing         |
| MediaPipe             | Hand tracking and gesture detection |
| DeepFace              | Emotion detection                   |
| SpeechRecognition     | Voice recognition                   |
| PyAudio               | Microphone input                    |
| TensorFlow / tf-keras | AI model support                    |
| Webbrowser            | Open searches automatically         |
| Tkinter               | GUI interface                       |

---

# 📂 Project Structure

```text
NeuroTask2/
│
├── main.py
├── requirements.txt
├── README.md
│
└── modules/
    ├── gesture_recognizer.py
    ├── emotion_recognizer.py
    ├── voice_search.py
    ├── voice_search_continuous.py
    └── __init__.py
```

---

# ⚙️ Installation Guide

## Step 1 — Install Python

Install Python 3.10 or above.

Official Website:
[https://www.python.org/downloads/](https://www.python.org/downloads/)

⚠ During installation enable:

* ✅ Add Python to PATH

---

## Step 2 — Create Virtual Environment

```bash
python -m venv venv
```

---

## Step 3 — Activate Virtual Environment

### Windows

```bash
venv\Scripts\activate
```

---

## Step 4 — Upgrade Pip

```bash
python -m pip install --upgrade pip
```

---

## Step 5 — Install Requirements

```bash
pip install -r requirements.txt
```

If PyAudio gives an error on Windows:

```bash
pip install pipwin
pipwin install pyaudio
```

---

# ▶️ Run the Project

```bash
python main.py
```

---

# 🧩 Individual Module Execution

## Run Gesture Recognizer

```bash
python modules/gesture_recognizer.py
```

## Run Emotion Detector

```bash
python modules/emotion_recognizer.py
```

## Run Voice Search

```bash
python modules/voice_search.py
```

## Run Continuous Voice Search

```bash
python modules/voice_search_continuous.py
```

---

# 🖥 System Requirements

## Hardware

* Webcam
* Microphone
* Minimum 4GB RAM

## Software

* Windows 10/11
* Python 3.10+
* VS Code Recommended

---

# 🔄 Working of the Project

## Step 1 — User Launches Application

The main dashboard opens and allows the user to select different AI modules.

## Step 2 — Input Collection

* Webcam captures video
* Microphone captures voice

## Step 3 — AI Processing

* MediaPipe tracks hand landmarks
* DeepFace analyzes facial emotions
* SpeechRecognition converts speech to text

## Step 4 — Output Display

The detected gesture, emotion, or search result is shown on screen.

---

# 📸 AI Concepts Used

## Computer Vision

Used for:

* Hand tracking
* Face detection
* Emotion analysis

## Speech Recognition

Converts human speech into text commands.

## Machine Learning

Pre-trained AI models are used for:

* Emotion classification
* Gesture landmark detection

---

# 🛠 Troubleshooting

| Problem                     | Solution                                                     |
| --------------------------- | ------------------------------------------------------------ |
| Camera not opening          | Close Zoom, Teams, or other apps using camera                |
| Microphone not detecting    | Set microphone as default input device                       |
| PyAudio installation failed | Use pipwin installation method                               |
| Slow first launch           | AI models download during first run                          |
| MediaPipe import error      | Install compatible version: `pip install mediapipe==0.10.35` |
| Black camera screen         | Check webcam permissions in Windows settings                 |

---

# 🌟 Future Enhancements

Possible future improvements:

* Voice-controlled desktop assistant
* Face authentication login
* Chatbot integration
* AI task automation
* Jarvis-style assistant features
* Mobile application support
* Cloud AI integration

---

# 👨‍💻 Learning Outcomes

This project helps understand:

* Artificial Intelligence
* Machine Learning
* Computer Vision
* Speech Recognition
* Real-time webcam processing
* Python GUI development
* AI model integration

---

# 📚 Conclusion

NeuroTask demonstrates how multiple AI technologies can be combined into one interactive desktop application. The project provides real-time gesture recognition, emotion detection, and voice interaction using Python and modern AI libraries.

It is useful for learning practical implementation of Artificial Intelligence, Human-Computer Interaction, and Computer Vision.

---

# 📄 License

This project is developed for educational and academic purposes.
