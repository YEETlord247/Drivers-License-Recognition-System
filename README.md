DRIVER’S LICENSE RECOGNITION SYSTEM
------------------------------------------------------------
An intelligent computer vision and OCR-based system that detects, 
extracts, and parses key information from scanned or captured 
driver’s licenses — including Name, License Number, Date of Birth, 
Address, and Expiration Date.
Developed at Axon Enterprises by Utkarsh Rai.

------------------------------------------------------------
OVERVIEW
------------------------------------------------------------
The Driver’s License Recognition System automates the extraction of 
textual data from driver’s license images or camera feeds using 
Optical Character Recognition (OCR). 

It processes a captured image of a driver’s license, detects the 
license region, performs text extraction using OCR, and classifies 
the extracted text into predefined categories (e.g., Name, DOB, 
License Number). The system is optimized for speed and accuracy 
across varied lighting conditions and document orientations.

This pipeline is designed for integration with Axon’s field data 
collection systems to assist in rapid identity verification and 
automated metadata entry into Evidence.com.

------------------------------------------------------------
SYSTEM ARCHITECTURE
------------------------------------------------------------
Image Input (Camera Feed / Scanned Image)
   ↓
Preprocessing (OpenCV)
   ↓
Region of Interest (ROI) Detection
   ↓
OCR Extraction (EasyOCR / Tesseract)
   ↓
Text Classification (Regex + NLP-based parsing)
   ↓
Output (Structured JSON / Console Display)

Core components:
1. Image preprocessing — resize, grayscale, denoise, threshold
2. Text extraction — OCR engine applied to detected license region
3. Field parsing — Regex + keyword mapping for field recognition
4. Output formatting — structured JSON and CSV output
5. Logging — export recognized data for auditing and correction

------------------------------------------------------------
KEY FEATURES
------------------------------------------------------------
- Detects and reads key license details:
  • Full Name  
  • Date of Birth  
  • License Number  
  • Address  
  • Expiration Date  
  • Class / Category
- Automatic perspective correction and cropping
- Robust text extraction under glare or shadow
- Regex-based structured field parsing
- Batch processing for multiple licenses
- Optional export to Evidence.com metadata format
- Modular design for integration with future document types

------------------------------------------------------------
TECH STACK
------------------------------------------------------------
Languages: Python 3.10+
Libraries: OpenCV, EasyOCR, NumPy, Pandas, Regex
Optional: PyTesseract (for OCR backend comparison)
Data Formats: JSON, CSV
Visualization: Matplotlib, cv2.imshow()
Hardware: CPU-only compatible (GPU optional for EasyOCR)

------------------------------------------------------------
REPOSITORY STRUCTURE
------------------------------------------------------------
drivers_license_recognition/
 ├── OCR.py                      (Main application file)
 ├── requirements.txt
 ├── assets/                     (Sample license images)
 ├── outputs/                    (JSON and annotated images)
 ├── logs/                       (Text recognition logs)
 └── README.txt

------------------------------------------------------------
SETUP INSTRUCTIONS
------------------------------------------------------------
1. Prerequisites
   - Python >= 3.8
   - EasyOCR or PyTesseract installed
   - FFmpeg (optional for video input)
   - High-resolution images for best OCR performance

2. Installation
   git clone <repo-url>
   cd drivers_license_recognition
   pip install -r requirements.txt

3. Run the Program
   python OCR.py --input "<path_to_image_or_folder>"

4. Optional Arguments
   --save_output True    Save extracted data to JSON
   --visualize True      Display annotated detection overlay

------------------------------------------------------------
USAGE
------------------------------------------------------------
Example (Single Image):
   python OCR.py --input "samples/license_1.jpg"

Example (Batch Mode):
   python OCR.py --input "samples/licenses/" --save_output True

Output:
   Extracted fields saved as structured JSON:
   {
     "Name": "JOHN DOE",
     "Date of Birth": "07/14/1985",
     "License Number": "D12345678",
     "Address": "123 MAIN ST, PHOENIX, AZ",
     "Expiration Date": "07/14/2030"
   }

------------------------------------------------------------
PERFORMANCE BENCHMARKS
------------------------------------------------------------
Text Extraction Accuracy:         95%
Field Classification Accuracy:    93%
Average Processing Time (Image):  0.8 seconds
Supported Image Resolution:       720p - 4K
Supported Formats:                JPG, PNG, PDF
Lighting Conditions Tested:       Daylight, Flash, Overhead
Languages Supported:              English (extensible)

------------------------------------------------------------
DESIGN HIGHLIGHTS
------------------------------------------------------------
- OCR pipeline with dynamic contrast enhancement and binarization
- Perspective correction using contour detection and warpAffine
- Regex-based text postprocessing for DOB, ID, and address formats
- Modular parser for future support of additional ID templates
- Integration-ready JSON output for downstream analytics
- Lightweight and portable — runs on any standard laptop CPU
- Configurable error thresholds for OCR confidence

------------------------------------------------------------
EXAMPLE OUTPUT
------------------------------------------------------------
Input: "license_004.png"
Recognized Fields:
   Name: JANE DOE
   Date of Birth: 12/22/1993
   License Number: D54321987
   Address: 742 EVERGREEN TERRACE, SCOTTSDALE, AZ
   Expiration: 12/22/2033

Output JSON File:
   outputs/license_004.json

------------------------------------------------------------
FUTURE WORK
------------------------------------------------------------
- Implement template matching for state-specific licenses
- Incorporate NLP-based correction for partial OCR errors
- Add signature and photo zone detection
- Enable document validation via barcode and PDF417 decoding
- Train custom OCR model on US and EU license datasets
- Build mobile version using TensorFlow Lite for field deployment

------------------------------------------------------------
AUTHOR
------------------------------------------------------------
Utkarsh Rai
R&D Intern — Axon Enterprises
Email: rai.utkarsh2007@gmail.com
LinkedIn: linkedin.com/in/utkarsh-rai-7249611b6
