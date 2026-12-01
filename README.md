# RAG Document Chatbot

Upload your documents, ask questions about them, and get answers with source citations. With a local Ollama model, your documents and questions are processed on your own machine, and no API key is needed.

You need internet access to install the app and download its models. Libraries may also make their own network requests, such as Streamlit usage statistics or Hugging Face model checks.

## Features

- **Multiple file types:** PDF, DOCX, TXT and Markdown
- **Cited answers:** the model is told to answer only from your documents, cite its sources, and say when it can't find an answer
- **Source viewer:** see the passages given to the model for the latest answer
- **Chat history:** recent messages are included when generating an answer
- **Saved index:** indexed documents are still available after a restart
- **Duplicate detection:** identical files are skipped, even if they've been renamed
- **Per-file results:** one unreadable file doesn't stop the others from being indexed
- **Search settings:** choose how many passages to use and filter out weak matches

Models can still make mistakes, so check important answers against the sources.

## How it works

```
Index:  files → extract text → split into chunks → MiniLM embeddings → FAISS index
Ask:    question → FAISS search → top passages + recent chat → Ollama → streamed answer
```

| Component    | Tool                                                   |
|--------------|--------------------------------------------------------|
| UI           | Streamlit                                              |
| File loaders | LangChain, pypdf and docx2txt                          |
| Embeddings   | `sentence-transformers/all-MiniLM-L6-v2` (runs on CPU) |
| Vector store | FAISS (saved to disk)                                  |
| LLM          | Ollama (`llama3.2` by default)                         |

---

## Quickstart

You need **Python 3.11** and [Ollama](https://ollama.com/download). The pinned FAISS version doesn't support Python 3.13 or newer.

Run all commands from the project root, the folder that contains `requirements.txt`.

### 1. Install the Python packages

**Windows (PowerShell)**

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

<details>
<summary>Using uv instead</summary>

If Python 3.11 isn't installed, [uv](https://docs.astral.sh/uv/) can download it for you.

**Windows (PowerShell)**

```powershell
uv venv --python 3.11 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

**macOS / Linux**

```bash
uv venv --python 3.11 .venv
uv pip install --python .venv/bin/python -r requirements.txt
```

</details>

### 2. Download a model

After installing Ollama, run:

```bash
ollama pull llama3.2
```

This downloads about 2 GB. Ollama usually starts automatically. If it isn't running, use `ollama serve`.

### 3. Run the app

**Windows (PowerShell)**

```powershell
.venv\Scripts\python.exe -m streamlit run app/main.py --server.address localhost
```

**macOS / Linux**

```bash
.venv/bin/python -m streamlit run app/main.py --server.address localhost
```

Open http://localhost:8501 if it doesn't open automatically. `--server.address localhost` stops other devices on your network from opening the app.

The embedding model (about 90 MB) is downloaded the first time it's needed.

---

## How to use

1. Upload one or more files in the sidebar.
2. Click **Index documents** and check the result for each file.
3. Ask a question in the chat box.
4. Open **Source chunks used** to see the passages given to the model for the latest answer. Long passages are shortened in this view.

Citations include page numbers for PDFs. Other file types show only the filename.

**Clear chat** removes the conversation but keeps your documents. **Clear index** removes the conversation and all indexed documents, but not your original files.

### Updating a document

Uploading an edited file doesn't replace the old version, so both will be searchable. To replace it, click **Clear index**, then upload and index all your current files again.

---

## Settings

### In the app

| Setting | Default | What it does |
|---------|---------|--------------|
| **Ollama model** | `llama3.2` if installed, otherwise the first model listed | Chooses the model that writes the answers. Models with "embed" in their name are hidden. |
| **Chunks to retrieve (k)** | 4 | Sets the maximum number of passages given to the model. |
| **Minimum similarity** | 0 (off) | Filters out weak matches. Try about 0.3, then adjust it for your documents. If it's too high, useful passages may be hidden. |
| **Show source chunks** | On | Shows or hides the source viewer. |

To add another model, run `ollama pull <model>` (for example, `ollama pull mistral`), then refresh the page. Refreshing starts a new chat but keeps your saved index.

### In the code

| Setting | Default | File |
|---------|---------|------|
| `chunk_size` | 500 characters | `utils/chunking.py` |
| `chunk_overlap` | 100 characters | `utils/chunking.py` |
| `NUM_CTX` | 8192 tokens | `app/generator.py` |
| Embedding model (`DEFAULT_MODEL`) | `all-MiniLM-L6-v2` | `app/embeddings.py` |

- Restart the app after changing any of these.
- After changing the chunk settings or embedding model, also clear the index and index your files again.
- MiniLM ignores text after 256 tokens. For English, keep `chunk_size` below about 1,000 characters. Other languages may need smaller chunks.
- A larger `NUM_CTX` uses more memory.

---

## Use it from Python

Save this as a script in the project root, replace the example path with your own file, and run it with the Python in `.venv`:

```python
from app.rag_pipeline import RAGPipeline

rag = RAGPipeline(model="llama3.2")

# Returns the number of chunks added, or 0 if this file is already indexed
rag.ingest_file("data/documents/my_report.pdf")

# Get the full answer
print(rag.ask("What is the main conclusion?", k=4, score_threshold=0.0))

# Or stream the answer and keep the passages given to the model
question = "What are the key risks?"
chunks = rag.get_source_chunks(question, k=4)
for token in rag.ask_stream(question, chunks):
    print(token, end="", flush=True)
```

The script and app share the `vector_store/` index when you run both from the project root. Don't index or clear documents in both at the same time. After running the script, refresh the app to load the changes.

---

## Project structure

```
RAG-based-Document-Chatbot-/
├── app/
│   ├── main.py            # Streamlit UI
│   ├── rag_pipeline.py    # Connects indexing, search and answers
│   ├── embeddings.py      # Embedding model
│   ├── retriever.py       # FAISS index and search
│   └── generator.py       # Prompt, Ollama calls and error handling
├── utils/
│   ├── loaders.py         # PDF, DOCX, TXT and Markdown loaders
│   └── chunking.py        # Text splitting and citation labels
├── .gitignore
├── README.md
└── requirements.txt
```

The app creates `vector_store/` when you first index a document. You can create `data/documents/` for files used by your scripts; the app doesn't scan it automatically. Git ignores both folders.

---

## Troubleshooting

| Problem | What to do |
|---------|------------|
| **`No matching distribution found for faiss-cpu==1.8.0`** | Recreate `.venv` with Python 3.11. |
| **`Can't connect to Ollama`** | Install Ollama, or start it with `ollama serve`. |
| **`No Ollama chat models found`** | Run `ollama pull llama3.2`, then refresh the page. |
| **`Ollama returned an error: ...`** | Read the rest of the message. If the model wasn't found, download it with `ollama pull <model>`. |
| **`No readable text found`** | The file is empty or has no text that can be extracted. Run OCR on scanned PDFs first. |
| **A TXT or Markdown file won't load** | Save it as UTF-8 and try again. |
| **`No relevant content found`** | Lower **Minimum similarity**, or set it to 0. |
| **Answers are missing details** | Increase `k`, or lower **Minimum similarity**. |
| **Answers are slow or you run out of memory** | Use a smaller model, such as `llama3.2:1b`, or lower `NUM_CTX` or `k`. If you lower `NUM_CTX`, you may also need to lower `k` so everything fits. |

---

## Security and privacy

This app is designed for **one person on their own computer**. Don't put it on a shared network or the public internet as it is.

- **No accounts:** the app has no sign-in, and everyone using it shares one saved index.
- **Unencrypted text:** `vector_store/` contains text from your documents, so don't share or commit it.
- **Unsafe index files:** the app loads part of the index with Python's `pickle`, which can run code. This is why the code uses `allow_dangerous_deserialization=True`. Never use an index from someone you don't trust, and don't let untrusted people edit `vector_store/`.
- **Prompt injection:** documents can contain hidden instructions that affect answers. Take extra care with files you don't trust.
- **Cloud models:** if you choose an Ollama cloud model or connect to a remote Ollama server, your questions, recent chat and the retrieved passages are sent there.

## Known limitations

- Scanned PDFs aren't supported because there's no OCR, and tables may lose their layout.
- You can't replace or delete individual documents.
- Search uses only your latest question, so include the topic in follow-ups. For example, ask "What does the Premium plan cost?" instead of "What about its cost?"
- Answer quality hasn't been formally evaluated.

## Possible improvements

- [ ] Add automated tests
- [ ] Build an evaluation set for search and answer quality
- [ ] Rewrite follow-up questions before searching
- [ ] Combine keyword and vector search, then rerank the results
- [ ] Split documents by section
- [ ] Add OCR and better table extraction
- [ ] Let users replace and delete individual documents
- [ ] Add sign-in and a separate index for each user
