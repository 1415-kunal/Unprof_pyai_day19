# 📚 Day 19 – RAG (Retrieval-Augmented Generation) Architecture

> Phase 3 – LLM & RAG Core | 100 Days of Machine Learning

## 📖 Project Overview

This project provides a detailed explanation of the **Retrieval-Augmented Generation (RAG)** architecture, which powers modern AI assistants capable of answering questions using external knowledge sources such as PDFs, documents, websites, and databases.

The documentation explains the complete RAG workflow, from data ingestion to response generation, along with a professional pipeline diagram and end-to-end pseudo-code.

---

## 🎯 Objectives

- Understand the architecture of Retrieval-Augmented Generation (RAG)
- Learn why RAG is used instead of relying solely on an LLM
- Study the complete ingestion and query pipelines
- Understand how vector databases enable semantic search
- Learn how retrieved context improves LLM responses

---

## 🧠 What is RAG?

**Retrieval-Augmented Generation (RAG)** is an AI architecture that combines:

- 🔍 **Retriever** – Finds relevant information from external knowledge sources.
- 🤖 **Generator (LLM)** – Generates accurate answers using the retrieved context.

Instead of relying only on pre-trained knowledge, RAG retrieves relevant information before generating a response, making answers more accurate, up-to-date, and trustworthy.

---

# 🏗️ RAG Architecture

```
                    User Query
                         │
                         ▼
              Query Embedding
                         │
                         ▼
            Vector Database (FAISS)
                         │
                         ▼
           Retrieve Top-K Chunks
                         │
                         ▼
      Prompt = Query + Retrieved Context
                         │
                         ▼
             Large Language Model
                         │
                         ▼
                  Final Answer
```

---

# 📂 Ingestion Pipeline (Offline)

```
Raw Documents
      │
      ▼
Data Ingestion
      │
      ▼
Text Cleaning
      │
      ▼
Text Chunking
      │
      ▼
Embedding Generation
      │
      ▼
Store Embeddings in FAISS
```

---

# ⚡ Query Pipeline (Real-Time)

```
User Question
      │
      ▼
Query Embedding
      │
      ▼
Similarity Search (FAISS)
      │
      ▼
Retrieve Top-K Chunks
      │
      ▼
Prompt Construction
      │
      ▼
Large Language Model
      │
      ▼
Grounded Response
```

---

# 📚 Topics Covered

- What is RAG?
- Why RAG?
- Data Ingestion
- Text Chunking
- Embedding Generation
- Vector Database (FAISS)
- Retriever
- Similarity Search
- Prompt Construction
- LLM Response Generation
- End-to-End RAG Workflow
- Pseudo-code Implementation

---

# 🔄 RAG Workflow

1. Load documents
2. Clean the text
3. Split documents into chunks
4. Generate embeddings
5. Store embeddings in FAISS
6. Convert the user query into an embedding
7. Retrieve the most relevant chunks
8. Combine retrieved context with the query
9. Generate the final answer using the LLM

---

# 🛠 Technologies & Concepts

- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- Semantic Search
- FAISS
- Similarity Search
- Large Language Models (LLMs)
- Prompt Engineering

---

# 📁 Project Structure

```
Day19-RAG-Architecture/
│
├── README.md
├── RAG_Architecture_Day19.pdf
├── rag_pipeline.png
└── pseudocode.py
```

---

# 💼 Real-World Applications

- 📄 Chat with PDFs
- 🏢 Enterprise Knowledge Assistants
- ⚖️ Legal Document Search
- 🏥 Medical AI Assistants
- 🎓 Educational Chatbots
- 🛍 Customer Support Bots
- 📚 Research Assistants

---

# 🚀 Key Takeaways

- RAG combines retrieval and generation for more accurate AI responses.
- Documents are converted into vector embeddings for semantic search.
- FAISS enables efficient similarity search over large collections of vectors.
- Retrieved context is added to the prompt before sending it to the LLM.
- RAG reduces hallucinations and allows AI to answer questions using custom knowledge.

---

# 📖 Learning Outcome

After completing this project, I gained an understanding of:

- The complete RAG architecture
- Offline ingestion and online query pipelines
- Text chunking strategies
- Embedding generation
- Vector databases (FAISS)
- Semantic retrieval
- Prompt augmentation
- Grounded response generation using LLMs

---

## 👨‍💻 Author

**Kunal Walunj**

B.Tech (AI & Data Science)

Aspiring AI/ML Engineer

---

⭐ If you found this project helpful, consider giving it a star!