# Safe-steps
Safe steps is a machine learning based blind navigation system 
To run this install ngrok application and run trail.py, using authentication token run ngrok flask server 

# 🚶‍♂️ Safe Steps: AI-Powered Navigation Assistant

**Safe Steps** is an assistive technology project designed to empower visually impaired individuals by providing real-time audio descriptions of their surroundings. Using Computer Vision, the system detects objects and calculates their distance, announcing them directly to a smartphone.

---

## 🌟 Features
* **Real-time Object Detection:** Identifies obstacles like people, cars, chairs, and doors.
* **Distance Estimation:** Provides spatial awareness by calculating how far away an object is.
* **Voice Announcements:** Uses Text-to-Speech (TTS) to call out detected objects.
* **Mobile-Ready:** Hosted locally and tunneled via **ngrok**, allowing any smartphone to act as the interface.

---

## 🚀 How It Works
1.  **Vision Engine:** A Python backend (using OpenCV/TensorFlow/PyTorch) processes the video stream.
2.  **Processing:** The system identifies objects and estimates distance based on bounding box dimensions.
3.  **Communication:** A Flask/FastAPI server sends this data to a web interface.
4.  **The Bridge:** **ngrok** creates a secure URL, allowing your phone to access the local AI processing power of your computer.

---

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **AI Framework:** OpenCV / YOLO (or your specific model)
* **Web Server:** Flask / FastAPI
* **Tunneling:** ngrok
* **Frontend:** HTML5, JavaScript (Web Speech API)

---

## 📦 Installation & Setup

### 1. Clone the repository
```bash
git clone [https://github.com/your-username/safe-steps.git](https://github.com/your-username/safe-steps.git)
cd safe-steps