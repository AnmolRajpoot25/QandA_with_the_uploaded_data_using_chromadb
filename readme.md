# 📚 Retrieval-Augmented Generation (RAG) with ChromaDB

A modern **Retrieval-Augmented Question Answering (RAG)** system built using **ChromaDB**, **LangChain (modular API)**, **HuggingFace embeddings**, and **Groq LLMs**.  
The system retrieves relevant document context before generating answers, reducing hallucinations and improving accuracy.

---

## 🚀 Project Overview

This project:
- Loads raw text documents
- Splits them into semantic chunks
- Converts text into vector embeddings
- Stores vectors in **ChromaDB**
- Retrieves relevant context for user queries
- Generates grounded answers using an LLM

---

## 🧠 Tech Stack

### 🗂️ Vector Database
- **ChromaDB** – local, open-source vector database

### 🔗 LLM Orchestration
- **LangChain (Runnable API)** – modern and modular LLM framework

### 🤖 Large Language Model
- **Groq (LLaMA-3.3-70B)** – ultra-fast inference with generous free tier

### 🧩 Embeddings
- **Sentence Transformers (MiniLM)** – efficient and open-source embeddings

### 🧰 Utilities
- Python
- Jupyter Notebook
- `python-dotenv`

---

## ❓ Why This Stack? (Compared to Alternatives)

### 🔹 Why ChromaDB?
- ✅ Open-source and local
- ✅ No API key required
- ✅ Persistent vector storage
- ❌ Pinecone requires paid cloud API

### 🔹 Why LangChain?
- ✅ Industry-standard for RAG pipelines
- ✅ Modular and future-proof
- ❌ Older `RetrievalQA` chains are deprecated

### 🔹 Why Groq?
- ⚡ Extremely fast inference
- 💰 Free tier available
- 🔓 Uses open-source LLaMA models
- ❌ OpenAI requires paid credits

### 🔹 Why HuggingFace Embeddings?
- ✅ Free and local
- ✅ No external API dependency
- ❌ OpenAI embeddings are paid

---

## 🌐 Useful Links

- ChromaDB: https://www.trychroma.com  
- LangChain: https://www.langchain.com  
- LangChain Docs: https://python.langchain.com  
- Groq Console: https://console.groq.com  
- HuggingFace: https://huggingface.co  
- Sentence Transformers: https://www.sbert.net  

---

## 🔑 API Setup (Groq)

### How to Generate a Groq API Key
1. Go to https://console.groq.com  
2. Sign in with Google or GitHub  
3. Navigate to **API Keys**
4. Create a new key (starts with `gsk_`)

---

### Create `.env` File

```env
GROQ_API_KEY=your_groq_api_key_here
