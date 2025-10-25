Clinical NLP Extraction - Using Traditional NLP and Rule-based methods:

1. Overview:

This project extracts structured clinical data such as diagnoses, procedures, anatomical locations, 
ICD-10 codes, CPT/HCPCS codes, and modifiers from unstructured clinical PDF reports using traditional 
NLP and rule-based methods.

- The system automatically:

* Reads multiple clinical reports from a single PDF file.
* Extracts entities using medical vocabulary sets and regex-based pattern matching.
* Outputs the final structured data as formatted JSON printed in the console along with JSON output file.


2. Key Features:

PDF Parsing - Extracts text report-wise using pdfplumber
Clinical Entity Extraction - Identifies diagnoses, procedures, and anatomy using curated vocabularies
ICD-10, CPT, HCPCS, Modifiers - Extracted via pattern-based regular expressions
Output - Clean structured JSON printed directly in console along with JSON output files


3. Logic and Workflow:
 
PDF Parsing:

Uses pdfplumber to read and extract text from each page.
Groups text into individual reports based on the keyword Report.
Skips non-relevant sections.


4. Clinical Entity Extraction:

All extraction functions use vocabulary-based or regex-based methods to ensure precision.

- extract\_clinical\_terms() - Clinical keywords(e.g., “diverticulosis”, “biopsy”) - Vocabulary word matching
- extract\_anatomical\_locations() - Body parts (e.g., “rectum”, “colon”) - Vocabulary word matching
- extract\_procedures() - Medical procedures (e.g., “colonoscopy”) - Keyword search
- extract\_diagnosis() - Diagnoses and impressions - Keyword search + optional section targeting
- extract\_icd10\_codes() - ICD-10 diagnosis codes - Regex: \[A-TV-Z]\[0-9]\[0-9AB]\\.?\[0-9A-TV-Z]{0,4}
- extract\_cpt\_codes() - CPT procedure codes - Regex for 5-digit numeric codes
- extract\_hcpcs\_codes() - HCPCS supply/drug codes - Regex for pattern \[A-Z]\\d{4}
- extract\_modifiers() - Medical billing modifiers - Regex for known modifier codes


5. JSON Output:

After all extractions:
Example Output:
[
  {
    "ReportID": "Report 1",
    "Clinical Terms": ["Colonoscopy", "Biopsy", "Hemorrhoids"],
    "Anatomical Locations": ["Rectum", "Colon"],
    "Diagnosis": ["Hemorrhoids"],
    "Procedures": ["Colonoscopy", "Biopsy"],
    "ICD-10": ["K64.9"],
    "CPT": ["45378"],
    "HCPCS": ["J3490", "A4216"],
    "Modifiers": ["59"]
  }
]


6. Requirements:

- pip install -r requirements.txt

pdfplumber
spacy
regex
json


7. How to Run:

- Place your input PDF file in the specified path.
    -for example:
         pdf\_path = r"C:\\Users\\ankit\\OneDrive\\Desktop\\Input Data for assignment 5.pdf"
-Run the script
-View the structured JSON output directly in the console along with JSON output files.


8. Author:

Developed by: Ankith M
Role: AI Engineer (Rule-based NLP Extraction - Clinical Data)
Stack Used: Python, pdfplumber, Regex, Traditional NLP





