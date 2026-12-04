# AI Question Paper Generator

A **Flask** web application powered by **Google Gemini 2.5 Pro** that automatically generates structured exam question papers from uploaded study materials (`PDF`, `DOCX`, `TXT`) or pasted text, with one-click **PDF** and **TXT** export.

---

## Overview

Creating balanced exam papers manually is time-consuming. This application streamlines assessment creation by extracting text from course materials, prompting **Google Gemini 2.5 Pro** to generate structured questions, and formatting the output into downloadable exam papers with customizable question counts and exam metadata.

### Key Features
- **Multi-Format Input:** Upload `PDF`, `DOCX`, or `TXT` documents (parsed via `pdfplumber` and `python-docx`) or paste raw study text directly.
- **Customizable Question Generation:** Configure the number of **Multiple Choice Questions (MCQs)**, **Short Answer Questions**, and **Long Answer Questions**.
- **Structured Parsing:** Uses regex-based block parsing (`## MCQ`, `## SHORT`, `## LONG`) to separate questions, options (A–D), and answer keys cleanly.
- **Dual Export Formats:** Automatically generates formatted **PDF** (via `FPDF`) and **TXT** question papers ready for printing or distribution.

---

## Repository Structure

```text
├── app.py                        # Flask application, Gemini integration, parsing, and PDF/TXT export
├── Front-End Coding/
│   └── index.html                # Upload / text input and exam configuration form
├── Back-End Coding/
│   └── results.html              # Generated question paper preview and download page
└── Readme.md
```

---

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Backend** | Python, Flask, Werkzeug |
| **AI / LLM** | Google Gemini 2.5 Pro (`google-generativeai`) |
| **Document Parsing** | `pdfplumber` (PDF), `python-docx` (DOCX) |
| **PDF Generation** | `fpdf` |
| **Frontend** | HTML, CSS |

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/ai-question-paper-generator.git
   cd ai-question-paper-generator
   ```

2. **Install dependencies:**
   ```bash
   pip install flask google-generativeai pdfplumber python-docx fpdf werkzeug
   ```

3. **Configure your Gemini API key:**
   Set the `GOOGLE_API_KEY` environment variable (or update it in `app.py`):
   ```bash
   export GOOGLE_API_KEY="your_gemini_api_key"
   ```
   *(On Windows PowerShell: `$env:GOOGLE_API_KEY="your_gemini_api_key"`)*

4. **Run the application:**
   ```bash
   python app.py
   ```
   Open your browser and navigate to `http://127.0.0.1:5000`.
