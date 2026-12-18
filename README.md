# RAG Medical Chatbot

A question-answering chatbot over medical reference PDFs that you supply, built with retrieval-augmented generation (RAG). It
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
| Delivery | `Dockerfile` and a custom Jenkins image with Docker installed (`custom_jenkins/`) |

## Run it

Copy `.env.example` to `.env` and set `GROQ_API_KEY` and `HF_TOKEN`.

No documents or index are included. Put PDFs you have the rights to use in `data/` (see
[data/README.md](data/README.md) for sources), then build the index before starting the app:

```bash
pip install -r requirements.txt
pip install -e .                               # makes the app package importable
python app/components/data_loader.py           # data/*.pdf -> vectorstore/db_faiss
python app/application.py                      # http://localhost:5000
```

The app answers "Vector store not present or empty" until the index exists.

Or with Docker (build the index first; the image copies `vectorstore/`, and `.dockerignore` keeps `.env` out):

```bash
docker build -t rag-medical-chatbot .
docker run -p 5000:5000 --env-file .env rag-medical-chatbot
```

## Limitations

- No evaluation of answer quality or retrieval accuracy
- `vectorstore/db_faiss/index.pkl` is a pickle file, so load indexes only from sources you trust
- The Jenkins pipeline definition (`Jenkinsfile`) is not included: the committed file was empty. Only the custom
  Jenkins image in `custom_jenkins/` is here.
- No conversation memory beyond the current session
