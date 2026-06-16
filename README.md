**AIRAG — AI Retrieval-Augmented Generation**

**Project Overview**
- **Description**: AIRAG is a small retrieval-augmented generation (RAG) project that ingests PDFs and text files, builds a vector store, and enables semantic search / downstream NLP tasks using LangChain, Chroma/FAISS, and SentenceTransformers.
- **Goals**: quick experiments with PDF loading, embedding, and retrieval; provide reusable notebooks and a simple `main.py` entrypoint.

**Quick Start**
- **Python**: See [pyproject.toml](pyproject.toml) for the declared Python requirement and dependencies.
- **Create & activate venv**:

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

- **Run**: `python main.py` (implements the main ingestion / demo flow).

**Project Structure**
- **Files**:
	- [main.py](main.py) — main script / entrypoint for ingestion or demo runs
	- [pyproject.toml](pyproject.toml) — project metadata and dependency pins
	- [requirements.txt](requirements.txt) — quick-install dependency list

- **Data**:
	- [data/text_files/machine_learning.txt](data/text_files/machine_learning.txt)
	- [data/text_files/python_intro.txt](data/text_files/python_intro.txt)
	- `data/pdf/` — place PDFs to index
	- [vector_store/chroma.sqlite3](vector_store/chroma.sqlite3) — persisted Chroma DB used by the project

- **Notebooks**:
	- [notebook/pdf_loader.ipynb](notebook/pdf_loader.ipynb) — notebook demonstrating PDF loading and vectorization
	- [notebook/document.ipynb](notebook/document.ipynb) — experiments and notes

**Key Dependencies**
- LangChain, ChromaDB/FAISS, SentenceTransformers, PyMuPDF / PyPDF for PDF parsing. See [requirements.txt](requirements.txt) and [pyproject.toml](pyproject.toml).

**Notes & Next Steps**
- The repository currently stores a Chroma DB at `vector_store/chroma.sqlite3`. Back this up if you need to preserve embeddings.
- Notebooks provide step-by-step examples — open them in JupyterLab or VS Code.

If you'd like, I can also:
- add a usage example to `main.py` or
- create a small CLI for ingestion and querying.

