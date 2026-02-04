# face-recognition-based-attendance-system
Face Recognition Attendance System using Python and OpenCV that detects and recognizes faces in real time using Haar Cascade and LBPH algorithm, and automatically records attendance with date and time in a CSV file. Demonstrates practical application of computer vision and machine learning.

**Features**

Real-time face detection using Haar Cascade Classifier
Face recognition using LBPH (Local Binary Pattern Histogram)
Automatic attendance recording with date and time
Dataset creation and model training
Simple and efficient implementation

**Technologies Used**
Python
OpenCV
NumPy
Pandas
**Project Structure**
Face-Recognition-Attendance-System/
│
├── dataset/                # Stored face images
├── trainer.yml             # Trained model file
├── haarcascade_frontalface_default.xml
├── main.py                 # Main program file
├── README.md               # Project documentation

**How It Works**

Capture multiple face images and store them in the dataset folder.
Train the LBPH face recognizer using the collected dataset.
Save the trained model in trainer.yml.
Detect faces in real-time using a webcam.
Recognize faces and automatically mark attendance in a CSV file with date and time.
