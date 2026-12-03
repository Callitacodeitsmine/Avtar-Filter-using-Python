# BGR-to-RGBA Webcam Viewer

A Python script using **OpenCV** to capture real-time video from a webcam (or a video file), convert each BGR frame into **RGBA** (`cv2.COLOR_BGR2RGBA`), and display it in a window until exited.

## Features
- **BGR-to-RGBA Conversion:** Adds an alpha channel while swapping red and blue channels using `cv2.COLOR_BGR2RGBA`.
- **Configurable Video Source:** Supports a webcam index (`0` by default) or a video file path via `VIDEO_SOURCE`.
- **Clean Exit & Resource Release:** Exits when pressing `e` and releases the camera and OpenCV windows cleanly.

## Result

<div align="center">
<img src="Result/input.jpg" width="175">
  <img src="Result/input_b.jpg" width="175">
  <img src="Result/input_g.jpg" width="175">
  <img src="Result/input_r.jpg" width="175">
  <img src="Result/input_rgba.jpg" width="175">
</div>

## Prerequisites
- **Python 3.8+**
- **OpenCV (`opencv-python`)**:
  ```bash
  pip install opencv-python
