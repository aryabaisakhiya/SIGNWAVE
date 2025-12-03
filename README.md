🌐 Bidirectional Sign Language Translation System
✋🤟 Real-time Speech ↔ Sign Language Translation Using AI, Deep Learning & Computer Vision
📌 Overview

The Bidirectional Sign Language Translation System is an AI-powered application that enables seamless real-time communication between hearing individuals and deaf/mute users.
The system supports Speech-to-Sign and Sign-to-Speech translation using:

🎥 Real-time hand gesture detection (MediaPipe / OpenCV)

🧠 Deep learning–based gesture classification

🎤 Speech recognition (ASR)

🗣 Natural speech generation (TTS)

🧍‍♂️ 3D Avatar-based sign animation

The goal is to break communication barriers and create an inclusive environment for all users.

🚀 Features
🔄 Bidirectional Translation

Speech → Text → Sign Animation

Sign Gesture → Text → Speech Output

🖐 Sign-to-Speech Module

Detects hand landmarks using MediaPipe

Recognizes gestures via classification models

Converts recognized gesture → text → synthesized speech

🗣 Speech-to-Sign Module

Converts speech into text (ASR)

Displays sign language animation via avatar movement

Supports fingerspelling for unknown words

🎬 3D Avatar Animation

Generates sign animations using skeletal mapping

Smooth interpolation for natural signing

📷 Real-Time Camera Input

Live hand tracking through webcam

Low latency and optimized inference

🛠 Fully Built With

Python

Streamlit

MediaPipe

OpenCV

TensorFlow / PyTorch

pyttsx3 / gTTS

NumPy, Pandas

📁 Project Structure
📦 Bidirectional-Sign-Language-Translator
├── app.py                     # Main Streamlit App
├── sign_to_speech.py          # Gesture recognition → text → speech
├── speech_to_sign.py          # Speech → text → avatar animation
├── models/                    # Saved ML models
│   ├── gesture_model.h5
│   ├── label_map.json
├── animations/                # Avatar keyframes, skeletal configs
├── utils/
│   ├── mediapipe_utils.py
│   ├── preprocessing.py
│   ├── text_processing.py
│   └── speech_engine.py
├── requirements.txt
└── README.md

🖥️ System Architecture
Speech Input  →  ASR Model  →  Text Processing  →  Sign Animation  →  Avatar

Camera Feed → Hand Tracking → Gesture Classification → Text → Speech Synthesis

📸 Screenshots

Add images like:

![Home Page](images/home.png)
![Speech to Sign](images/speech_to_sign.png)
![Sign to Speech](images/sign_to_speech.png)

🧪 Model Details
✋ Gesture Recognition Model

Uses MediaPipe 21-point hand landmarks

Trained on custom gesture dataset

Extracts:

Handshape

Orientation

Position

Movement

🗣 Speech Recognition

Google Speech Recognition API / Whisper / Vosk

Converts voice commands into text in real-time.

🧍 Avatar Animation Engine

Skeleton-based animation

Keyframe interpolation

Fingerspelling fallback

⚙️ Installation
1️⃣ Clone the Repository
git clone https://github.com/yourusername/Bidirectional-Sign-Language-Translator.git
cd Bidirectional-Sign-Language-Translator

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run the Application
streamlit run app.py

📊 Requirements

Python 3.8+

Webcam

GPU recommended for gesture model training

🧪 Test Cases
Test Case	Module	Description	Status
TC01	Sign → Speech	Start Camera	✔ Pass
TC02	Sign → Speech	Detect Gesture & Output Speech	✔ Pass
TC03	Speech → Sign	Convert Spoken Input to Sign	✔ Pass
TC04	Bidirectional	Switch Between Modes	✔ Pass
📚 Literature Survey Link

Include link to PDF or docs folder:

/docs/literature_survey.pdf

🛡 Limitations

Accuracy may reduce under low lighting

Background clutter may affect gesture detection

Real-time avatar rendering requires moderate system resources

🔮 Future Enhancements

Support for full-sentence sign generation

Full-body sign language animation

Multi-language sign support (ASL, BSL, ISL, etc.)

Offline speech recognition & gesture inference

Mobile app version

🤝 Contribution

Contributions are welcome!

Fork the repo

Create your feature branch

Submit a pull request

📞 Contact

Author: Arya Baisakhiya
Email: aryabaisakhiya@gmail.com

