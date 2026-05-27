---
title: DocMind RAG – PDF Question Answering
emoji: 📄
colorFrom: blue
colorTo: purple
sdk: gradio
sdk_version: "4.44.0"
app_file: app.py
pinned: false
license: mit
---

# 📄 DocMind RAG — PDF Question Answering System

A **Retrieval-Augmented Generation (RAG)** app. Upload PDFs, ask questions, get answers.

## Stack
- **PDF parsing** — pypdf
- **Embeddings** — sentence-transformers (all-MiniLM-L6-v2)
- **Vector DB** — in-memory NumPy
- **LLM** — Groq (llama3-8b-8192, FREE)
- **UI** — Gradio 4

## Deploy on Hugging Face Spaces
Add `GROQ_API_KEY` as a repository secret in Space Settings.
