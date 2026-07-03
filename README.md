# 🧮 Mathematical Computation Through Hand Gestures

> A real-time Computer Vision application that enables users to perform mathematical computations using hand gestures and air writing, providing a touchless and intuitive user experience.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![Django](https://img.shields.io/badge/Django-Framework-darkgreen?logo=django)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📖 Overview

**Mathematical Computation Through Hand Gestures** is an AI-powered computer vision application that allows users to solve mathematical expressions using **hand gestures** and **air writing** without relying on a keyboard or mouse.

The application leverages **OpenCV** for image processing, **MediaPipe** for accurate hand landmark detection, **Tesseract OCR** for recognizing handwritten mathematical expressions, and **Django** as the backend framework. The system captures live webcam input, interprets gestures in real time, evaluates mathematical expressions, and presents the result both visually and through voice feedback.

Designed with accessibility and interactive learning in mind, the project demonstrates how Computer Vision and Artificial Intelligence can be applied to create touchless human-computer interaction systems.

---

## ✨ Key Features

- ✍️ Air-writing mathematical expressions using hand movements
- ✋ Finger gesture-based number and operator recognition
- 🔍 OCR-powered handwritten expression recognition
- 🧮 Automatic mathematical expression evaluation
- 🎥 Real-time webcam processing
- 🔊 Voice output using Text-to-Speech
- ⚡ Fast and responsive gesture recognition
- 🎯 User-friendly and touchless interface

---

## 🏗️ System Workflow

```
Webcam
   │
   ▼
OpenCV Video Processing
   │
   ▼
MediaPipe Hand Detection
   │
   ├──────────► Air Writing Module
   │
   └──────────► Finger Gesture Recognition
                     │
                     ▼
              Tesseract OCR
                     │
                     ▼
          Mathematical Expression
                     │
                     ▼
         Expression Evaluation Engine
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
     Display Result        Voice Output
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|-----------|--------------|
| Programming Language | Python |
| Computer Vision | OpenCV |
| Hand Tracking | MediaPipe |
| OCR | Tesseract OCR |
| Backend | Django |
| Numerical Computing | NumPy |
| Image Processing | Pillow |
| Speech Synthesis | pyttsx3 |
| Vision Utilities | CVZone |

---

## 📂 Project Structure

```
Mathematical-Computation-Through-Hand-Gestures/
│
├── myproject/
├── videoapp/
├── templates/
├── static/
├── media/
├── requirements.txt
├── manage.py
├── README.md
└── LICENSE
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/Athul482/Mathematical-Computation-Through-Hand-Gestures.git
```

### Navigate to the Project

```bash
cd Mathematical-Computation-Through-Hand-Gestures
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python manage.py runserver
```

Open your browser:

```
http://127.0.0.1:8000
```

---

## 🎮 How It Works

### Air Writing Mode

- Draw mathematical expressions in the air using your index finger.
- OCR converts handwritten expressions into digital text.
- The expression is automatically evaluated.
- The result is displayed and spoken aloud.

### Finger Gesture Mode

- Recognize numbers using finger counting.
- Select arithmetic operators through predefined gestures.
- Automatically generate and evaluate expressions in real time.

---

## 🎯 Applications

- Smart Classrooms
- Educational Technology
- Touchless Human-Computer Interaction
- Accessibility Solutions
- Interactive Mathematics Learning
- AI-Based Learning Systems

---

## 🚀 Future Enhancements

- Scientific Calculator
- Algebraic Equation Solver
- Graph Plotting
- Deep Learning-based Gesture Recognition
- Multi-Hand Gesture Support
- Mobile Application
- Cloud Deployment

---

## 👨‍💻 Developers

## Athul V S

B.Tech Computer Science & Engineering

- GitHub: https://github.com/Athul482
- LinkedIn: https://www.linkedin.com/in/athul-vs-837a02264/
  
**My Teammates:
,Aswin Vijayan
,Aswin P Pillai
,Adharsh Joseph.**
---

## 🙏 Acknowledgements

I sincerely thank my project guide, faculty members, and teammates for their continuous guidance, encouragement, and support throughout the development of this project.

---

## 📜 License

This project is developed for educational purpose.

---

⭐ **If you found this project helpful, please consider giving it a Star on GitHub!**
