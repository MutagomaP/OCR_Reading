WHAT THIS IS 

A single-file PyQt5 application that demonstrates printed-text OCR using PyTesseract. Features:


GUI window (PyQt5)
Load image from disk
Live camera input (OpenCV VideoCapture)
Capture current camera frame into the app
ROI selection (click-drag on the image)
Run OCR on full image or ROI
Preprocessing (grayscale, thresholding, denoise) before OCR
Overlay preview (bounding boxes + recognized text) drawn on the image
Extracted text shown in a text area inside the GUI
DEPENDENCIES

Python 3.8+
PyQt5
opencv-python
pytesseract
Pillow
numpy
Install with pip: pip install pyqt5 opencv-python pytesseract pillow numpy

TESSERACT You must have Tesseract OCR installed on your system.

Windows: install from https://github.com/tesseract-ocr/tesseract and set pytesseract.pytesseract.tesseract_cmd to the tesseract.exe path (see code comments).
macOS: brew install tesseract
Linux (Ubuntu/Debian): sudo apt install tesseract-ocr

HOW TO RUN 
python OCR_reading.py