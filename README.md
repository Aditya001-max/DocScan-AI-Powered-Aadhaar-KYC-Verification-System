# DocScan AI Powered Aadhaar KYC Verification System

## Project Overview

This project extracts important information from Aadhaar, PAN, and other KYC document images.

It uses:
- YOLO (Darknet) for detecting regions such as Name, Document Number, Date of Birth, etc.
- Tesseract OCR for extracting text from detected regions

Pipeline:
Input Image → YOLO Detection → Cropping → OCR → Structured Output (CSV)

---

## Project Structure

Pan-Card-OCR/

├── DarknetModel/        # Training related files  
├── PAN_OCR/  
│   ├── pancards/        # Input images  
│   ├── croppedimage/    # Cropped detected regions  
│   ├── output/          # OCR results in CSV  
│   ├── utils/           # Helper functions  
│   ├── config.py        # Configuration file  
│   ├── MainWithPytesseract.py  # Main pipeline  
│   ├── yolo-obj.cfg     # YOLO configuration  
│   ├── obj.data         # Dataset config  
│   ├── obj.names        # Class labels  
│   └── darknet          # Darknet setup  
│
├── README.md  

---

## Requirements

- Python 3.8 or above  
- Tesseract OCR  
- Darknet (YOLO)  

---

## Installation

### Clone Repository

git clone https://github.com/Aditya001-max/DocScan-AI-Powered-Aadhaar-KYC-Verification-System  
cd Pan-Card-OCR  

---

### Create Virtual Environment

python -m venv venv  
venv\Scripts\activate  

---

### Install Dependencies

pip install numpy pandas opencv-python pytesseract pillow matplotlib  

---

### Install Tesseract OCR

Download and install from:  
https://github.com/tesseract-ocr/tesseract  

Add this path in your code:

pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'  

---

### Setup Darknet

Download prebuilt darknet from:  
https://github.com/AlexeyAB/darknet  

Copy darknet.exe into:

PAN_OCR/  

---

### Add YOLO Weights

You must have:

yolo-obj.weights  

Place it inside:

PAN_OCR/  

Without this file, detection will not work.

---

## Input Data

Place document images inside:

PAN_OCR/pancards/  

Example:

pan1.jpg  

---

## Running the Project

cd PAN_OCR  
python MainWithPytesseract.py  

---

## Output

- Cropped images are saved in: croppedimage/  
- Final extracted data is saved in: output/ocr_result_pan.csv  

Example:

Name    PAN Number    DOB  
ABC XYZ ABCDE1234F   01/01/1990  

---

## Future Improvements

- Extract specific fields using regex  
- Improve OCR accuracy  
- Build web application using Flask  
- Replace YOLO with lightweight models  

---

## Author

Aditya Raj  

---

## Note

This project uses a custom trained YOLO model.  
If weights are not available, the detection pipeline will not function.

---

## Support

If you found this project useful, consider giving it a star on GitHub.