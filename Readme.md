# 🚀 YOLO11 Object Detection on Raspberry Pi

This project performs **real-time object detection** using a Raspberry Pi camera or USB webcam with the **Ultralytics YOLO11** model and OpenCV.

---

## 📋 Prerequisites

- Raspberry Pi 3 / Raspberry Pi 4 / Raspberry Pi 5
- Raspberry Pi OS (64-bit recommended)
- Python 3.9+
- Internet connection (only required for first model download)

---

## 📁 Project Structure

```
object_detection/
│
├── main.py
├── requirements.txt
├── README.md
└── models/
```

---

# Installation

## 1. Clone the Repository

```bash
git clone <your-repository-url>
cd object_detection
```

---

## 2. Create Virtual Environment

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

---

## 3. Upgrade pip

```bash
pip install --upgrade pip
```

---

## 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 5. Run the Project

```bash
python main.py
```

On the first run, YOLO will automatically download:

```
yolo11n.pt
```

After downloading, the webcam window should open.

Press **Q** to quit.

---

# Camera Configuration

## USB Camera

Usually works automatically.

Check camera:

```bash
ls /dev/video*
```

Expected output:

```
/dev/video0
```

---

## Raspberry Pi Camera Module

Enable camera:

```bash
sudo raspi-config
```

Navigate:

```
Interface Options
    →
Camera
    →
Enable
```

Reboot:

```bash
sudo reboot
```

Verify camera:

```bash
libcamera-hello
```

---

# Verify OpenCV

```bash
python
```

```python
import cv2
print(cv2.__version__)
```

No errors means OpenCV is installed correctly.

---

# Verify YOLO

```python
from ultralytics import YOLO

model = YOLO("yolo11n.pt")
```

If no errors occur, YOLO is installed correctly.

---

# Common Problems & Solutions

---

## 1. No module named 'cv2'

Install OpenCV:

```bash
pip install opencv-python
```

Or:

```bash
sudo apt install python3-opencv
```

---

## 2. No module named 'ultralytics'

Install:

```bash
pip install ultralytics
```

---

## 3. Camera Cannot Open

Error:

```
Could not open camera
```

Check:

```bash
ls /dev/video*
```

If nothing appears:

- Check USB cable
- Try another USB port
- Restart Raspberry Pi

---

## 4. Permission Denied

Run:

```bash
sudo usermod -aG video $USER
```

Then reboot.

---

## 5. YOLO Model Doesn't Download

Check internet:

```bash
ping google.com
```

If internet works, delete cache:

```bash
rm -rf ~/.cache/ultralytics
```

Run project again.

---

## 6. Webcam Window Doesn't Open

If running over SSH:

GUI windows cannot open remotely.

Options:

- Connect HDMI monitor
- Use VNC
- Save output to video instead

---

## 7. Low FPS

Expected on Raspberry Pi 3.

Solutions:

Reduce image size.

Example:

```python
frame = cv2.resize(frame, (640, 480))
```

Use the nano model:

```
yolo11n.pt
```

Close unnecessary applications.

---

## 8. Out of Memory

Symptoms:

```
Killed
```

or

```
MemoryError
```

Solutions:

- Increase swap memory
- Close browser
- Use Raspberry Pi 4/5
- Reduce image resolution

---

## 9. Torch Installation Error

Update pip:

```bash
pip install --upgrade pip
```

Use Raspberry Pi OS 64-bit.

---

## 10. Black Camera Screen

Check camera using:

```bash
libcamera-hello
```

or

```bash
v4l2-ctl --list-devices
```

---

# Updating Dependencies

```bash
pip install --upgrade ultralytics
```

---

# Performance Tips

- Use `yolo11n.pt` (smallest model)
- Resize images to 640×480
- Use Raspberry Pi OS 64-bit
- Keep Raspberry Pi cooled
- Close unnecessary background processes

---

# Future Improvements

- Helmet Detection
- Number Plate Detection
- OCR
- Email Notification
- FastAPI Dashboard
- PostgreSQL Database
- Multi-object Tracking
- Traffic Violation Logging

---

# Tested On

- Raspberry Pi 3 Model B+
- Raspberry Pi OS (64-bit)
- Python 3.11
- OpenCV
- Ultralytics YOLO11

---

# License

This project is intended for educational and research purposes.

---

# Author
Dipan Timalsina
GodFather