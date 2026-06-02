# Face Detection

A simple face detection application using OpenCV and Haar Cascades.

## Overview

This project captures video from your webcam and detects faces in real time using OpenCV's pretrained Haar Cascade classifier. Detected faces are highlighted with a green rectangle.

## Files

- `face-reco.py` - Main Python script that runs webcam face detection.
- `haarcascade_frontalface_default.xml` - Haar Cascade model used for face detection.
- `.vscode/` - Optional workspace settings for Visual Studio Code.

## Requirements

- Python 3.8+
- OpenCV for Python

## Installation

1. Open a terminal in the project folder.
2. Install the required Python package:

```powershell
python -m pip install opencv-python
```

## Running the app

Run the script with:

```powershell
python face-reco.py
```

Then:

- A window titled `Face Detection` will open.
- The webcam feed will appear.
- Faces will be marked with green rectangles.
- Press `Esc` to stop the program.

## Troubleshooting

- If you see `ModuleNotFoundError: No module named 'cv2'`, install OpenCV using the command above.
- If the webcam does not open, make sure no other program is using it.

## Notes

- The project uses the `haarcascade_frontalface_default.xml` model included in this folder.
- This is a lightweight starter project for learning computer vision and face detection.

## License

This project is open source. Feel free to modify and extend it for your own use.
