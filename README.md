#  Driver Alert and Warning System

An AI-powered Driver Monitoring System (DMS) developed using Computer Vision and Machine Learning techniques to improve road safety by detecting driver distraction and drowsiness in real time.

---

##  Overview

This project monitors the driver's face through a webcam and detects unsafe behaviors such as:

-  Drowsiness (Eyes Closed)
-  Yawning
-  Phone Usage
-  Smoking
-  Head Pose Distraction

Whenever a dangerous behavior is detected, the system triggers an audible warning and stores the event in a local database for later analysis.

---

##  Features

- Real-time face detection
- Eye Aspect Ratio (EAR) based drowsiness detection
- Mouth Aspect Ratio (MAR) based yawning detection
- Head pose estimation
- Phone usage detection
- Smoking detection
- Audible alarm notification
- Event logging using SQLite
- Graphical User Interface (Tkinter)
- Daily PDF report generation
- Email report support
- GPS/IP location detection

---

##  Technologies

- Python
- OpenCV
- Dlib
- MediaPipe
- NumPy
- SciPy
- SQLite
- Tkinter
- ReportLab
- Pygame

---

##  Project Structure

```
Graduation/
│
├── assets/
│   └── images/
│
├── sound/
│   └── Alert warning.mp3
│
├── distractions.py
├── main.py
├── shape_predictor_68_face_landmarks.dat
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Configuration

Create a file named `config.py` in the project root directory:

```python
TELEGRAM_BOT_TOKEN = "YOUR_BOT_TOKEN"
TELEGRAM_CHAT_ID = "YOUR_CHAT_ID"
```

Replace the placeholder values with your own Telegram Bot Token and Chat ID.

##  Installation

Clone the repository

```bash
git clone https://github.com/nidalsaleh081123/Driver-Alert-System.git
cd Driver-Alert-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the project

```bash
python main.py
```

---

## 📋 Detection Methods

| Detection | Technique |
|------------|-----------|
| Drowsiness | Eye Aspect Ratio (EAR) |
| Yawning | Mouth Aspect Ratio (MAR) |
| Head Distraction | Facial Landmark Head Pose |
| Phone Usage | Computer Vision Detection |
| Smoking | Computer Vision Detection |

---

##  System Workflow

1. Capture webcam frames.
2. Detect driver's face.
3. Extract facial landmarks.
4. Analyze eye, mouth, and head movement.
5. Detect distraction events.
6. Trigger warning alarm.
7. Save event into SQLite database.
8. Display results in GUI.
9. Generate reports.

---

##  Screenshots

Screenshots are available in:

```
assets/images/
```

Example screenshots include:

- Driver Monitoring
- Eye Detection
- Yawning Detection
- Phone Detection
- Smoking Detection
- Dashboard
- Reports

---

##  Requirements

Install all required packages using:

```bash
pip install -r requirements.txt
```

---

##  Dataset

This project uses:

- Dlib 68 Facial Landmark Predictor
- Webcam video stream
- Computer Vision algorithms

---

##  Future Improvements

- YOLOv11 object detection
- Mobile application integration
- Cloud database
- Real-time GPS tracking
- Deep Learning facial analysis
- Multi-camera support

---

##  Author

**Nidal Saleh**

Artificial Intelligence Developer


 **LinkedIn**

https://www.linkedin.com/in/nidalsaleh081123

 **GitHub**

https://github.com/nidalsaleh081123
---

---

##  License

This project is intended for educational and research purposes.