# Local RAG Chatbot using TinyLlama
## Demo

![RAG Chatbot Demo](rag-chatbot-demo.png)
A Retrieval-Augmented Generation (RAG) chatbot built using **TinyLlama, ChromaDB, and Streamlit** that retrieves relevant information from documents and generates contextual answers locally.

---

## Overview

This project demonstrates how to build a **local AI-powered question answering system** using Retrieval-Augmented Generation (RAG).

Instead of relying solely on a language model's internal knowledge, the system retrieves relevant context from stored documents and provides more accurate answers.

The pipeline combines:

* Vector embeddings
* Semantic search
* Local LLM inference

All running **fully locally without external APIs**.

---

## Tech Stack

* **TinyLlama** (via Ollama)
* **ChromaDB** (Vector Database)
* **Sentence Transformers** (Embeddings)
* **Streamlit** (Web Interface)
* **Python**

---

## Architecture

User Question
↓
Convert Question → Embedding
↓
Search Vector Database (ChromaDB)
↓
Retrieve Relevant Document Context
↓
Send Context + Question → TinyLlama
↓
Generate Final Answer

---

## Project Structure

```
rag-ollama-tinyllama
│
├── app.py              # RAG pipeline logic
├── ui.py               # Streamlit user interface
├── requirements.txt    # Python dependencies
│
├── data/               # Source documents
│
└── vectordb/           # Vector database storage
```

---

## Installation

Clone the repository

```
git clone https://github.com/Abionyx21/rag-tinyllama-chatbot.git
cd rag-tinyllama-chatbot
```

Install dependencies

```
pip install -r requirements.txt
```

Install Ollama and run TinyLlama

```
ollama run tinyllama
```

---

## Run the Application

Start the Streamlit interface

```
streamlit run ui.py
```

Open your browser:

```
http://localhost:8501
```

---

## Example Query

User Question

```
What is AI used for?
```

Answer

AI is used across healthcare, finance, and education for tasks such as medical diagnosis, fraud detection, automated trading, and personalized learning systems.

---

## Key Features

* Fully **local AI system**
* **Retrieval-Augmented Generation (RAG) architecture**
* **Semantic search with vector embeddings**
* **Interactive chatbot UI**
* **No external API dependencies**

---

## Future Improvements

* Multi-document ingestion
* Chat history memory
* Advanced retrieval techniques
* Support for larger local LLMs

---

## Author

Built by **Abionyx21**
