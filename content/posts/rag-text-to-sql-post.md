---
title: "RAG Text-to-SQL: Asking My Database Questions in Plain English"
description: "My local text-to-SQL agent with LangChain, Ollama, and ChromaDB that answers plain English questions about the Chinook database."
author: "Saad"
date: 2025-10-25
tags: ["rag", "text-to-sql", "langchain", "ollama", "chromadb", "sql"]
categories: ["AI-ML"]
---
## What I Built

I hate writing SQL for simple questions. This project lets me ask things like "how many customers are from Brazil?" in plain English — it generates the SQL, runs it, and gives me a readable answer. All local, using **Ollama** and **ChromaDB**.

- **Easy to use** — ask questions in everyday language
- **Private** — everything runs locally on your machine
- **Fast feedback** — generates and runs SQL in seconds
- **Schema-aware** — understands table names and relationships
- **Interactive** — ask follow-up questions in a chat-style flow
- **Error handling** — catches common issues like wrong table name casing

---

## System Architecture

My RAG Text-to-SQL system consists of five core components:

| Component               | Purpose                        | Technology            |
| ----------------------- | ------------------------------ | --------------------- |
| **Question Processing** | Parse and understand user queries | LangChain + Llama 3.2 |
| **SQL Generation**      | Convert natural language to SQL | Structured LLM Output |
| **Case Normalization**  | Handle table name capitalization | Custom Python Logic   |
| **Query Execution**     | Run SQL against database       | SQLAlchemy + SQLite   |
| **Answer Generation**   | Convert results to natural language | Llama 3.2 (Ollama)   |

### How It Works

```text
Natural Language Question → Question Analysis → SQL Generation
                                                      ↓
Database Schema ← Case Normalization ← Generated SQL Query
                                                      ↓
Query Results ← SQL Execution ← Normalized SQL Query
                                                      ↓
Natural Language Answer ← Response Generation ← Query Results
```

---

## Technical Implementation

### Prerequisites

Before starting, ensure you have:

- Python 3.10+
- [Ollama](https://ollama.com) with the `llama3.2` model
- SQLite database (Chinook.db)
- A virtual environment

**Install Ollama:**

Arch Linux:

```bash
sudo pacman -S ollama
sudo systemctl enable --now ollama
```

Ubuntu:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Pull the model:

```bash
ollama pull llama3.2
```

### Dependencies

Clone the repo, then create and activate a virtual environment:

```bash
git clone https://github.com/ayyzenn/rag_text-to-sql.git
cd rag_text-to-sql

python -m venv venv
source venv/bin/activate
```

Install the packages:

```bash
pip install "langchain>=1.0.0" "langchain-community>=0.4.0" "langchain-ollama>=1.0.0" \
    "langchain-chroma>=1.0.0" "chromadb>=1.2.0" "sqlalchemy>=2.0.0" "ollama>=0.6.0"
```

> [!NOTE]
> Keep the quotes. Without them, the shell treats `>` as a redirect instead of a version rule.

### Get the Chinook Database

`Chinook.db` is not in the repo, so build it from the official SQL script. You need the `sqlite3` CLI first:

```bash
# Arch Linux
sudo pacman -S sqlite

# Ubuntu
sudo apt install sqlite3
```

Then create the database in the project folder:

```bash
curl -s https://raw.githubusercontent.com/lerocha/chinook-database/master/ChinookDatabase/DataSources/Chinook_Sqlite.sql | sqlite3 Chinook.db
```

Check that it worked:

```bash
sqlite3 Chinook.db "SELECT COUNT(*) FROM Employee;"
```

It should print `8`.

### Project Structure

```text
rag_text-to-sql/
├── rag_agent.py          # Main RAG agent implementation
├── db.py                 # Quick database connection check
├── Chinook.db            # SQLite database (created above)
├── requirements.txt      # Python dependencies
├── README.md             # Project documentation
├── .gitignore            # Git ignore rules
└── main.ipynb            # Jupyter notebook examples
```

### Running It

With Ollama running, start the interactive mode:

```bash
python rag_agent.py
```

Type a question like `How many employees are there?`, or `quit` to stop.

---

## Database Schema Integration

The system works with the Chinook database, a comprehensive music store database:

### **Core Tables**
- **Artist**: Music artists and performers
- **Album**: Music albums and their details
- **Track**: Individual songs and tracks
- **Customer**: Customer information and profiles
- **Employee**: Staff and employee data
- **Genre**: Music categories and classifications
- **Playlist**: User-created music collections

### **Key Relationships**
```text
Artist (1) → (Many) Album
Album (1) → (Many) Track
Customer (1) → (Many) Invoice
Employee (1) → (Many) Customer
Genre (1) → (Many) Track
```

---

## Core RAG Agent Implementation

### Question Processing & SQL Generation

```python
def generate_sql_query(state: State, llm: ChatOllama, db: SQLDatabase) -> Dict[str, str]:
    """Generate SQL query from natural language question."""
    prompt_template = create_sql_prompt_template()

    prompt = prompt_template.invoke({
        "dialect": db.dialect,
        "top_k": 10,
        "table_info": db.get_table_info(),
        "input": state["question"],
    })

    # Use structured output for reliable SQL generation
    structured_llm = llm.with_structured_output(QueryOutput)
    result = structured_llm.invoke(prompt)

    # Normalize table names to handle case sensitivity
    normalized_query = normalize_table_names(result["query"], db)

    return {"query": normalized_query}
```

### Case Sensitivity Handling

One of the key challenges in text-to-SQL systems is handling case sensitivity:

```python
def normalize_table_names(query: str, db: SQLDatabase) -> str:
    """Normalize table names in SQL query to handle case sensitivity."""
    table_names = get_table_names(db)

    # Create mapping from lowercase to actual table names
    table_mapping = {name.lower(): name for name in table_names}

    # Pattern to match table names in SQL (FROM, JOIN, UPDATE, etc.)
    pattern = r'\b(?:FROM|JOIN|UPDATE|INTO|TABLE)\s+([a-zA-Z_][a-zA-Z0-9_]*)'

    def replace_in_context(match):
        keyword = match.group(0).split()[0]
        table_name = match.group(1)

        if table_name.lower() in table_mapping:
            return f"{keyword} {table_mapping[table_name.lower()]}"
        return match.group(0)

    return re.sub(pattern, replace_in_context, query, flags=re.IGNORECASE)
```

---

## Vector Search Integration

### Proper Noun Retrieval with ChromaDB

```python
import ast

def populate_vector_store(vector_store: Chroma, db: SQLDatabase) -> None:
    """Populate the vector store with proper nouns from the database."""
    proper_nouns = []

    # Get proper nouns from various tables
    artists = db.run("SELECT Name FROM Artist WHERE Name IS NOT NULL")
    if artists:
        artists_list = ast.literal_eval(artists)
        proper_nouns.extend([artist[0] for artist in artists_list if artist[0]])

    # Add albums, genres, etc.
    albums = db.run("SELECT Title FROM Album WHERE Title IS NOT NULL")
    if albums:
        albums_list = ast.literal_eval(albums)
        proper_nouns.extend([album[0] for album in albums_list if album[0]])

    # Add to vector store
    if proper_nouns:
        vector_store.add_texts(proper_nouns)
```

`db.run()` returns the rows as a string, so `ast.literal_eval` turns it back into a Python list. It is safer than `eval`, which would run any code in that string.

### Fuzzy Matching for Entity Recognition

The system uses ChromaDB to handle approximate spelling and fuzzy matching:

```python
def create_proper_noun_retriever_tool(vector_store: Chroma) -> Any:
    """Create a retriever tool for proper noun lookup."""
    retriever = vector_store.as_retriever(search_kwargs={"k": 5})

    description = (
        "Use to look up values to filter on. Input is an approximate spelling "
        "of the proper noun, output is valid proper nouns. Use the noun most "
        "similar to the search."
    )

    return create_retriever_tool(
        retriever,
        name="search_proper_nouns",
        description=description,
    )
```

---

## Interactive User Experience

### Conversational Interface

The system provides a seamless conversational experience:

```python
def interactive_mode(self):
    """Run the agent in interactive mode for continuous questioning."""
    print("\n" + "="*60)
    print("RAG Agent Interactive Mode")
    print("="*60)
    print("Ask questions about the Chinook database!")
    print("Type 'quit' or 'exit' to stop.")
    print("="*60)

    while True:
        try:
            question = input("\nYour question: ").strip()

            if question.lower() in ['quit', 'exit', 'q']:
                print("Goodbye!")
                break

            result = self.process_question(question)

            print(f"\n{'='*40}")
            print(f"ANSWER: {result['answer']}")
            print(f"{'='*40}")

        except KeyboardInterrupt:
            print("\nGoodbye!")
            break
```

---

## Questions to Try

These are the kinds of questions I asked it on the Chinook database. They are a good way to check your setup works:

```python
test_questions = [
    "How many employees are there?",
    "What are the names of all artists?",
    "How many albums does AC/DC have?",
    "Which country has the most customers?",
    "What is the total number of tracks?",
    "List the first 5 albums",
    "How many different genres are there?",
    "What is the average track length?",
]
```

---

## How It Performs

### **What Works Well**

- **Simple questions** (counts, lists, top-N) usually come back right on the first try
- **Table names** are matched no matter how you capitalize them
- **Bad SQL** doesn't crash it; you get an error message instead
- **Everything runs locally**, so speed depends on your machine and model size

### **Optimization Areas**

- **Query Caching**: Implement result caching for repeated queries
- **Batch Processing**: Handle multiple questions simultaneously
- **Advanced Chunking**: Improve context retrieval strategies
- **Model Fine-tuning**: Customize for specific database schemas

---

## Real-World Applications

### **Business Use Cases**

- **Data Analytics**: Enable non-technical users to query databases
- **Customer Support**: Quick access to customer information
- **Business Intelligence**: Natural language reporting and insights
- **Database Administration**: Simplified database exploration

### **Educational Applications**

- **SQL Learning**: Interactive way to learn database concepts
- **Data Science**: Bridge between analysis and database queries
- **Research**: Quick data exploration for academic projects

---

## Advanced Features

### **Multi-Step Query Processing**

The system can handle complex, multi-part questions:

```python
# Example: "Show me all albums by AC/DC and their track counts"
# Step 1: Find AC/DC artist ID
# Step 2: Get all albums by that artist
# Step 3: Count tracks for each album
# Step 4: Format results naturally
```

### **Robust Error Handling**

```python
def execute_sql_query(state: State, db: SQLDatabase) -> Dict[str, str]:
    """Execute the SQL query and return results."""
    try:
        execute_tool = QuerySQLDatabaseTool(db=db)
        result = execute_tool.invoke(state["query"])
        return {"result": result}
    except Exception as e:
        return {"result": f"Error executing query: {str(e)}"}
```

---

## Future Enhancements

### **Planned Features**

1. **Multi-Database Support**: Connect to PostgreSQL, MySQL, etc.
2. **Query Optimization**: Suggest performance improvements
3. **Visual Query Builder**: Graphical interface for complex queries
4. **API Integration**: RESTful API for external applications
5. **Voice Interface**: Speech-to-text query input

### **Integration Possibilities**

- **Web Dashboard**: Browser-based query interface
- **Slack Bot**: Team collaboration integration
- **Mobile App**: On-the-go database access
- **Jupyter Integration**: Data science workflow enhancement

---

## Technical Specifications

### **System Requirements**

- **RAM**: 4GB+ (for model loading and vector operations)
- **Storage**: 2GB+ (for models and vector embeddings)
- **CPU**: Multi-core recommended for parallel processing
- **GPU**: Optional (accelerates embedding generation)

### **Model Details**

- **LLM**: Llama3.2 (2.0GB) - Local inference
- **Embeddings**: Ollama Embeddings (llama3.2) - Vector generation
- **Vector DB**: ChromaDB (lightweight, embedded)
- **Database**: SQLite (Chinook.db - 1.4MB)

---

## **Learning Outcomes**

- **RAG Architecture**: Deep understanding of retrieval-augmented generation
- **LangChain Integration**: Mastery of modern AI orchestration
- **Vector Databases**: Practical experience with ChromaDB
- **SQL Automation**: Advanced text-to-SQL techniques
- **Error Handling**: Robust system design principles

---

## Conclusion

This RAG Text-to-SQL system demonstrates the power of combining modern AI techniques with traditional database systems. By leveraging Llama 3.2 on Ollama, ChromaDB, and LangChain, we've created a system that makes database interaction as natural as having a conversation.

The project showcases how local AI can provide enterprise-level functionality while maintaining complete privacy and control. The combination of intelligent query generation, robust error handling, and user-friendly interfaces opens up new possibilities for data accessibility and democratization.

### **Key Takeaways**

- **Natural Language Processing** can bridge the gap between users and databases
- **Local AI Systems** provide privacy and control without sacrificing capability
- **Vector Search** enhances entity recognition and fuzzy matching
- **Structured Output** ensures reliable and consistent results
- **Testing with real questions** is the fastest way to find where it breaks

---

### **Source Code & Resources**

The complete implementation is available on GitHub at [ayyzenn/rag_text-to-sql](https://github.com/ayyzenn/rag_text-to-sql), including:
- Full source code
- Setup instructions and requirements

*Ready to transform your database interactions!*
