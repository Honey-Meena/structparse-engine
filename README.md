# StructParse Engine

A layout-aware, multi-modal document parsing and extraction engine designed to convert complex PDFs, tables, spreadsheets, and presentations into clean, structured Markdown for LLM and RAG pipelines.

## Key Features
- **Layout Detection:** Uses ONNX-accelerated YOLOv10 models (DocLayNet) to segment headers, paragraphs, lists, and tables before text extraction.
- **Multi-Format Support:** Parses native and scanned PDFs, DOCX, PPTX, XLSX, CSV, HTML, and EPUB files.
- **Structured Table & Vision Parsing:** Combines OCR (docTR), Unstructured parsing, and Vision-Language model formatting to preserve complex table structures.
- **REST API & SDK:** Includes a FastAPI backend service and a modular Python SDK for asynchronous file and URL ingestion.
- **Containerized Deployment:** Ready for local or cloud deployment via Docker and Docker Compose.

## Tech Stack
- **Language:** Python 3.11+
- **API & Backend:** FastAPI, Uvicorn, Pydantic
- **ML & Vision:** ONNX Runtime, YOLOv10, docTR, OpenCV
- **Infrastructure:** Docker, Docker Compose

## Quick Start

### Using Docker Compose
```bash
cp .env.example .env
docker-compose up --build
```

### Local Python Setup
```bash
cd libs/megaparse
pip install -e .
```

## Author & Acknowledgments
- **Maintained & Customized by:** Honey Bagari (@Honey-Meena)
- **Acknowledgments:** Built upon the open-source [MegaParse](https://github.com/QuivrHQ/MegaParse) parsing core by QuivrHQ under the Apache 2.0 License.
