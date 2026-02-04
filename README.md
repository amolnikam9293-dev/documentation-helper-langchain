# LangChain Documentation Helper

A powerful Retrieval-Augmented Generation (RAG) application that answers questions about LangChain documentation. This project leverages modern LLMs, vector databases, and web crawling to provide intelligent, context-aware responses with source citations.

## 🎯 Overview

The LangChain Documentation Helper is an interactive AI assistant built with Streamlit that helps users find answers to their questions about the LangChain framework. It combines:

- **Web Crawling**: Automated extraction of documentation from the official LangChain website
- **Document Chunking**: Intelligent text splitting for optimal embedding and retrieval
- **Vector Storage**: Fast similarity search using vector embeddings
- **RAG Pipeline**: Retrieval-Augmented Generation for accurate, context-grounded answers
- **Source Citation**: Automatic tracking and display of documentation sources

## 🚀 Features

- **Interactive Chat Interface**: User-friendly Streamlit web application
- **Context-Aware Responses**: Retrieves relevant documentation before generating answers
- **Source Attribution**: Shows which documentation pages were used to answer each question
- **Session Management**: Clear chat history and start fresh conversations
- **Async Processing**: Efficient batch processing of documents during ingestion
- **Multiple LLM Support**: Flexible architecture supporting different LLM providers (Ollama, OpenAI)
- **Vector Database Support**: Integration with Pinecone and Chroma vector stores

## 🏗️ Architecture

```
documentation-helper-langchain/
├── main.py                 # Streamlit frontend application
├── ingestion.py           # Document ingestion pipeline
├── backend/
│   └── core.py           # RAG pipeline and LLM integration
├── logger.py             # Colorized logging utilities
├── chroma_db/            # Local vector store (optional)
├── pyproject.toml        # Project dependencies
└── README.md             # This file
```

### Components

#### 1. **main.py** - Streamlit UI

The user-facing web interface that:

- Displays chat history
- Accepts user queries
- Shows AI-generated answers with source citations
- Provides session management (clear chat history)

#### 2. **ingestion.py** - Data Ingestion Pipeline

Orchestrates the document preparation workflow:

- **Web Crawling**: Uses Tavily API to crawl LangChain documentation
- **Document Chunking**: Splits documents into 1000-character chunks with 200-character overlap
- **Batch Processing**: Async processing of document batches for efficient vectorization
- **Vector Storage**: Stores processed documents in Pinecone for fast retrieval

#### 3. **backend/core.py** - RAG Engine

The core RAG pipeline that:

- Initializes embeddings (Ollama or OpenAI)
- Creates a vector store connection
- Implements the `retrieve_context()` tool for document retrieval
- Runs the LLM agent to answer queries with context

#### 4. **logger.py** - Logging Utilities

Provides colorized console output for monitoring:

- Info messages (cyan)
- Success messages (green)
- Error messages (red)
- Warning messages (yellow)
- Headers and emphasis (purple/bold)

## 📋 Requirements

- Python 3.11+
- Modern LLM provider (Ollama or OpenAI)
- Pinecone account (for vector storage) or local Chroma
- Tavily API key (for web crawling)
- Internet connection for crawling documentation

## 🔧 Installation

1. **Clone the repository**

```bash
git clone <repository-url>
cd documentation-helper-langchain
```

2. **Create a virtual environment**

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
# Or using pip with pyproject.toml
pip install -e .
```

4. **Set up environment variables**
   Create a `.env` file in the root directory:

```env
# LLM Configuration
OLLAMA_BASE_URL=http://localhost:11434  # If using Ollama locally

# Vector Database
PINECONE_API_KEY=your_pinecone_key
PINECONE_INDEX_NAME=doc-helper-index

# Web Crawling
TAVILY_API_KEY=your_tavily_api_key

# Optional: OpenAI (if using instead of Ollama)
OPENAI_API_KEY=your_openai_key
```

## 🚀 Usage

### Option 1: Run the Streamlit Application

```bash
streamlit run main.py
```

The application will start at `http://localhost:8501` in your default browser.

Then:

1. Type your question about LangChain in the chat input
2. The AI will retrieve relevant documentation and generate an answer
3. Click "Sources" to see which documentation pages were used
4. Use "Clear chat" button in the sidebar to start a new conversation

### Option 2: Ingest Documentation

To update the vector database with the latest LangChain documentation:

```bash
python ingestion.py
```

This will:

1. Crawl https://python.langchain.com/
2. Extract and chunk documents
3. Generate embeddings
4. Store vectors in Pinecone

**Note**: This is a one-time setup. Run this whenever you want to update the documentation database.

### Option 3: Direct Python API

```python
from backend.core import run_llm

result = run_llm("What are deep agents?")
print("Answer:", result["answer"])
print("Sources:", [doc.metadata.get("source") for doc in result["context"]])
```

## 📦 Key Dependencies

| Package              | Purpose                         |
| -------------------- | ------------------------------- |
| `streamlit`          | Web UI framework                |
| `langchain`          | LLM framework and RAG tools     |
| `langchain-ollama`   | Ollama LLM integration          |
| `langchain-pinecone` | Pinecone vector store           |
| `langchain-chroma`   | Local vector store alternative  |
| `langchain-tavily`   | Web search and crawling         |
| `python-dotenv`      | Environment variable management |
| `beautifulsoup4`     | HTML parsing for documents      |
| `nltk`               | Natural language utilities      |

## ⚙️ Configuration

### Embedding Models

**Ollama (Default - Free, Local)**

```python
embeddings = OllamaEmbeddings(model="nomic-embed-text:latest")
```

**OpenAI (Cloud-based)**

```python
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
```

### LLM Models

**Ollama (Local)**

```python
model = init_chat_model("llama3.1:8b", model_provider="Ollama")
```

**OpenAI (Cloud)**

```python
model = init_chat_model("gpt-4", model_provider="openai")
```

### Document Chunking

The ingestion pipeline splits documents using:

- **Chunk Size**: 1000 characters
- **Overlap**: 200 characters
- **Batch Size**: 500 chunks per batch

Adjust in `ingestion.py` if needed:

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # Increase for longer context
    chunk_overlap=200     # Increase for more overlap
)
```

## 📊 How It Works

### Data Flow

```
1. Documentation Crawling
   ↓
   https://python.langchain.com/ → Raw HTML
   ↓
2. Document Extraction & Chunking
   ↓
   LangChain Documents (1000 char chunks)
   ↓
3. Embedding Generation
   ↓
   Vector representations (384-dim Ollama / 1536-dim OpenAI)
   ↓
4. Vector Storage
   ↓
   Pinecone Index (doc-helper-index)
   ↓
5. Query Processing
   ↓
   User Question → Embedding → Similarity Search → Top 4 Results
   ↓
6. LLM Generation
   ↓
   Context + Prompt → LLM → Answer with Citations
```

### RAG Pipeline Steps

1. **User Query**: User asks a question in Streamlit
2. **Embedding**: Query is converted to a vector embedding
3. **Retrieval**: Top 4 most similar documents are retrieved from vector store
4. **Context Building**: Retrieved documents are formatted as context
5. **LLM Processing**: The LLM receives the query + context and generates a response
6. **Answer Generation**: Response is displayed with source citations

## 🔍 Example Queries

- "What are deep agents?"
- "How do I create a custom tool in LangChain?"
- "Explain the RAG pattern"
- "What's the difference between retrievers and vectorstores?"
- "How do I use memory in LangChain?"

## 🛠️ Development

### Adding Custom Tools

Extend the RAG pipeline by adding new tools to `backend/core.py`:

```python
@tool(response_format="content_and_artifact")
def my_custom_tool(input: str):
    """Tool description for the LLM"""
    # Implementation
    return result

# Add to agent creation:
agent = create_agent(model, tools=[retrieve_context, my_custom_tool], system_prompt=...)
```

### Debugging

Enable debug logging by checking the colored console output:

- 🚀 = Header/process start
- ✅ = Successful operation
- ❌ = Error occurred
- ⚠️ = Warning
- ℹ️ = Information

### Testing

```python
# Test the RAG pipeline directly
from backend.core import run_llm

result = run_llm("test query")
assert "answer" in result
assert "context" in result
```

## 📈 Performance Considerations

- **Vector Store Search**: O(log n) with vector indexing
- **Document Retrieval**: ~2-4 seconds (depends on LLM response time)
- **Chat Latency**: 3-10 seconds (includes embedding + retrieval + generation)
- **Memory Usage**: ~2GB for Ollama models, ~1GB for embeddings

### Optimization Tips

1. **Increase k for retrieval** if you need more context:

   ```python
   retrieved_docs = vectorstore.as_retriever().invoke(query, k=8)
   ```

2. **Use smaller chunks** for faster retrieval:

   ```python
   text_splitter = RecursiveCharacterTextSplitter(chunk_size=500)
   ```

3. **Batch multiple queries** if processing documents:
   ```python
   for query in queries:
       result = run_llm(query)
   ```

## 🐛 Troubleshooting

### Issue: "Connection refused" for Ollama

- Ensure Ollama is running: `ollama serve`
- Check if `OLLAMA_BASE_URL` is correct in `.env`

### Issue: Pinecone API Key errors

- Verify `PINECONE_API_KEY` in `.env`
- Confirm the index name matches: `doc-helper-index`

### Issue: No sources returned

- Check if documents were successfully indexed with `ingestion.py`
- Verify Pinecone index has data: check Pinecone dashboard

### Issue: Slow response times

- Reduce chunk size for faster retrieval
- Use a local Chroma store instead of Pinecone
- Increase batch size during ingestion for parallel processing

## 📝 Environment Variables

```env
# LLM Provider
LLM_PROVIDER=ollama              # or 'openai'
OLLAMA_MODEL=llama3.1:8b
OPENAI_API_KEY=sk-...

# Embeddings
EMBEDDING_MODEL=nomic-embed-text:latest
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

# Vector Store
VECTORSTORE_TYPE=pinecone        # or 'chroma'
PINECONE_API_KEY=...
PINECONE_INDEX_NAME=doc-helper-index

# Web Crawling
TAVILY_API_KEY=...

# Application
APP_TITLE=LangChain Documentation Helper
LOG_LEVEL=INFO
```

## 📄 License

This project is provided as-is for educational and commercial use.

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For issues and questions:

- Check the troubleshooting section above
- Review the [LangChain documentation](https://python.langchain.com/)
- Check [Pinecone docs](https://docs.pinecone.io/)
- Review [Ollama documentation](https://ollama.ai/)

## 🙏 Acknowledgments

- [LangChain](https://langchain.com/) - LLM framework
- [Pinecone](https://pinecone.io/) - Vector database
- [Ollama](https://ollama.ai/) - Local LLM execution
- [Tavily](https://tavily.com/) - Web search and crawling
- [Streamlit](https://streamlit.io/) - Web UI framework

---

**Built with ❤️ for the LangChain community**
