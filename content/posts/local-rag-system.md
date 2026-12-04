---
title: "Local RAG with Ollama and ChromaDB: Running AI Offline"
description: "How I built an offline RAG chatbot over my own text files with Ollama, ChromaDB, and sentence-transformers."
author: "Saad"
date: 2025-06-29
tags: ["rag", "llm", "ollama", "chromadb", "vector-db", "python"]
categories: ["AI-ML"]
---
## Why I Built This

I wanted a chatbot that answers questions from **my own documents** — without sending data to a cloud API. This RAG setup runs fully offline with **Ollama** and **ChromaDB** on my machine.

- **Privacy** — your data stays on your machine
- **No API costs** — no usage fees or rate limits
- **Speed** — no network delay for each query
- **Control** — you choose what goes into the knowledge base
- **Offline use** — works without internet after setup

---

## Architecture Overview

My local RAG system consists of four main components:

| Component               | Purpose                        | Technology            |
| ----------------------- | ------------------------------ | --------------------- |
| **Document Processing** | Clean and chunk text documents | Python + Regex        |
| **Vector Store**        | Store and search embeddings    | ChromaDB              |
| **Embeddings**          | Convert text to vectors        | sentence-transformers |
| **LLM Generation**      | Generate responses             | Ollama + Llama3.1     |

### How It Works

```text
Documents → Preprocessing → Embeddings → ChromaDB Storage
                                             ↓
User Query → Query Embedding → Vector Search → Context Retrieval
                                             ↓
Context + Query → Ollama LLM → Generated Response
```

---

## Technical Implementation

### Prerequisites

Before starting, ensure you have:

- Python 3.9+
- [Ollama](https://ollama.com) installed with the `llama3.1` model
- A virtual environment set up

**Install Ollama:**

Arch Linux:

```bash
sudo pacman -S ollama
sudo systemctl enable --now ollama
```

Ubuntu (the script also sets up the `ollama` service):

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Pull the model and check that it answers:

```bash
ollama pull llama3.1
ollama run llama3.1 "Say hello"
```

### Dependencies

Create a project folder, then create and activate a virtual environment:

```bash
mkdir -p rag/docs
cd rag

python -m venv venv
source venv/bin/activate
```

Install the packages:

```bash
pip install "chromadb>=0.4.0" "sentence-transformers>=2.0.0" "numpy>=1.21.0" "torch>=1.9.0"
```

> [!NOTE]
> Keep the quotes around each package. Without them, the shell treats `>` as a redirect and creates files named `=0.4.0` and so on.

### Project Structure

Put your `.txt` files in `docs/`. The two Python files are shown in the next sections.

```text
rag/
├── docs/
│   ├── about_me.txt      # Personal information
│   ├── education.txt     # AI in education knowledge
│   ├── finance.txt       # AI in finance knowledge
│   └── healthcare.txt    # AI in healthcare knowledge
├── preprocess.py         # Document preprocessing
├── rag_local_ollama.py   # Main RAG system
└── requirements.txt      # Dependencies
```

---

## Document Preprocessing

The preprocessing pipeline in `preprocess.py` handles document cleaning and chunking:

```python
import os
import re

def clean_text(text):
    # Remove HTML tags and normalize whitespace
    text = re.sub(r'<[^>]+>', '', text)
    text = re.sub(r'\s+', ' ', text).strip()
    return text

def chunk_text(text, max_words=100):
    # Split into manageable chunks for embeddings
    words = text.split()
    return [' '.join(words[i:i+max_words]) 
            for i in range(0, len(words), max_words)]

def preprocess_documents(doc_folder):
    all_chunks = []
    for filename in sorted(os.listdir(doc_folder)):
        if filename.endswith(".txt"):
            # Process each document
            path = os.path.join(doc_folder, filename)
            with open(path, 'r', encoding='utf-8') as f:
                raw = f.read()
                cleaned = clean_text(raw)
                chunks = chunk_text(cleaned)
                all_chunks.extend(chunks)
    return all_chunks
```

---

## Vector Database Setup

Using ChromaDB for efficient similarity search. This part lives in `rag_local_ollama.py`:

```python
import chromadb
from chromadb.config import Settings
from sentence_transformers import SentenceTransformer
from preprocess import preprocess_documents

# Load and chunk the .txt files from docs/
documents = preprocess_documents("docs")

# Initialize ChromaDB (disable telemetry for privacy)
client = chromadb.Client(Settings(anonymized_telemetry=False))
collection = client.get_or_create_collection(name="my_knowledge")

# Initialize embedding model
model = SentenceTransformer("all-MiniLM-L6-v2")

# Store documents with embeddings
for i, doc in enumerate(documents):
    embedding = model.encode(doc).tolist()
    collection.add(
        documents=[doc], 
        ids=[str(i)], 
        embeddings=[embedding]
    )
```

---

## Query Processing & LLM Integration

The main RAG pipeline handles user queries. This goes at the end of the same `rag_local_ollama.py` file:

```python
import subprocess

# Process user query
query = input("Ask your question: ")
query_embed = model.encode(query).tolist()

# Retrieve relevant context
results = collection.query(
    query_embeddings=[query_embed], 
    n_results=2
)
contexts = results['documents'][0]
context = "\n".join(contexts)

# Build prompt for Ollama
prompt = f"""Answer the following question using only the information in the context. Be concise and factual.

Context:
{context}

Question:
{query}

Answer:"""

# Generate response using Ollama
result = subprocess.run(
    ["ollama", "run", "llama3.1"],
    input=prompt,
    capture_output=True,
    text=True
)

print("\nLLM Response:")
print(result.stdout.strip())
```

### Running It

Make sure Ollama is running, then start the script from the `rag/` folder:

```bash
python rag_local_ollama.py
```

The first run downloads the `all-MiniLM-L6-v2` embedding model, so it takes a bit longer. After that, type your question at the `Ask your question:` prompt.

---

## Knowledge Base Content

My system includes curated information about:

### **Personal Background**
- **Name**: Saad Ahmad
- **Location**: Khyber Pakhtunkhwa, Pakistan
- **Focus**: AI agents and intelligent systems
- **Skills**: Python, ChromaDB, sentence-transformers, Ollama

### **AI in Education**
- Personalized learning platforms
- Adaptive learning systems
- AI-powered tutoring
- Administrative automation
- Predictive analytics

### **AI in Finance**
- Algorithmic trading
- Fraud detection
- Credit scoring and risk assessment
- Robo-advisors
- RegTech & compliance

### **AI in Healthcare**
- Medical imaging and diagnostics
- Predictive analytics
- Drug discovery
- Virtual health assistants
- Personalized treatment

---

## Testing the System

### Example Queries

**Personal Information:**
```text
Query: "What is Saad Ahmad's location and background?"
Response: "Saad Ahmad's location is DIKhan, Khyber Pakhtunkhwa, Pakistan. 
His background includes being a passionate learner focused on building 
AI agents and intelligent systems..."
```

**Domain Knowledge:**
```text
Query: "How is AI being used in healthcare?"
Response: "AI is revolutionizing healthcare through medical imaging 
for diagnostics, predictive analytics for disease onset, drug discovery 
acceleration, and personalized treatment plans..."
```

---

## Performance Insights

### **What Works Well**
- **Fast Response Times**: Local processing eliminates network latency
- **Accurate Retrieval**: Semantic search finds relevant context effectively
- **Privacy Maintained**: No data ever leaves the local system
- **Cost Effective**: Zero ongoing operational costs

### **Areas for Improvement**
- **Chunk Size Optimization**: Experiment with different chunk sizes
- **Advanced Embeddings**: Try domain-specific embedding models
- **Query Expansion**: Implement query reformulation techniques
- **Caching**: Add response caching for repeated queries

---

## Future Enhancements

### **Planned Upgrades**
1. **LangChain Integration**: More sophisticated prompt management
2. **Multi-Modal Support**: Add image and document processing
3. **Real-time Updates**: Dynamic knowledge base updates
4. **Advanced Chunking**: Semantic chunking strategies
5. **Evaluation Metrics**: Implement RAG evaluation framework

### **Integration Possibilities**
- **Slack Bot**: Deploy as a company knowledge assistant
- **Web Interface**: Build a user-friendly web dashboard
- **API Service**: Create REST API for external applications
- **Voice Interface**: Add speech-to-text capabilities

---

## Technical Specifications

### **System Requirements**
- **RAM**: 8GB+ (for model loading)
- **Storage**: 5GB+ (for models and embeddings)
- **CPU**: Multi-core recommended
- **GPU**: Optional (speeds up embedding generation)

### **Model Details**
- **LLM**: Llama3.1 (4.9GB)
- **Embeddings**: all-MiniLM-L6-v2 (80MB)
- **Vector DB**: ChromaDB (lightweight, embedded)

---

## Conclusion

This local RAG system demonstrates that powerful AI applications don't require cloud dependencies or expensive APIs. With open-source tools like Ollama, ChromaDB, and sentence-transformers, you can build sophisticated knowledge systems that respect privacy while delivering excellent performance.

The combination of retrieval-augmented generation with local processing opens up new possibilities for personalized AI assistants, company knowledge bases, and privacy-focused applications.

---

### **Source Code**
The complete implementation is available on [GitHub](https://github.com/ayyzenn/local-rag-ollama), including all preprocessing scripts, the main RAG pipeline, and sample documents for testing.

*Happy building!* 
