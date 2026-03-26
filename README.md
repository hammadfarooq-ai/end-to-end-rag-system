# End-to-End-Rag-System

A comprehensive learning project for **Retrieval Augmented Generation (RAG)** - from foundational concepts to advanced techniques. This project demonstrates how to build intelligent systems that retrieve relevant information and generate accurate answers using LLMs.

## Overview

This repository contains a progressive series of Python scripts and Jupyter notebooks that teach RAG concepts, starting from basic document ingestion and retrieval, advancing to sophisticated techniques like multi-modal RAG, hybrid search, and reranking strategies.

**Learning Path:**
1. Basic RAG pipeline setup
2. Advanced retrieval techniques
3. Text chunking and preprocessing strategies
4. Multi-modal and agentic approaches
5. Advanced retrieval methods (hybrid search, reranking)

## Project Structure

### Core RAG Pipeline
- **[1_ingestion_pipeline.py](1_ingestion_pipeline.py)** - Document loading and preprocessing from the `docs/` directory
- **[2_retrieval_pipeline.py](2_retrieval_pipeline.py)** - Vector database creation and retrieval using Chroma
- **[3_answer_generation.py](3_answer_generation.py)** - LLM-based answer generation with retrieved context
- **[4_history_aware_generation.py](4_history_aware_generation.py)** - Conversation history handling for contextual responses

### Text Splitting & Chunking Strategies
- **[5_recursive_character_text_spliiter.py](5_recursive_character_text_spliiter.py)** - Recursive character-level text splitting
- **[6_semantic_chunking.py](6_semantic_chunking.py)** - Semantic-aware document chunking
- **[7_agentic_chunking.py](7_agentic_chunking.py)** - LLM-driven intelligent chunking

### Advanced Retrieval Techniques
- **[9_retrieval_methods.py](9_retrieval_methods.py)** - Various retrieval approaches and comparisons
- **[10_multi_query_retrieval.py](10_multi_query_retrieval.py)** - Multi-query retrieval for improved recall
- **[11_reciprocal_rank_fusion.py](11_reciprocal_rank_fusion.py)** - Combining multiple retrieval results

### Advanced Topics (Jupyter Notebooks)
- **[12_hybrid_search.ipynb](12_hybrid_search.ipynb)** - Combining keyword and semantic search
- **[13_reranker.ipynb](13_reranker.ipynb)** - Reranking retrieved documents for better relevance
- **[8_multi_modal_rag.ipynb](8_multi_modal_rag.ipynb)** - Handling images and multi-modal content

### Data & Resources
- **`docs/`** - Sample documents for ingestion (Google, Microsoft, Nvidia, SpaceX, Tesla)
- **`requirements.txt`** - Python dependencies
- **`synthetic_questions.txt`** - Test queries for evaluation

## Getting Started

### Prerequisites
- Python 3.10+
- OpenAI API key
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/harishneel1/rag-for-beginners.git
   cd rag-for-beginners
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   # Create a .env file in the project root
   echo OPENAI_API_KEY=your_api_key_here > .env
   ```

### Running the Examples

**Step 1: Ingest Documents**
```bash
python 1_ingestion_pipeline.py
```
This loads documents from the `docs/` directory and creates embeddings.

**Step 2: Build the Retrieval Pipeline**
```bash
python 2_retrieval_pipeline.py
```
This demonstrates semantic search over your document collection.

**Step 3: Generate Answers**
```bash
python 3_answer_generation.py
```
This shows how to augment LLM responses with retrieved context.

**For Jupyter Notebooks:**
```bash
jupyter notebook 12_hybrid_search.ipynb
```

## Key Technologies

| Technology | Purpose |
|-----------|---------|
| **LangChain** | LLM orchestration and RAG pipeline building |
| **OpenAI API** | Embeddings (text-embedding-3-small) and LLM (GPT-4) |
| **Chroma** | Vector database for semantic search |
| **LanceDB** | Alternative vector storage option |
| **BeautifulSoup4** | HTML/document parsing |
| **MultiModal Models** | Vision and image understanding |

## Learning Concepts You'll Master

### Fundamental RAG
- Document loading and preprocessing
- Text splitting strategies
- Embedding generation
- Vector similarity search

### Retrieval Optimization
- Multi-query retrieval
- Reciprocal Rank Fusion (RRF)
- Hybrid search (keyword + semantic)
- Document reranking

### Advanced Techniques
- History-aware generation
- Semantic chunking
- Agentic chunking
- Multi-modal RAG

### Evaluation & Context
- Query generation
- Synthetic Q&A pairs
- Retrieval quality assessment

## Example Usage

```python
# Basic Retrieval and Generation
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI

# Load the vector database
embedding_model = OpenAIEmbeddings(model="text-embedding-3-small")
db = Chroma(persist_directory="db/chroma_db", embedding_function=embedding_model)

# Retrieve relevant documents
query = "How much did Microsoft pay to acquire GitHub?"
retriever = db.as_retriever(search_kwargs={"k": 5})
documents = retriever.invoke(query)

# Generate answer with context
llm = ChatOpenAI(model="gpt-4")
# ... generate response based on retrieved documents
```

## Configuration

### Vector Database
- **Engine**: Chroma with cosine similarity
- **Embeddings**: OpenAI `text-embedding-3-small` (384 dimensions)
- **Persistence**: Local `db/chroma_db` directory

### Retrieval Parameters
- Default retrieval returns top-5 documents (`k=5`)
- Optional similarity threshold filtering available
- Configurable search types (similarity, MMR, etc.)

## Common Issues & Solutions

**Q: "No such file or directory: 'docs'"**
- Ensure the `docs/` folder exists and contains `.txt` files

**Q: "OpenAI API key not found"**
- Create `.env` file with `OPENAI_API_KEY=your_key`
- Ensure you have an active OpenAI account with credits

**Q: "Chroma database not found"**
- Run `1_ingestion_pipeline.py` first to create the vector database
- Check that `db/chroma_db/` directory exists

## Progression Path

**Beginner** → Explore scripts 1-4 (basic RAG)
**Intermediate** → Study scripts 5-7 (chunking strategies) and 9-11 (retrieval)
**Advanced** → Work through notebooks 8, 12-13 (multi-modal, hybrid, reranking)

## Contributing

Feel free to fork this project and expand with:
- Additional document sources
- Different embedding models
- Custom evaluation metrics
- Production RAG patterns
- Local/open-source LLM examples

## Resources

- [LangChain Documentation](https://python.langchain.com/)
- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [Chroma Vector Database](https://docs.trychroma.com/)
- [RAG Best Practices](https://docs.llamaindex.ai/en/stable/use_cases/rag/)

## Disclaimer

This project is for educational purposes. Ensure you have proper API keys and follow OpenAI's usage policies and pricing guidelines.

## License

MIT License - feel free to use this project for learning and development.

---

**Happy Learning! 📚**

For questions or suggestions, open an issue on the repository.
