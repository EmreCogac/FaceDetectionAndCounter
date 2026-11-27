# FaceDetectionAndCounter

A short Python script that counts faces in a live webcam feed using OpenCV's Haar cascade classifier.

## What it does

- Reads frames from the default camera.
- Detects frontal faces with `haarcascade_frontalface_default.xml`.
- Draws a green box around each face and shows the running count ("1 person", "3 people") on the video.
- Press `q` to quit.

## Requirements

- Python 3
- `opencv-python` and `numpy`
- `haarcascade_frontalface_default.xml` in the same folder as the script (it ships with OpenCV, in `cv2.data.haarcascades`)

## Usage

```bash
pip install opencv-python numpy
python faceCounter.py
```

## Notes

Haar cascades are fast but sensitive to lighting and face angle. For better accuracy, a DNN-based detector would be a natural upgrade.
