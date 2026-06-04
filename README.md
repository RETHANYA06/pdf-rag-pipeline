# PDF RAG Pipeline

A simple Retrieval-Augmented Generation (RAG) pipeline built using LangChain, Hugging Face Embeddings, and FAISS.

## Features

* Load PDF documents using PyPDFLoader
* Split text into smaller chunks
* Generate embeddings using Hugging Face models
* Store embeddings in FAISS Vector Database
* Perform similarity search on PDF content

## Technologies Used

* Python
* LangChain
* PyPDFLoader
* Hugging Face Embeddings
* FAISS
* Sentence Transformers

## Project Workflow

1. Load PDF document
2. Split text into chunks
3. Generate vector embeddings
4. Store vectors in FAISS
5. Retrieve relevant chunks using similarity search

## How to Run

```bash
pip install -r requirements.txt
python app.py
```

## Author

Rethanya V
BE Computer Science Engineering
