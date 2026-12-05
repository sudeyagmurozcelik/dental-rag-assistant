# Dental RAG Assistant

A textbook-grounded AI assistant for dental students, built during a software internship at Medeasoft (2026) and connected to a Unity VR simulation. It answers questions **only** from *Wheeler's Dental Anatomy*. Every answer comes with its source pages and a 0–100% score showing how much of the answer is based on the book. If the book does not cover a question, the assistant says so instead of guessing.

The assistant works in Turkish: students ask and get answers in Turkish, while the textbook is in English.

## How it works

The system uses Retrieval-Augmented Generation (RAG), so the model can only answer from passages retrieved from the textbook:

```
Student asks a question (Turkish)
        ↓
Question is translated to English (the textbook's language)
        ↓
The most relevant textbook passages are retrieved from a vector database
        ↓
The model answers in Turkish using only those passages
        ↓
Answer + source pages + groundedness score (0–100%)
```

## Features

- **Hallucination guard:** if the retrieved passages do not contain the answer, it replies "Bu konu ders kitabında yer almıyor." ("This topic is not covered in the textbook.")
- **Groundedness score:** a second model call rates how much of each answer comes directly from the retrieved text.
- **Source pages:** every answer lists the textbook pages it used.
- **Two modes:** an assistant mode, and a quiz mode that generates a question from the book and grades the student's answer with feedback.
- **Unity integration:** the VR simulation connects with a single HTTP request (see `unity_example/AvatarAI.cs`).

## Tech stack

Python · FastAPI · ChromaDB (vector store) · OpenAI API (`text-embedding-3-large` for embeddings, `gpt-4o-mini` for generation) · pdfplumber · Unity (C#)

## API endpoints

The code and endpoint names are in Turkish, because the system was built for Turkish students.

| Method | Endpoint | What it does |
| --- | --- | --- |
| GET | `/` | Student quiz interface |
| GET | `/asistan` | AI assistant interface |
| POST | `/sor` | Ask a question → answer + sources |
| POST | `/ai-cevapla` | Ask a question → answer + groundedness score + sources |
| GET | `/soru-getir` | Generate a random question from the textbook |
| POST | `/degerlendir` | Grade a student's answer (score, feedback, correct answer) |
| GET | `/saglik` | Health check |

## Running it locally

1. Create an environment and install the dependencies:
   ```
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Create a `.env` file containing your key: `OPENAI_API_KEY=...`
3. Place your own copy of the textbook in the project folder as `Wheeler8.pdf`. The book is copyrighted, so it is **not** included in this repository.
4. Build the vector database (run once):
   ```
   python indexer.py
   ```
5. Start the API:
   ```
   uvicorn api:app --port 8000
   ```
6. Open `http://localhost:8000` in a browser, or run `python test_api.py`. The test script asks four textbook questions and one off-topic question, which the assistant should refuse.

## Files

| File | Purpose |
| --- | --- |
| `indexer.py` | Extracts text from the PDF, splits it into chunks (200 words, 30-word overlap), embeds them and stores them in ChromaDB |
| `api.py` | FastAPI service: translation, retrieval, answer generation, grading |
| `asistan.html`, `arayuz.html` | Browser interfaces for assistant mode and quiz mode |
| `unity_example/AvatarAI.cs` | Example Unity script that calls the API |
| `test_api.py` | Quick end-to-end test |
