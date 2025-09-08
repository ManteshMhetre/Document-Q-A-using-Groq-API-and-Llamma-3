# Document Q&A using Groq API and Llama 3

This repository contains two Streamlit applications that demonstrate how to build a **RAG (Retrieval-Augmented Generation)** system using the **Groq API with Llama 3** and **HuggingFace embeddings**. Both applications allow you to upload PDFs and ask questions based on their content.

---

## 1. **Doc_QndA_v1.py** – Basic RAG Q&A

This app provides a simple interface for querying uploaded research papers.

### Features

- Loads and splits PDFs into chunks.
- Creates embeddings using HuggingFace (`all-MiniLM-L6-v2`).
- Stores document embeddings in FAISS vector store.
- Uses Groq’s **llama-3.1-8b-instant** model to answer questions.
- Displays document similarity search results.

### How to Run

```bash
streamlit run Doc_QndA_v1.py
```

## 2. **Doc_QndA_Chat_History.py** – Conversational RAG with Memory

This app extends the first version with chat history awareness and multiple PDF uploads.

### Features

- Upload multiple PDFs directly in the app.

- Splits documents into chunks and creates embeddings using HuggingFace (all-MiniLM-L6-v2).

- Stores document embeddings in Chroma vector store.

- Uses Groq’s llama-3.1-8b-instant model for answers.

- Supports chat memory, allowing context-aware conversations.

- Reformulates user queries with create_history_aware_retriever.

- Displays ongoing chat history within the app.

### How to Run

```bash
streamlit run Doc_QndA_Chat_History.py
```
