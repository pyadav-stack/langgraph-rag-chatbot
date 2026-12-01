---
title: LangGraph RAG Chatbot
emoji: 🤖
colorFrom: blue
colorTo: indigo
sdk: docker
app_port: 7860
pinned: false
---

# LangGraph RAG & Tool Chatbot (Groq + Sentence Transformers)

A multi-thread LangGraph chatbot with PDF RAG (FAISS + `sentence-transformers/all-MiniLM-L6-v2`), web search (`ddgs`), calculator, stock price lookup, and SQLite conversation persistence, powered by Groq (`ChatGroq`).

## Environment Variables (Hugging Face Space Secrets)

Add the following secret in your Space **Settings -> Variables and secrets**:
- `GROQ_API_KEY`
