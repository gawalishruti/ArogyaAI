# ArogyaAI: Medical Report Analyzer

### English-to-Marathi Medical Report Summarizer Using NLP

ArogyaAI is a B.Tech NLP mini-project that helps users understand English medical reports by extracting important medical information, generating a short English summary, and translating it into Marathi.

The system supports PDF, image, and text input and also checks whether important medical information such as medicines, dosages, and numerical values is preserved during summarization and translation.

## 🌟 Key Features

* **PDF & Image Support** – Extracts text from PDFs and scanned reports using `pypdf` and `pytesseract`.
* **Medical Information Extraction** – Identifies diagnoses, symptoms, medicines, dosages, lab results, and follow-up instructions.
* **TextRank Summarization** – Generates a concise summary while giving importance to important clinical information.
* **English-to-Marathi Translation** – Uses a medical glossary to improve translation of common medical terms.
* **Entity Validation** – Checks whether important medicines, numbers, and dosages are missing from the summary or translation.
* **Bilingual PDF Report** – Allows users to download the English and Marathi summary.
* **Privacy Focused** – Reports are processed in memory and are not stored permanently.
* **Sample Reports** – Includes fictional medical reports for testing.

## 🔄 NLP Pipeline

```text
Medical Report
      ↓
PDF / OCR Text Extraction
      ↓
Text Preprocessing
      ↓
Medical Information Extraction
      ↓
TextRank Summarization
      ↓
English Summary
      ↓
English → Marathi Translation
      ↓
Entity Validation
      ↓
Bilingual PDF Report
```

## 📊 Evaluation

The project includes ROUGE and BLEU evaluation using a small reference dataset.

| Metric     |  Score |
| ---------- | -----: |
| ROUGE-1 F1 | 0.7629 |
| ROUGE-2 F1 | 0.6640 |
| ROUGE-L F1 | 0.7479 |
| BLEU       | 0.0418 |

## 🛠️ Technologies Used

* Python 3.10+
* FastAPI
* NLP & TextRank
* pypdf
* Tesseract OCR
* ReportLab
* HTML, CSS & JavaScript

## 🚀 How to Run

### 1. Install dependencies

```bash
git clone https://github.com/your-username/ArogyaAI.git
cd ArogyaAI
pip install -r requirements.txt
```

### 2. Start the application

```bash
uvicorn app.main:app --reload
```

Open:

```text
http://127.0.0.1:8000
```

### 3. Run tests

```bash
python tests/test_pipeline.py
```

### 4. Run evaluation

```bash
python evaluation/evaluate.py
```

## 📁 Project Structure

```text
ArogyaAI/
├── app/
│   ├── main.py
│   ├── preprocessing.py
│   ├── ocr.py
│   ├── extraction.py
│   ├── summarizer.py
│   ├── translator.py
│   ├── validator.py
│   ├── pdf_generator.py
│   └── templates/
├── static/
├── data/
│   ├── glossary.json
│   └── sample_reports/
├── evaluation/
├── tests/
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚠️ Disclaimer

ArogyaAI is an academic project developed for learning and demonstration. The generated summaries and translations should not be used for medical diagnosis or treatment. Always consult a qualified medical professional for medical decisions.
