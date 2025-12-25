# 🧠 Adding RAG with Chroma or FAISS (Step-by-Step)

## 🏗️ Current Architecture (Before RAG)

```
Request
 → Prompt Template
 → Llama 3 (Ollama)
 → Response
```

---

## 🏗️ Architecture (After RAG)

```
Request
 → Embed Query
 → Vector Store (Chroma / FAISS)
 → Retrieve Relevant Chunks
 → Build Prompt (Context + Question)
 → Llama 3 (Ollama)
 → Response
```

Same app. One new layer but before you start this step, make sure to turn off your flask server (CTRL + C / CMD + C)

# 🟩 OPTION A — **ChromaDB (Recommended for Workshops)**

### Why Chroma?

* Very beginner-friendly
* Persistent storage
* Easy inspection
* Works well with LangChain later

## ✅ Step 1 — Install Dependencies

```bash
pip install chromadb sentence-transformers
```

<div style="page-break-after: always;"></div>

## 📁 Step 2 — Add New Folder

```
app/
 ├── rag/
 │   ├── __init__.py
 │   ├── embeddings.py
 │   ├── vectorstore.py
 │   └── retriever.py
```


## 🧬 Step 3 — Embeddings (`embeddings.py`)

```python
from sentence_transformers import SentenceTransformer
from chromadb.api.types import EmbeddingFunction

class SentenceTransformerEmbeddingFunction(EmbeddingFunction):
    def __init__(self, model_name="all-MiniLM-L6-v2"):
        self.model = SentenceTransformer(model_name)

    def __call__(self, texts):
        return self.model.encode(texts).tolist()

    def name(self):
        return "sentence-transformers-all-MiniLM-L6-v2"

```

Open-source, fast, CPU-friendly.


## 💽 Step 4 — Chroma Vector Store (`vectorstore.py`)

```python
import chromadb
from chromadb.config import Settings
from app.rag.embeddings import SentenceTransformerEmbeddingFunction

client = chromadb.Client(
    Settings(persist_directory="./chroma_db")
)

embedding_function = SentenceTransformerEmbeddingFunction()

collection = client.get_or_create_collection(
    name="documents",
    embedding_function=embedding_function
)

def add_documents(texts: list[str]):
    collection.add(
        documents=texts,
        ids=[str(i) for i in range(len(texts))]
    )

def query_documents(query: str, n_results=2):
    return collection.query(
        query_texts=[query],
        n_results=n_results
    )

```


## 🔍 Step 5 — Retriever (`retriever.py`)

```python
def retrieve_context(query: str) -> str:
    results = query_documents(query)
    docs = results["documents"][0]
    return "\n".join(docs)
```

---

## 🧠 Step 6 — Modify Prompt (`prompts.py`)

```python
def build_rag_prompt(context: str, question: str) -> str:
    return f"""
You are a helpful AI assistant.

Use ONLY the context below to answer the question.

CONTEXT:
{context}

QUESTION:
{question}

RULES:
- Do not invent information
- If answer is missing, say "I don't know"
"""
```

---

## 🔁 Step 7 — Update Route (`routes.py`)

```python
from app.rag.retriever import retrieve_context
from app.prompts import build_rag_prompt
from app.llm import call_llama3

@api_blueprint.route("/ask", methods=["POST"])
def ask():
    data = request.get_json()
    question = data["question"]

    context = retrieve_context(question)
    prompt = build_rag_prompt(context, question)

    result = call_llama3(prompt)

    return jsonify({"answer": result})
```

## 🧪 Step 8 — Add Documents Once (One-Time)
### Create a scripts folder under app/ and create a python script under it called insgest_documents.py and copy paste this into it

```python
from app.rag.vectorstore import add_documents

docs = [
    "Prompt engineering improves AI output quality.",
    "RAG reduces hallucinations by grounding answers.",
    "LLMs generate text token by token."
]

add_documents(docs)
```

Run the script above with this command for Windows:
```bash
python ingest_documents.py
```

And this for Linux / MacOS
```bash
python3 ingest_documents.py 
```

You might encounter this error: "AttributeError: 'function' object has no attribute 'name'"
So just do the following to fix it:
```bash
python -m scripts.ingest_documents
```

<div style="page-break-after: always;"></div>

# 🟦 OPTION B — **FAISS (Lightweight & Fast)**

### Why FAISS?

* Extremely fast
* Minimal dependencies
* Ideal for simple demos

## ✅ Step 1 — Install

```bash
pip install faiss-cpu sentence-transformers
```

## 🧬 Step 2 — FAISS Store (`faiss_store.py`)

```python
import faiss
import numpy as np
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
index = faiss.IndexFlatL2(384)
documents = []

def add_documents(texts):
    vectors = model.encode(texts)
    index.add(np.array(vectors))
    documents.extend(texts)

def retrieve(query, k=3):
    q_vector = model.encode([query])
    _, indices = index.search(q_vector, k)
    return [documents[i] for i in indices[0]]
# Use the same `build_rag_prompt()` function.
```




