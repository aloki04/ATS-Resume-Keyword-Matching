# ATS Resume Keyword Matching Using Python and OCR

## Project Overview
This project implements a basic Applicant Tracking System (ATS) resume keyword matching tool using Python.

It extracts text from resume images using Optical Character Recognition (OCR) and compares the extracted content against a predefined list of job-related skills and keywords.

The system calculates a keyword matching percentage based on the number of matched skills.

## Technologies Used
- Python
- OpenCV
- Tesseract OCR
- Pytesseract

## Key Features
- Reads resume images.
- Extracts text using OCR.
- Identifies predefined technical skills.
- Compares resume keywords against job requirements.
- Displays matched and unmatched keywords.
- Calculates a keyword matching percentage.

## Project Workflow
1. Load the resume image.
2. Process the image using OpenCV.
3. Extract text using Tesseract OCR.
4. Define a list of job-related keywords.
5. Compare keywords with extracted resume text.
6. Identify matched and unmatched skills.
7. Calculate the keyword matching percentage.

## Example Keywords
- Python
- Django
- Flask
- SQL
- REST APIs
- Machine Learning
- Deep Learning
- TensorFlow
- Pandas
- HTML
- CSS
- JavaScript
- React
- Bootstrap

## How to Run

Install the required libraries:

```bash
pip install opencv-python pytesseract
```

Install Tesseract OCR separately and configure its executable path.

Run the Jupyter Notebook.

## Learning Outcomes
- Understanding Optical Character Recognition.
- Extracting text from images.
- Working with OpenCV and Tesseract.
- String matching and keyword comparison.
- Calculating keyword matching percentages.

## Future Improvements
- Support PDF and DOCX resumes.
- Allow users to upload resumes.
- Accept job descriptions as input.
- Implement semantic skill matching.
- Develop a web-based interface.
- Improve keyword matching using NLP.

## Disclaimer
This project provides basic keyword matching and is not a complete ATS system. Its matching percentage does not represent an actual ATS score.
