# Document QA Chatbot (RAG)

A lightweight Retrieval-Augmented Generation (RAG) chatbot that answers questions using information extracted from uploaded PDF documents. The system retrieves relevant content from the document and generates responses grounded in that context.

## Workflow

```text
PDF → Text Extraction → Chunking → Embeddings → FAISS Index
                                                ↓
User Query → Retriever → Gemini → Response
```

## Features

* PDF-based question answering
* Local vector storage with FAISS
* HuggingFace embeddings (`all-MiniLM-L6-v2`)
* Google Gemini integration
* Context-aware responses
* Reduced hallucinations through retrieval

## Setup

```bash
git clone <repo-url>
cd project

pip install -r requirements.txt
```

Create a `.env` file and add your Gemini API key.

## Run

```bash
streamlit run app.py
```

## Usage

1. Upload a PDF
2. Process the document
3. Ask questions
4. Receive answers based on retrieved document content

## Tech Stack

* LangChain
* FAISS
* HuggingFace Embeddings
* Google Gemini
* Streamlit
* PyPDFLoader

## Project Layout

```text
project/
├── app.py
├── ingest.py
├── rag_engine.py
├── data/
├── vectorstore/
└── requirements.txt
```

## Note

If the requested information is unavailable in the uploaded document, the chatbot is designed to indicate that no relevant answer was found instead of generating unsupported information.
