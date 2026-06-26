# Atlas AI — Local RAG & Vector Search Engine

Atlas AI is a C++-based vector search and Retrieval-Augmented Generation (RAG) system that demonstrates how modern AI retrieval systems work behind the scenes.

The project combines vector indexing, semantic search, document embeddings, and local Large Language Models (LLMs) through Ollama. It provides an interactive web interface for searching vectors, benchmarking algorithms, storing documents, and asking questions over custom knowledge bases.

---

## Overview

Modern AI applications such as chatbots, search engines, and AI assistants rely heavily on vector databases and semantic retrieval.

This project explores those concepts by implementing and comparing multiple search algorithms while integrating a complete Retrieval-Augmented Generation (RAG) workflow.

The goal of the project is to understand:

* Vector databases
* Approximate nearest neighbor search
* Semantic search
* Document embeddings
* Retrieval-Augmented Generation (RAG)
* Local AI model integration

---

## Features

### Vector Search

* HNSW (Hierarchical Navigable Small World)
* KD-Tree Search
* Brute Force Search
* K-Nearest Neighbor Retrieval
* Real-time Search Benchmarking

### Distance Metrics

* Cosine Similarity
* Euclidean Distance
* Manhattan Distance

### Document Intelligence

* Document Embedding Generation
* Automatic Text Chunking
* Semantic Retrieval
* Knowledge Base Creation

### Retrieval-Augmented Generation (RAG)

* Ask questions about uploaded documents
* Context-aware responses
* Local LLM inference through Ollama
* Retrieval transparency

### Visualization

* PCA-based vector projection
* Interactive scatter plot
* Search result highlighting
* Semantic cluster visualization

### REST API

* Insert vectors
* Delete vectors
* Search vectors
* Benchmark algorithms
* Store documents
* Query documents

---

## Tech Stack

### Backend

* C++
* REST API
* cpp-httplib

### Algorithms

* HNSW
* KD-Tree
* Brute Force Search
* KNN Search

### AI Components

* Ollama
* nomic-embed-text
* llama3.2
* Vector Embeddings
* RAG Pipeline

### Frontend

* HTML
* CSS
* JavaScript

---

## System Workflow

```text
User Query
    │
    ▼
Embedding Model
    │
    ▼
Vector Representation
    │
    ▼
Vector Search Engine
(HNSW / KD-Tree / Brute Force)
    │
    ▼
Top-K Results
    │
    ▼
Retrieved Context
    │
    ▼
LLM Generation
    │
    ▼
Response
```

---

## Search Algorithms

### HNSW

Hierarchical Navigable Small World (HNSW) is a graph-based approximate nearest neighbor search algorithm widely used in vector databases.

Advantages:

* Fast retrieval
* Scalable indexing
* Logarithmic search complexity
* Suitable for high-dimensional embeddings

### KD-Tree

KD-Tree is a space-partitioning data structure used for exact nearest-neighbor search.

Advantages:

* Efficient in lower dimensions
* Exact results
* Easy to benchmark against other methods

### Brute Force

Checks every vector in the dataset.

Advantages:

* Exact results
* Simple baseline implementation

---

## Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Assistant.git
cd AI-Assistant
```

### Install Ollama

Install Ollama and download the required models:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2
```

### Compile

```bash
g++ -std=c++17 -O2 main.cpp -o atlas_ai -lws2_32
```

### Run

```bash
./atlas_ai
```

Open:

```text
http://localhost:8080
```

---

## Project Structure

```text
AI-Assistant/
│
├── main.cpp
├── httplib.h
├── index.html
├── README.md
│
└── assets/
```

---

## Learning Outcomes

Through this project, I explored:

* Vector databases
* Semantic search systems
* Approximate nearest neighbor algorithms
* Retrieval-Augmented Generation (RAG)
* Local LLM deployment
* Backend development in C++
* REST API design
* Interactive data visualization

---

## Future Improvements

* PDF Upload Support
* Persistent Storage
* Hybrid Search (Keyword + Vector)
* Chat History
* User Authentication
* Multiple Embedding Models
* Conversation Memory
* Improved Benchmark Dashboard

---

## Screenshots

### Search Interface

![Search Interface](assets/search.png)

### Document Embedding

![Document Embedding](assets/documents.png)

---

## License

This project is intended for learning, experimentation, and understanding modern vector search and Retrieval-Augmented Generation systems.
