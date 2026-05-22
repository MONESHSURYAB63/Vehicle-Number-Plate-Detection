# 🚗 Vehicle Number Plate Detection Using Raspberry Pi

An **Automatic Number Plate Recognition (ANPR)** system built with Raspberry Pi, YOLOv8, Tesseract OCR, and MySQL — designed for real-time vehicle identification in parking, traffic monitoring, and security applications.

---

## 📌 Features

- 📷 Real-time video capture using a USB Webcam
- 🌐 Frame transmission via Socket Communication (Raspberry Pi → Laptop)
- 🤖 Number plate detection using **YOLOv8** deep learning model
- 🔤 Character recognition using **Tesseract OCR**
- 🗄️ Detected plates stored in a **MySQL database** with timestamps
- 🔁 Cooldown mechanism to prevent duplicate entries
- 💡 Low-cost, scalable, and open-source

---

## 🛠️ Hardware Requirements

| Component | Description |
|---|---|
| Raspberry Pi 3B | Main controller board |
| USB Webcam | Captures live video frames |
| SD Card (8GB+) | Stores OS and Python scripts |
| 5V Power Adapter | Powers the Raspberry Pi |

---

## 💻 Software Requirements

- Python 3.x
- OpenCV (`cv2`)
- Ultralytics YOLOv8 (`ultralytics`)
- Tesseract OCR + `pytesseract`
- MySQL Server + `mysql-connector-python`

### Install Dependencies

```bash
pip install opencv-python ultralytics pytesseract mysql-connector-python
```

> Install Tesseract OCR from: https://github.com/tesseract-ocr/tesseract

---

## 🗂️ Project Structure

```
├── sender.py          # Runs on Raspberry Pi — captures & sends frames
├── receiver.py        # Runs on Laptop — detects plates, runs OCR, saves to DB
├── best.pt            # Trained YOLOv8 model for number plate detection
├── par.sql            # MySQL database schema
└── README.md
```

---

## ⚙️ Setup & Usage

### 1. MySQL Database Setup

```sql
CREATE DATABASE IF NOT EXISTS parking_system;
USE parking_system;

CREATE TABLE IF NOT EXISTS detections (
    id INT AUTO_INCREMENT PRIMARY KEY,
    plate_number VARCHAR(50) NOT NULL,
    detection_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Run the Receiver (on Laptop)

```bash
python receiver.py
```

### 3. Run the Sender (on Raspberry Pi)

> Edit `SERVER_IP` in `sender.py` to your laptop's IP address first.

```bash
python sender.py
```

---

## 🔄 System Flow

```
Webcam → Frame Capture (OpenCV)
       → Socket Transmission
       → YOLOv8 Number Plate Detection
       → Image Preprocessing (Grayscale, Thresholding)
       → Tesseract OCR (Text Extraction)
       → Plate Validation (Regex)
       → MySQL Database Storage
       → Real-time Display
```

---

## 📊 Sample Output

| ID | Plate Number | Detection Time |
|----|-------------|----------------|
| 1  | HR26DK8337  | 2026-03-10 20:29:53 |
| 2  | TN82Y8398   | 2026-03-10 20:28:07 |
| 3  | PB10BR8730  | 2026-03-10 20:30:27 |

---

## 🚀 Future Scope

- ☁️ Cloud storage and remote monitoring
- 🅿️ Smart parking slot allocation
- 🚙 Vehicle type classification
- 🚦 Integration with traffic management systems

---

## 📄 License

This project is for educational purposes. Feel free to use and modify.
