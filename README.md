# 👁️ Face and Eye Detection using OpenCV

## 📌 Overview

This project implements real-time **face and eye detection** using OpenCV's Haar Cascade Classifiers. It captures video from the webcam and detects faces and eyes in each frame.

---

## 🚀 Features

* Detects **faces** in real-time
* Detects **eyes within detected faces**
* Uses pre-trained Haar Cascade models
* Works with live webcam feed
* Simple and lightweight implementation

---

## 🛠️ Technologies Used

* Python
* OpenCV (cv2)
* NumPy

---

## 📂 Project Structure

```
face-and-eye-detection/
│── face_and_eye_detection.py
│── README.md
```

---

## ⚙️ Installation

1. Clone the repository:

```
git clone https://github.com/your-username/face-and-eye-detection.git
```

2. Navigate to the project folder:

```
cd face-and-eye-detection
```

3. Install dependencies:

```
pip install opencv-python numpy
```

---

## ▶️ How to Run

Run the Python script:

```
python face_and_eye_detection.py
```

* A webcam window will open
* Faces will be detected with **blue rectangles**
* Eyes will be detected with **red rectangles**

Press **Enter (⏎)** to exit the application.

---

## 🧠 How It Works

1. The webcam captures frames in real-time
2. Each frame is converted to **grayscale**
3. Haar Cascade classifiers detect:

   * Faces in the image
   * Eyes within detected face regions
4. Bounding boxes are drawn around detected features

---

## 📸 Output

* Face → Blue rectangle
* Eyes → Red rectangle

---

## ⚠️ Notes

* Ensure Haar Cascade XML files are in the correct path
* Detection accuracy may vary with lighting conditions
* Works best with clear frontal faces

---

## 🔮 Future Improvements

* Improve accuracy using deep learning (e.g., CNNs)
* Add smile detection
* Save detected faces automatically
* Use YOLO for better performance

---

## 👩‍💻 Author

Shanvi Agarwal

---

## ⭐ Acknowledgements

* OpenCV for providing Haar Cascade models
* Computer Vision community
