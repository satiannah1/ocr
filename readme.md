Automatic Number Plate Recognition (ANPR) System - Car Plate Extraction
This project showcases a straightforward Automatic Number Plate Recognition (ANPR) pipeline following the specified assignment workflow:

Detection → Alignment → OCR → Validation → Temporal Confirmation → Save

Key Features
Captures video frames from a webcam
Identifies potential number plate regions
Aligns the detected plate through perspective correction
Extracts plate text utilizing Tesseract OCR
Validates the OCR output against known plate patterns
Confirms the plate text through multiple frame observations
Stores verified plates in data/plates.csv
Project Directory Structure
Copy
Auto_Car_Number_Plate_Recognition/
├── README.md
├── requirements.txt
├── src/
│   ├── camera.py
│   ├── detect.py
│   ├── align.py
│   ├── ocr.py
│   ├── validate.py
│   ├── temporal.py
│   ├── storage.py
│   └── main.py
├── data/
│   └── plates.csv
└── screenshots/