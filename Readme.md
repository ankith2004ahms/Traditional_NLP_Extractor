Clinical NLP Extraction - Using SpaCy, Negspacy, and Rule-based methods:

1. Overview:

This project extracts structured clinical information such as 
diagnoses, procedures, anatomical locations, ICD-10 codes, modifiers, 
and hardcoded CPT/HCPCS codes from unstructured PDF reports 
using spaCy, negspacy, and rule-based NLP.

- The system automatically:

* Reads and splits multiple clinical reports from a single PDF file.
* Extracts entities using PhraseMatcher (vocabulary-based) and regex patterns.
* Uses negspacy (NegEx) to skip entities appearing in negated contexts.
* Outputs the structured data as formatted JSON both in the console and saved as files.


2. Key Features:

PDF Parsing – Extracts report-wise text using pdfplumber.
Entity Extraction – Identifies clinical terms, diagnoses, anatomy, and procedures using PhraseMatcher + curated keyword sets.
ICD-10, Modifiers, CPT/HCPCS Codes – Extracted via regex-based pattern matching.
Output - Clean structured JSON printed directly in console along with JSON output files


3. Logic and Workflow:
 
PDF Parsing:

Uses pdfplumber to read all pages of the clinical report PDF.
Groups pages into separate reports based on “Report 1”, “Report 2”, etc
Skips non-relevant sections.


4. Clinical Entity Extraction:

All extraction functions use vocabulary-based or regex-based methods to ensure precision.

- extract_reports_from_pdf(pdf_path) - Reads PDF and splits into individual report texts.
- extract_report_id(report_text) - Extracts the report ID (e.g., “Report_1”).
- ClinicalNLPExtractor.__init__() -	Initializes spaCy + negspacy + PhraseMatcher patterns.
- _register_patterns(label, phrases) -	Registers vocabulary terms under each category.
- extract_icd10(text) -	Extracts ICD-10 codes using regex.
- extract_modifiers(text) -	Extracts medical billing modifiers using regex.
- _extract_phrases(doc, label) -	Finds matched spans while skipping negated ones.
- extract_all(text, report_id) - Combines all entity extractions.
- main() - Loads PDF, processes each report, and writes individual & combined JSON outputs.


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
negspacy
regex
json



7. How to Run:

- pip install pdfplumber spacy negspacy
- python -m spacy download en_core_web_sm
- Place your input PDF file in the specified path.
    -for example:
         pdf\_path = r"C:\\Users\\ankit\\OneDrive\\Desktop\\Input Data for assignment 5.pdf"
-Run the script
-View the structured JSON output directly in the console along with JSON output files.


8. Author:

Developed by: Ankith M
Role: AI Engineer (Rule-based NLP Extraction - Clinical Data)
Stack Used: Python, pdfplumber, spaCy, Negspacy, Regex.





"# Traditional_NLP_Extractor" 
