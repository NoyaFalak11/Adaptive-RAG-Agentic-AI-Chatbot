<div align="center">

# 🚀 Adaptive RAG – Agentic AI Chatbot

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-orange?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-LLM_Framework-blue?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector_Database-purple?style=for-the-badge)

### Intelligent Agentic Retrieval-Augmented Generation (RAG) Chatbot using LangGraph, FastAPI and Qdrant

</div>

---

# 📌 Project Overview

Adaptive RAG is an intelligent Retrieval-Augmented Generation (RAG) chatbot that combines Large Language Models, vector databases, and agentic workflows to answer user queries accurately and efficiently.

Unlike traditional RAG systems that always follow a fixed retrieval pipeline, this project dynamically determines the best strategy for answering each query. Depending on the user's request, the system can retrieve information from uploaded documents, answer using general LLM knowledge, or perform real-time web search.

The complete workflow is orchestrated using **LangGraph**, enabling multiple AI agents to collaborate during query processing.

---

# 🎯 Project Objectives

- Build an intelligent Agentic RAG system.
- Implement adaptive query routing.
- Enable semantic document retrieval using vector embeddings.
- Integrate real-time web search for dynamic information.
- Maintain conversation history using MongoDB.
- Provide an interactive web interface for document-based question answering.

---

# ✨ Key Features

## 🧠 Intelligent Query Routing

The chatbot automatically identifies the most suitable processing pipeline based on the user's query.

Supported query categories include:

- Document-based Questions
- General Knowledge Questions
- Real-Time Web Search Queries

---

## 📄 Document Understanding

- PDF Upload Support
- Text File Upload
- Automatic Document Chunking
- Embedding Generation
- Semantic Search

---

## 🔍 Vector Retrieval

The project uses **Qdrant Vector Database** for storing document embeddings and retrieving relevant information using similarity search.

Features include:

- High-speed vector search
- Embedding storage
- Semantic retrieval
- Context-aware document lookup

---

## 🤖 Agentic Workflow

The chatbot is built using **LangGraph**, allowing multiple specialized agents to collaborate during query execution.

Agents perform tasks such as:

- Query Analysis
- Query Classification
- Document Retrieval
- Relevance Checking
- Query Rewriting
- Response Generation
- Web Search

---

## 💬 Conversation Memory

The application maintains conversation history using MongoDB, enabling context-aware interactions across multiple user sessions.

---

## 🌐 Web Interface

The project provides an interactive interface where users can:

- Upload documents
- Start conversations
- Ask document-related questions
- Receive AI-generated responses

---

# ⚙️ System Workflow

```text
                 User Query
                      │
                      ▼
             Query Analysis Agent
                      │
                      ▼
          Intelligent Query Classification
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
    Document      General LLM   Web Search
     Retrieval      Response      Agent
          │            │            │
          └────────────┼────────────┘
                       ▼
              Response Generation
                       │
                       ▼
                 Final AI Response
```

---

# 🏗️ Architecture

The overall system consists of the following components.

```
User
 │
 ▼
Streamlit Interface
 │
 ▼
FastAPI Backend
 │
 ▼
LangGraph Workflow
 │
 ├── Query Analyzer
 ├── Query Router
 ├── Retriever
 ├── Relevance Grader
 ├── Query Rewriter
 ├── Web Search
 └── Response Generator
 │
 ▼
Large Language Model
 │
 ▼
Final Response
```

---

# 🧩 Core Components

| Component | Purpose |
|------------|---------|
| Streamlit | User Interface |
| FastAPI | Backend API |
| LangGraph | Workflow Orchestration |
| LangChain | LLM Framework |
| OpenAI | Language Model |
| Qdrant | Vector Database |
| MongoDB | Chat History Storage |
| Tavily | Real-Time Web Search |

---

# 📚 Adaptive Query Pipeline

The chatbot intelligently chooses one of the following execution paths.

### 📄 Document Retrieval

Used when the answer exists inside uploaded documents.

```
User Query
     │
Retriever
     │
Vector Search
     │
Relevant Documents
     │
LLM
     │
Answer
```

---

### 🌍 Web Search

Used for recent or external information.

```
User Query
     │
Web Search
     │
Retrieved Results
     │
LLM
     │
Answer
```

---

### 🧠 General Knowledge

Used for questions that do not require document retrieval or web search.

```
User Query
     │
General LLM
     │
Answer
```

---

# 🚀 Main Capabilities

- Adaptive Retrieval-Augmented Generation
- Agentic AI Workflow
- Semantic Search
- Document Question Answering
- Multi-Agent Collaboration
- Query Optimization
- Response Verification
- Chat History Management
- REST API Integration
- Interactive Web Interface

---

# 📂 Project Structure

```text
Adaptive-RAG/
│
├── src/
│   ├── api/
│   ├── config/
│   ├── core/
│   ├── db/
│   ├── llms/
│   ├── memory/
│   ├── models/
│   ├── rag/
│   ├── tools/
│   └── main.py
│
├── streamlit_app/
│   ├── pages/
│   ├── utils/
│   └── home.py
│
├── requirements.txt
├── README.md
└── documentation files
```

---

# 🛠️ Technologies Used

| Category | Technology |
|-----------|------------|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Frontend | Streamlit |
| LLM Framework | LangChain |
| Workflow Engine | LangGraph |
| Vector Database | Qdrant |
| Database | MongoDB |
| LLM | OpenAI GPT Models |
| Web Search | Tavily Search |
| Data Validation | Pydantic |

---

# 🧠 LangGraph Workflow

The complete RAG pipeline is implemented using LangGraph where every task is handled by an individual node.

### Workflow Nodes

| Node | Purpose |
|------|---------|
| Query Analysis | Understands the user query |
| Query Classification | Determines query type |
| Retriever | Retrieves relevant document chunks |
| Relevance Grader | Filters irrelevant documents |
| Query Rewriter | Improves retrieval quality |
| Web Search | Retrieves live information |
| Response Generator | Produces the final answer |

---

# 🔄 Query Routing Logic

The chatbot first determines the category of every user query.

### 📄 Index Route

Selected when information exists inside uploaded documents.

```
User Query
      │
      ▼
Vector Search
      │
Relevant Documents
      │
      ▼
LLM Response
```

---

### 🧠 General Route

Used for questions that can be answered without retrieval.

```
User Query
      │
General LLM
      │
Answer
```

---

### 🌍 Search Route

Used for questions requiring recent or external information.

```
User Query
      │
Tavily Search
      │
Search Results
      │
LLM
      │
Answer
```

---

# 💾 Document Processing Pipeline

Uploaded documents go through multiple processing stages before becoming searchable.

```
PDF / TXT
     │
     ▼
Document Loader
     │
     ▼
Text Chunking
     │
     ▼
Embedding Generation
     │
     ▼
Qdrant Vector Store
     │
     ▼
Semantic Retrieval
```

---

# 📑 Supported File Formats

- PDF
- TXT

---

# 📊 API Overview

The backend exposes REST APIs for interacting with the chatbot.

### Document Upload

```
POST /rag/documents/upload
```

Purpose:

- Upload documents
- Generate embeddings
- Store vectors inside Qdrant

---

### Chat Endpoint

```
POST /rag/query
```

Purpose:

- Accept user query
- Execute adaptive RAG pipeline
- Return AI-generated response

---

# 🔍 Key Functionalities

### Intelligent Query Classification

Automatically identifies whether the query should be answered using:

- Uploaded documents
- General LLM knowledge
- Real-time web search

---

### Semantic Retrieval

Instead of keyword matching, the chatbot performs embedding-based semantic similarity search.

---

### Query Optimization

If retrieved information is insufficient, the system automatically rewrites the query for better retrieval performance.

---

### Response Verification

Retrieved context is evaluated before generating the final response to improve answer quality.

---

# 🚀 Features

- Adaptive RAG
- Agentic AI Workflow
- Document Upload
- PDF Processing
- Semantic Search
- Query Rewriting
- Response Verification
- Chat History
- FastAPI Backend
- Streamlit Frontend
- REST API
- Vector Database Integration
- Multi-Agent Pipeline
- Context-Aware Responses

---

# 💼 Skills Demonstrated

- Generative AI
- Retrieval-Augmented Generation (RAG)
- Agentic AI
- Large Language Models
- LangChain
- LangGraph
- Prompt Engineering
- Vector Databases
- Semantic Search
- API Development
- Backend Development
- FastAPI
- Streamlit
- MongoDB
- Qdrant
- OpenAI API Integration
