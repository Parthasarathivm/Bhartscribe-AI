# BharatScribe AI 🇮🇳

A Multimodal + Multilingual Retrieval Augmented Generation (RAG) platform helping Indian citizens understand government documents, schemes, and legal notices. Built with Google Cloud, Vertex AI, Gemini 2.5 Flash, and BigQuery Vector Search.

## Architecture

 * **Frontend:** React / Vite (with dynamic themes and multilingual support)
 * **Backend:** FastAPI, LangChain
 * **Vector DB:** BigQuery Vector Search
 * **LLM & Vision:** Gemini 2.5 Flash (via Vertex AI)
 * **Cloud Services:** Cloud Storage, Translation API, Speech-to-Text, Text-to-Speech

## Setup Instructions

 1. Clone the repository.
 2. Set up a Google Cloud Project and authenticate: gcloud auth application-default login.
 3. Enable APIs: Vertex AI, BigQuery, Cloud Storage, Cloud Translation, Cloud Speech-to-Text, Cloud Text-to-Speech.
 4. Copy .env.example to .env and fill in your details.
 5. Run pip install -r requirements.txt.
 6. Start Backend: cd backend && uvicorn main:app --reload
 7. Start Frontend: cd frontend && npm install && npm run dev
 
