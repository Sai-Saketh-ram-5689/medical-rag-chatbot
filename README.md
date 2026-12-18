# RAG Medical Chatbot

A question-answering chatbot over a medical reference PDF, built with retrieval-augmented generation (RAG). It
answers from retrieved passages rather than from the model's memory alone.

> For learning purposes only. It is not medical advice.

## How it works

```text
PDF in data/ → chunks (500 characters, 50 overlap) → MiniLM embeddings → FAISS index (vectorstore/)
question → top passages from FAISS → Llama 3.1 8B on Groq → answer in a Flask chat page
```

| Part | Implementation |
| --- | --- |
| Loading and chunking | LangChain PDF loader and text splitter (`app/components/pdf_loader.py`) |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (`app/components/embeddings.py`) |
| Vector store | FAISS, saved to `vectorstore/db_faiss` (`app/components/vector_store.py`) |
| LLM | `llama-3.1-8b-instant` through Groq, temperature 0.3 (`app/components/llm.py`) |
| Web app | Flask, port 5000 (`app/application.py`) |
| Delivery | `Dockerfile`, `Jenkinsfile` and a custom Jenkins image (`custom_jenkins/`) |

## Run it

Create a `.env` file with:

```bash
GROQ_API_KEY=...
HF_TOKEN=...
```

```bash
pip install -r requirements.txt
pip install -e .                               # makes the app package importable
python app/components/data_loader.py           # optional: rebuild the FAISS index from data/
python app/application.py                      # http://localhost:5000
```

Or with Docker:

```bash
docker build -t rag-medical-chatbot .
docker run -p 5000:5000 --env-file .env rag-medical-chatbot
```

## Limitations

- One source document and no evaluation of answer quality or retrieval accuracy
- `vectorstore/db_faiss/index.pkl` is a pickle file, so load indexes only from sources you trust
- No conversation memory beyond the current session
