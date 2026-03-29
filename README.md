# Shala | AI Mock Exam & CFA Tutor Platform

> Comprehensive, AI-powered mock exam and intelligent tutoring ecosystem — meticulously built for CFA curriculum mastery.

## Overview

Shala is an advanced educational ecosystem that ingests entire course curriculums, transforming them into hyper-interactive mock exams and a 24/7 dedicated AI tutor. Engineered specifically to handle rigorous financial material (such as CFA Level 1 preparation), the platform tests student knowledge, meticulously tracks token expenditure metrics, and analytically identifies weak mastery areas using high-performance RAG pipelines.

---

## Features

- **Intelligent RAG Tutor ("Shala")** — A strictly bounded AI tutor designed to answer student queries exclusively using injected organizational curriculum materials. Extremely resilient to hallucinations, it actively refuses and redirects off-topic or non-CFA queries securely.
- **Dynamic Quiz Generation** — Employs programmatic prompt alignment to autonomously generate properly formatted, highly technical multiple-choice quizzes (output as rigidly structured JSON) based on specific user-selected financial topics.
- **Advanced OCR PDF Ingestion** — A robust ingestion pipeline processing vast directories of curriculum PDFs. Utilizes `PyMuPDF` for high-speed native text, intelligently falling back to `Azure AI Document Intelligence` (OCR) whenever it encounters scanned images or complex charts.
- **Student Mastery Analytics** — Tracks every interaction and quiz score, computationally clustering all assessment results to visualize "Weak Topics" and mathematically calculate overall "Topic Mastery" percentages.
- **Modern Fullstack Architecture** — A lightning-fast React frontend (`Vite`, `Supabase`) flawlessly integrating with a highly-scalable, vectorized `FastAPI` Python microservice.

---

## Architecture

```text
    Curriculum PDFs & Scans
               │
    Azure Document Intelligence
       + Python OCR Pipeline
               │
   PostgreSQL (pgvector storage)
   ┌───────────┴───────────────┐
   │ 1. Recursive Chunking     │
   │ 2. Azure Embeddings       │
   │ 3. Vectorization          │
   └───────────┬───────────────┘
               │
       FastAPI Microservice
   ┌───────────┴───────────────┐
   │ 1. AI RAG Tutor routes    │
   │ 2. JSON Quiz Generator    │
   │ 3. Student Analytics DB   │
   └───────────┬───────────────┘
               │
    React/Vite Frontend App
     (Supabase Auth & State)
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **AI Backend API** | FastAPI (Python 3.10+), SQLAlchemy |
| **LLM & Embeddings**| Azure OpenAI (gpt-5.3-chat, text-embedding-3-small) |
| **OCR & Data Prep** | Azure AI Document Intelligence, PyMuPDF, Langchain |
| **Database & Vectorization** | PostgreSQL + pgvector |
| **Frontend UI** | React 18, Vite, TailwindCSS, Supabase |

---

## Core AI & Educational Pipelines

### 1. Multi-Modal Document Ingestion
The specialized Python extraction engine ([ingest.py] autonomously crawls deep curriculum directories. For native textbook text, it leverages `PyMuPDF` for high-fidelity parsing. If it encounters restrictive scanned documents or image-dominant pages, it algorithmically reroutes the byte stream to `Azure Document Intelligence` for enterprise-grade OCR extraction. It meticulously chunks the resultant text (intelligently handling contextual overlaps) and stores the high-dimensional Azure vectors natively in PostgreSQL using [pgvector].

### 2. Guardrailed AI Tutor Engineering
To maintain strict academic integrity, the "Shala" persona is confined by heavily bounded system prompting instructions. It interfaces directly with the dataset via cosine distance vector queries to retrieve the exact textbook pages a student refers to. The tutor is explicitly instructed to never reveal its underlying LLM engine identity, acting entirely as a domain instruction expert, and forcibly blocking non-curriculum discussions to maximize study efficiency.

### 3. Programmatic Quiz Evaluation
The examination routing engine securely interfaces with Azure OpenAI to mimic a CFA examiner. By applying rigorous prompt structure framing, it forces the language model to generate highly specific technical questions formatted specifically as strict JSON payloads. The backend intercepts, cleanses, and parses this generated data into the frontend application state, allowing students to take dynamic, randomized exams while the backend recursively calculates their topic mastery metrics.

---

## License

Private — all rights reserved. Architecture property of Transformix / Shala. This document serves purely as a high-level architectural overview for AI engineering portfolio showcase purposes.
