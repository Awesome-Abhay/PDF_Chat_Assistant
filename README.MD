# PDF Chatbot using LangChain, Ollama, ChromaDB, and Streamlit

## Overview

PDF Chatbot is a Retrieval-Augmented Generation (RAG) application that allows users to upload PDF documents and ask questions about their contents in natural language.

The application extracts text from uploaded PDFs, converts the text into vector embeddings, stores them in a vector database, retrieves the most relevant document chunks for a user query, and uses a local Large Language Model (LLM) through Ollama to generate answers.

Unlike cloud-based solutions, this project runs completely on the local machine without requiring OpenAI or Gemini API credits.

---

## Features

* Upload PDF documents
* Extract and process PDF content
* Split large documents into manageable chunks
* Generate vector embeddings using Sentence Transformers
* Store embeddings in ChromaDB
* Retrieve relevant document sections using semantic search
* Generate context-aware answers using Llama 3.2 via Ollama
* Fully local execution
* No API costs
* Streamlit-based user interface

---

## Tech Stack

### Frontend

* Streamlit

### LLM Framework

* LangChain

### Local Language Model

* Ollama
* Llama 3.2

### Vector Database

* ChromaDB

### Embedding Model

* sentence-transformers/all-MiniLM-L6-v2

### PDF Processing

* PyPDF

---

## System Architecture

```text
User Uploads PDF
        │
        ▼
PDF Loader (PyPDFLoader)
        │
        ▼
Text Extraction
        │
        ▼
Text Chunking
        │
        ▼
Sentence Transformer Embeddings
        │
        ▼
Chroma Vector Store
        │
        ▼
User Question
        │
        ▼
Retriever (Semantic Search)
        │
        ▼
Relevant Chunks
        │
        ▼
Llama 3.2 (Ollama)
        │
        ▼
Generated Answer
```

---

## Project Structure

```text
pdf-chatbot/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
└── .venv/
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd pdf-chatbot
```

### Create Virtual Environment

```bash
py -3.11 -m venv .venv
```

### Activate Virtual Environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Install Ollama

Download and install Ollama from:

https://ollama.com

Verify installation:

```bash
ollama --version
```

---

## Download Llama 3.2 Model

```bash
ollama pull llama3.2
```

Verify:

```bash
ollama list
```

Expected output:

```text
NAME
llama3.2:latest
```

---

## Run the Application

```bash
streamlit run app.py
```

or

```bash
python -m streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## How It Works

### Step 1: Upload PDF

The user uploads a PDF file through the Streamlit interface.

```python
uploaded_file = st.file_uploader(
    "Upload PDF",
    type="pdf"
)
```

---

### Step 2: Extract PDF Text

LangChain's PyPDFLoader extracts text from every page.

```python
loader = PyPDFLoader(pdf_path)
docs = loader.load()
```

---

### Step 3: Split Text into Chunks

Large documents are divided into smaller chunks.

```python
RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)
```

This improves retrieval quality and allows efficient vector search.

---

### Step 4: Create Embeddings

Each text chunk is converted into a numerical vector representation.

```python
HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)
```

---

### Step 5: Store Embeddings in ChromaDB

The generated embeddings are stored in a vector database.

```python
Chroma.from_documents(
    documents=documents,
    embedding=embeddings
)
```

---

### Step 6: Semantic Search

When a question is asked:

```python
retriever = vector_store.as_retriever(
    search_kwargs={"k": 3}
)
```

The retriever finds the most relevant chunks based on semantic similarity.

---

### Step 7: Generate Answer

Relevant chunks are passed to the LLM.

```python
llm = ChatOllama(
    model="llama3.2",
    temperature=0.3
)
```

The model generates a response using only the retrieved context.

---

## Example Questions

* What is the main topic of this document?
* Summarize chapter 3.
* What are the key findings?
* Explain the conclusion.
* List important points discussed in the PDF.

---

## Current Limitations

* No chat history
* Recreates embeddings after each upload
* No citation of source pages
* Basic retrieval configuration
* Uses only top 3 chunks for retrieval
* No persistent vector database

---

## Future Improvements

* Persistent ChromaDB storage
* Chat history support
* Source page citations
* Better embedding models
* Hybrid search (keyword + vector search)
* Multiple PDF support
* Streaming responses
* Docker deployment
* Authentication and user management
* Cloud deployment

---

## Learning Outcomes

This project demonstrates:

* Retrieval-Augmented Generation (RAG)
* Vector Databases
* Semantic Search
* Local LLM Integration
* LangChain Framework
* Document Question Answering
* Streamlit Application Development
* Embedding Models
* ChromaDB Usage

---

## Author

**Abhay Agrawal**

B.Tech Computer Science Student

Interested in:

* Backend Engineering
* Data Engineering
* Cloud Computing
* Artificial Intelligence
* Retrieval-Augmented Generation (RAG)

---
