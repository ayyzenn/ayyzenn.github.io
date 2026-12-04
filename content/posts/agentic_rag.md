---
title: "Agentic RAG: My Multi-Agent Setup with Gemini and ChromaDB"
description: "How I built a three-agent RAG system with Gemini and ChromaDB that starts simple and escalates to HyDE and query decomposition."
author: "Saad"
date: 2025-10-29
tags: ["rag", "ai-agents", "multi-agent", "gemini", "chromadb", "python"]
categories: ["AI-ML"]
---
## What I Built

Basic RAG retrieves docs and generates an answer. I wanted something smarter — a system that picks the right strategy and retries with heavier techniques when the first answer isn't good enough.

This project uses **three agents**:

- **Router Agent** — reads the question and checks answer quality
- **Basic Generator Agent** — fast retrieval for simple questions
- **Advanced Generator Agent** — uses heavier techniques for hard questions

The system tries the fast path first. If the answer is weak, it automatically switches to advanced methods like query decomposition, HyDE, and multi-query retrieval.

> **Key idea:** Start simple, escalate only when needed — faster for easy questions, stronger for hard ones.

---

## Architecture Deep Dive

The system follows a sophisticated multi-agent workflow:

```text
User Query
    ↓
Router Agent (evaluates query complexity & routes)
    ↓
Basic Generator Agent (fast, simple retrieval)
    ↓
Router Agent (evaluates answer quality)
    ↓ (if insufficient)
Advanced Generator Agent
    ├── Query Decomposition
    ├── HyDE (Hypothetical Document Embeddings)
    └── Multi-Query Retrieval
    ↓
Final Answer
```

### Agent Responsibilities

| Agent | Purpose | Techniques |
|-------|---------|------------|
| **Router Agent** | Query analysis, quality evaluation, routing decisions | LLM-based evaluation, confidence scoring |
| **Basic Generator** | Fast retrieval for simple queries | Standard vector similarity search |
| **Advanced Generator** | Complex query handling | Query decomposition, HyDE, multi-query retrieval |

---

## Quick Setup

### Prerequisites

```text
Python 3.9+
4GB+ RAM (for embeddings and model processing)
Google Gemini API key
```

Check your Python version:

```bash
python --version
```

You can get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

### Installation

```bash
# Clone and setup
git clone https://github.com/ayyzenn/agentic_rag.git
cd agentic_rag

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

> [!NOTE]
> `requirements.txt` pulls in PyTorch and `sentence-transformers`, so the install is large. On the first run, the `all-MiniLM-L6-v2` embedding model is also downloaded once.

### Configuration

Create a `.env` file in the project root (next to `agentic_rag.py`) with your Gemini API key:

```bash
echo "GEMINI_API_KEY=YOUR_API_KEY" > .env
```

Keep `.env` out of Git so the key is never pushed.

### Running the System

```bash
python agentic_rag.py
```

On startup it reads the `.txt` files in `docs/`, chunks them, and stores them in ChromaDB. When you see `System ready!`, it works. Type `quit` to exit.

Choose your output mode:
- **silent**: Shows only the final answer
- **verbose**: Shows routing decisions and agent usage (default)
- **debug**: Shows all steps, evaluations, and detailed reasoning

---

## Advanced RAG Techniques Explained

### 1. Query Decomposition

Complex queries are automatically broken down into simpler sub-queries for better retrieval coverage.

```text
# Example transformation
Original: "Compare AI applications in healthcare versus finance"

Decomposed:
├── "AI applications in healthcare"
├── "AI applications in finance" 
└── Synthesized comparison
```

**Benefits:**
- Better handling of multi-part questions
- More comprehensive document retrieval
- Structured approach to complex topics

### 2. HyDE (Hypothetical Document Embeddings)

Generates a hypothetical "ideal answer" first, then uses its embedding to find similar real documents.

```text
# HyDE Process
1. Generate hypothetical answer using LLM
2. Embed the hypothetical answer
3. Search for documents similar to hypothetical answer
4. Generate grounded answer from real documents
```

**Benefits:**
- More focused retrieval
- Better semantic matching
- Improved relevance for abstract queries

### 3. Multi-Query Retrieval

Creates multiple phrasings of the query to capture different perspectives and improve retrieval coverage.

```text
# Example query variations
Original: "How is AI used in medicine?"

Variations:
├── "Medical AI applications"
├── "Artificial intelligence healthcare use cases"
└── "AI technologies in clinical settings"
```

**Benefits:**
- Captures different semantic angles
- Improves recall for diverse document styles
- Reduces dependency on exact keyword matching

---

## Usage Examples

### Simple Query (Basic Generator)

```text
Ask your question: What is AI in healthcare?

[Router] → Using Basic Generator Agent
[Basic] Retrieved 3 chunks
[Basic] Generated answer in 3.2s

Answer: AI in healthcare refers to artificial intelligence technologies 
used to improve patient care, diagnosis, and treatment...
```

### Complex Query (Advanced Generator)

```text
Ask your question: Compare and contrast AI applications in healthcare 
versus finance, including specific use cases and challenges.

[Router] → Using Basic Generator Agent
[Basic] Retrieved 3 chunks
[Router] Evaluating answer... Insufficient depth
[Router] → Using Advanced Generator Agent

[Advanced/Decomposition] Generated 3 sub-queries
[Advanced/HyDE] Generated hypothetical answer
[Advanced/Multi-Query] Generated 4 query variations
[Advanced] Combined 12 unique chunks
[Advanced] Final answer generated in 15.7s

Answer: [Comprehensive comparison with specific examples, 
use cases, benefits, and challenges for both domains]
```

---

## System Configuration

### Core Settings (config.py)

These are the main settings in `config.py` (trimmed):

```python
# Model Configuration
GEMINI_MODEL = "gemini-2.5-flash"

AGENT_CONFIG = {
    "temperature": 0.7,
    "max_output_tokens": 2048,
}

# Vector Store
VECTOR_STORE_CONFIG = {
    "collection_name": "knowledge_base",
    "embedding_model": "all-MiniLM-L6-v2",
}

# Retrieval Settings
BASIC_GENERATOR_CONFIG = {
    "n_results": 3,  # chunks retrieved by the basic agent
}

# Chunking Configuration
CHUNK_CONFIG = {
    "max_words": 100,
    "overlap_words": 20,
}

# Evaluation Thresholds
EVALUATION_CONFIG = {
    "min_confidence_score": 0.6,
    "min_completeness_score": 0.7,
}
```

### Adding Custom Documents

```text
# Simply add .txt files to the docs/ directory
docs/
├── about_me.txt
├── education.txt
├── finance.txt
├── healthcare.txt
└── your_custom_document.txt  # Automatically processed
```

The ChromaDB collection is kept in memory, so it is rebuilt from `docs/` every time you start the script. Just restart it after adding new files.

---

## Quality Evaluation System

The Router Agent uses sophisticated LLM-based evaluation to assess answer quality:

### Evaluation Criteria

| Metric | Description | Weight |
|--------|-------------|--------|
| **Completeness** | Does the answer fully address all parts of the question? | 40% |
| **Relevance** | Is the answer relevant and on-topic? | 30% |
| **Confidence** | How confident is the system in the answer? | 20% |
| **Coherence** | Is the answer well-structured and logical? | 10% |

### Escalation Logic

```python
# Simplified logic
if answer_quality < QUALITY_THRESHOLD:
    # Escalate to Advanced Generator
    advanced_response = advanced_generator.generate(query)
    return advanced_response
else:
    return basic_response
```

---

## Rough Performance

### Response Times

| Query Type | Basic Generator | Advanced Generator |
|------------|----------------|-------------------|
| Simple factual | 2-4 seconds | N/A |
| Complex analytical | N/A | 10-20 seconds |
| Multi-part comparison | N/A | 15-25 seconds |

### Resource Usage

- **Memory**: ~2-3GB (embeddings + models)
- **Storage**: ~500MB (vector store + documents)
- **CPU**: Moderate during inference, low at rest

---

## Extending the System

### Adding New Agents

```python
from agents.base_agent import BaseAgent

class CustomAgent(BaseAgent):
    def __init__(self, config):
        super().__init__(config)
        # Custom initialization
    
    def generate(self, query, context=None):
        # Custom generation logic
        return response
```

### Custom Retrieval Techniques

```python
class CustomRetriever:
    def retrieve(self, query, k=5):
        # Implement custom retrieval logic
        return documents
```

### Integration with Other Vector Stores

```python
# Example: Pinecone integration
from pinecone import Pinecone

class PineconeVectorStore:
    def __init__(self, api_key, index_name):
        self.pc = Pinecone(api_key=api_key)
        self.index = self.pc.Index(index_name)
```

---

## Workflow Example

Here's a detailed trace of how the system handles a complex query:

```text
Query: "What are the ethical implications of AI in healthcare and finance?"

Step 1: Router Analysis
├── Query complexity: HIGH
├── Multi-domain: YES
├── Requires comparison: YES
└── Route: Basic Generator (initial attempt)

Step 2: Basic Generation
├── Retrieved chunks: 3
├── Generated answer: Basic overview
└── Quality score: 0.65 (below threshold)

Step 3: Router Re-evaluation
├── Answer completeness: INSUFFICIENT
├── Missing ethical depth: YES
└── Route: Advanced Generator

Step 4: Advanced Generation
├── Query Decomposition:
│   ├── "Ethical implications of AI in healthcare"
│   ├── "Ethical implications of AI in finance"
│   └── "Comparative ethical analysis"
├── HyDE Generation:
│   └── Generated hypothetical comprehensive answer
├── Multi-Query Retrieval:
│   ├── "AI ethics healthcare medical"
│   ├── "Financial AI ethical concerns"
│   ├── "Healthcare AI bias privacy"
│   └── "Algorithmic fairness finance"
└── Combined 15 unique chunks

Step 5: Final Synthesis
├── Integrated multi-domain insights
├── Addressed ethical frameworks
├── Provided specific examples
└── Quality score: 0.91 (excellent)

Result: Comprehensive ethical analysis delivered
```

---

## Future Enhancements

### Planned Features

- [ ] **Web Interface**: Gradio/Streamlit dashboard
- [ ] **Multi-modal Support**: Images, tables, PDFs
- [ ] **Conversation Memory**: Context-aware follow-ups
- [ ] **Streaming Responses**: Real-time answer generation
- [ ] **Custom Evaluation Models**: Fine-tuned quality assessment
- [ ] **RAG-Fusion Integration**: Additional retrieval techniques

### Advanced Capabilities

- [ ] **Agent Learning**: Adaptive routing based on success patterns
- [ ] **Dynamic Chunking**: Context-aware document segmentation
- [ ] **Multi-language Support**: Cross-lingual retrieval and generation
- [ ] **Federated Search**: Multiple vector store integration

---

## Summary

| Component | Purpose | Key Benefits |
|-----------|---------|--------------|
| **Router Agent** | Query analysis and routing | Intelligent decision-making, quality assurance |
| **Basic Generator** | Fast simple retrieval | Speed optimization, resource efficiency |
| **Advanced Generator** | Complex query handling | Comprehensive answers, advanced techniques |
| **Quality Evaluator** | Answer assessment | Automatic escalation, quality assurance |
| **Vector Store** | Document storage/retrieval | Fast semantic search, scalable storage |

---

## Key Takeaways

* **Agentic RAG** transforms static pipelines into intelligent, adaptive systems
* **Multi-agent architecture** provides both speed and sophistication
* **Automatic escalation** ensures optimal resource usage
* **Advanced techniques** handle complex, multi-part queries effectively
* **Quality-driven approach** maintains high answer standards
* **Modular design** enables easy customization and extension

The system demonstrates how autonomous agents can collaborate to provide superior RAG performance, automatically adapting their approach based on query complexity and answer quality requirements.

---

**References:**

* [Agentic RAG GitHub Repository](https://github.com/ayyzenn/agentic_rag)
* [Google Gemini API Documentation](https://ai.google.dev/docs)
* [ChromaDB Documentation](https://docs.trychroma.com/)
* [Sentence Transformers](https://www.sbert.net/)
