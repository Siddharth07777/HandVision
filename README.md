HandVision - Real-Time Hand Gesture & Vision AI System
Python
CV
DL
Status

Control your computer with your hands — Real-time hand tracking, gesture recognition, and sign language detection using Computer Vision.

📌 About The Project
HandVision is a real-time Computer Vision system that sees and understands human hands. Using just your webcam, it detects 21 hand landmarks, counts fingers, recognizes gestures, and translates sign language — no sensors or gloves needed.

I built this to explore Human-Computer Interaction — how we can control devices without touching them. It's useful for virtual mouse control, presentation control, volume/brightness control, and assistive tech for sign language.

✨ Features
✋ Real-Time Hand Tracking - Detects 21 landmarks per hand at 30+ FPS using MediaPipe Hands
🤘 Gesture Recognition - Recognizes 7+ gestures: Open Palm, Fist, Peace, Thumbs Up, Thumbs Down, OK, Point
🔢 Finger Counting - Counts fingers from 0 to 5 accurately
🤟 Sign Language Detection - Translates ASL alphabets (A-Z) using CNN
🖱️ Virtual Control - Use gestures to control volume, brightness, mouse cursor, and slide navigation
📦 Works Offline - No internet needed after setup, runs on CPU
🎥 Web App - Live webcam feed with overlay visualization
🧠 How It Works
Webcam Input: OpenCV captures live video frame
Hand Detection: MediaPipe Hands detects hand(s) and extracts 21 keypoints (x,y,z)
Feature Engineering: Calculates angles, distances between fingers, palm orientation
Gesture Classifier:
Rule-based logic for basic gestures (finger count)
CNN model for complex gestures & ASL alphabets
Action Mapping: Maps gesture → action (e.g., Fist → Click, Peace → Volume Up)
Overlay: Draws landmarks and gesture name on video in real-time
Webcam → OpenCV → MediaPipe Hands (21 Landmarks) → Feature Extraction → CNN / Rule-Based Classifier → Gesture Label → Control Action
🛠️ Tech Stack
Language: Python 3.8+
Computer Vision: OpenCV, MediaPipe Hands
Deep Learning: TensorFlow / Keras, CNN for ASL classification
Math: NumPy, Geometry for angle calculation
UI: Streamlit / Flask + HTML5 Canvas
Dataset: Custom gesture dataset + ASL Alphabet dataset (Kaggle)
🗂️ Project Structure
HadVision/
├── src/
│   ├── hand_tracker.py       # MediaPipe hand detection wrapper
│   ├── gesture_classifier.py # Rule-based + CNN logic
│   ├── finger_counter.py     # Counts fingers
│   └── virtual_control.py    # Volume / Mouse control
├── models/
│   ├── asl_model.h5          # Trained ASL alphabet CNN
│   └── gesture_model.pkl
├── notebooks/
│   └── handvision_experiments.ipynb
├── app.py                    # Main Streamlit / Flask app
├── utils.py
├── requirements.txt
└── README.md
🚀 Installation & Run
1. Clone the repo

bash
git clone https://github.com/Siddharth07777/HandVision.git
cd HadVision
2. Install dependencies

bash
pip install -r requirements.txt
# requirements: opencv-python, mediapipe, tensorflow, numpy, streamlit
3. Run the app

bash
# For Streamlit UI
streamlit run app.py

# Or for simple OpenCV window
python src/hand_tracker.py
Your webcam will open and show hand landmarks + gesture name live.

4. Try Virtual Controls

bash
python src/virtual_control.py --mode volume
# Modes: volume, brightness, mouse, presentation
🎮 Gesture to Action Map
Gesture	Fingers	Action
Open Palm	5	Play / Pause
Fist	0	Click / Select
Peace ✌️	2	Volume Up
Thumbs Up 👍	1 (thumb)	Volume Down / Like
Point ☝️	1 (index)	Move Cursor
OK 👌	Circle	Take Screenshot
You can customize in gesture_classifier.py

📊 Model Performance
Hand Detection: ~98% accuracy (MediaPipe)
Finger Counting: ~95% accuracy
ASL Alphabet (A-Z): ~92% accuracy (CNN on 24k images)
FPS: 25-30 FPS on Intel i5 CPU, no GPU needed
🔮 Future Improvements
 Add two-hand gesture support (zoom in/out)
 Train on ISL (Indian Sign Language) dataset
 Add face + hand combined emotion detection
 Convert to Android app using TensorFlow Lite
 Add voice feedback for visually impaired users
 Deploy on HuggingFace Spaces
👨‍💻 Author
Siddharth07777

GitHub: @Siddharth07777
Project: HandVision - Hand Vision AI System
🙏 Acknowledgement
Google MediaPipe Hands for landmark detection
OpenCV community
ASL Alphabet Dataset (Kaggle)
⭐ If you like HandVision, give it a star!

