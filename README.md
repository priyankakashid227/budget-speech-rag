# budget-speech-rag
A project analyzing India's Budget Speech using NLP and data visualization techniques
# 💡 Budget Speech RAG System using LangChain, Groq & ChromaDB 🤖

## 📘 Project Overview

This project demonstrates how **Retrieval-Augmented Generation (RAG)** can be used to enable AI models to understand and answer questions from a **custom document (PDF)** such as a **Budget Speech Report**.  
By combining **retrieval** (for factual accuracy) and **generation** (for natural, human-like responses), the system delivers **context-aware answers** directly from the source data.

It’s like **ChatGPT**, but powered by **your own documents!** 💬📄

---

## 🎯 Objective

The goal of this project was to:
- Build a **Generative AI system** that can read and comprehend PDFs.  
- Enable **document-based Q&A** using RAG architecture.  
- Explore how **LangChain, ChromaDB, and Groq LLM (LLaMA 3.1)** can work together for efficient retrieval and generation.  
- Develop a **reproducible AI workflow** for custom data understanding.

---

## 💭 Why I Built This

I wanted to explore how **Large Language Models (LLMs)** can be enhanced to handle **domain-specific documents**.  
This project helped me understand:
- How **retrieval** improves factual accuracy  
- How **embeddings and vector databases** speed up information search  
- How **LangChain pipelines** simplify complex AI workflows  
- How AI can act as an intelligent **document assistant**

---

## 🧠 Features

✅ Converts any PDF document into searchable knowledge  
✅ Retrieves accurate context for any user query  
✅ Generates human-like, factual responses using **Groq LLM (LLaMA 3.1)**  
✅ Built entirely in Python (Jupyter Notebook)  
✅ Modular, reusable, and easily extendable  
✅ 100% open-source  

---

## 🔧 Tech Stack & Tools

| Component | Purpose |
|------------|----------|
| **LangChain** | To manage document retrieval and response generation |
| **Groq API (LLaMA 3.1)** | For fast and accurate text generation |
| **ChromaDB** | Vector database for semantic similarity search |
| **PyPDF2** | To extract text from PDF documents |
| **SentenceTransformer (MiniLM)** | To generate dense vector embeddings |
| **Python** | Core programming language for implementation |

---

## ⚙️ Workflow

1️⃣ **Extract Text** – Use PyPDF2 to read PDF documents  
2️⃣ **Chunking** – Split long texts into smaller, meaningful chunks  
3️⃣ **Embeddings Creation** – Use SentenceTransformer to convert text chunks into vector form  
4️⃣ **Store in ChromaDB** – For fast, semantic search  
5️⃣ **Query Processing** – Retrieve relevant context for a user query  
6️⃣ **Answer Generation** – Use Groq LLM to generate final answers with retrieved context  

---

## 🧩 Architecture
PDF Document → Text Extraction → Chunking → Embeddings → Vector Store (ChromaDB)
↓
Query Input → Context Retrieval → Groq LLM → Final Generated Answer



