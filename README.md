# Playwright-Based Transliteration Accuracy Evaluation
### IT3040 – ITPM | Semester 1 | Assignment 1 (Option 1)

## Overview
This project focus on assessing the conversion accuracy of the Chat Sinhala transliteration tool located at https://www.pixelssuite.com/chat-translator. The goal was to identify and automate 50 specific failure scenarios (Negative Test Cases) where Singlish input is incorrectly converted to Sinhala.

## Student Information
- **Student Name:** [Your Name]
- **Registration Number:** IT23284548
- **Module:** IT3040 - ITPM

---

## File Directory
IT23284548/
├── IT23284548_test_automation.py   # Modified Playwright script
├── Assignment 1 - Test cases.xlsx  # Workbook containing 50 test scenarios
├── README.md                       # Documentation
└── IT23284548_requirements.txt     # List of dependencies

---

## Technical Stack
- **Language:** Python 3.11+
- **Framework:** Playwright (Synchronous API)
- **Data Handling:** OpenPyXL
- **Browser Engine:** Chromium

---

## Installation & Environment Setup

1. **Install required libraries:**
   pip install playwright openpyxl

2. **Setup Browser Drivers:**
   python -m playwright install chromium

---

## Execution Guide

To run the full suite of 50 test cases and generate the results in the Excel file, execute the following command:

python IT23284548_test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open

### Command Parameters:
- `--wait-ms 5000`: Ensures enough time for the Sinhala output to load.
- `--type-delay-ms 80`: Simulates human-like typing speed for higher reliability.
- `--save-every 1`: Updates the Excel sheet immediately after each test case.

---

## Test Strategy & Coverage

The test suite consists of **50 Negative Test Cases** covering all 24 Singlish input types specified in the assignment Appendix 1. 

**Key areas tested include:**
- **Linguistic Complexity:** Romanization variants, slang (e.g., "patta", "ado"), and repeated words.
- **Technical Inputs:** Digital terms, online identifiers (URLs/Emails), and clipped forms (e.g., "uni").
- **Formal Data:** Date formats, currency (Rs, $), time formats, and units of measurement (kg, m).
- **Modern Chat:** Input containing various emojis and symbols.

## Automation Results
The script automatically populates the following columns in the Excel workbook:
1. **Actual Output:** The resulting Sinhala text captured from the website.
2. **Status:** Comparison result (PASS/FAIL/COLLECTED).

*Note: Rationale and Input Type mappings were manually verified and added to the final columns as per the Appendix 2 template.*

---