# 📄 Add Document Upload Endpoint (RAG Ingestion)

## 🏗️ What This Enables

Students (or users) can now:

* Upload text documents
* Store them in Chroma
* Ask questions about them via `/ask`

This turns your app into a **real document-based AI system**.

---

# 🧠 Final Architecture (Now Complete)

```
Upload Documents
 → Chunk (optional later)
 → Embed
 → Store in Chroma

Ask Question
 → Retrieve relevant chunks
 → Build RAG prompt
 → Llama 3 (Ollama)
 → Answer
```

---

## 1️⃣ Add Dependency (Already Installed)

If you followed previous steps, you already have:

```text
chromadb
sentence-transformers
```

No new dependencies needed.

<div style="page-break-after: always;"></div>

## 2️⃣ Add a Simple Text Loader

### 📄 Create: `app/rag/loader.py`

```python
def load_text_file(file) -> str:
    """
    Reads uploaded text file and returns content as string.
    """
    return file.read().decode("utf-8")
```

We keep it **simple on purpose** (TXT first, PDFs later).

---

## 3️⃣ Add a Chunking Utility (Optional but Recommended)

### 📄 Create: `app/rag/chunker.py`

```python
def chunk_text(text: str, chunk_size=500):
    chunks = []
    start = 0

    while start < len(text):
        end = start + chunk_size
        chunks.append(text[start:end])
        start = end

    return chunks
```

✔ Easy to explain
✔ Easy to replace later with smarter chunking

---

## 4️⃣ Update `app/routes.py`

### 🔹 Add imports at the top

```python
from app.rag.loader import load_text_file
from app.rag.chunker import chunk_text
from app.rag.vectorstore import add_documents
```

<div style="page-break-after: always;"></div>

### 🔹 Add a New Endpoint: `/upload`

```python
@api_blueprint.route("/upload", methods=["POST"])
def upload_document():
    if "file" not in request.files:
        return jsonify({"error": "No file provided"}), 400

    file = request.files["file"]

    if file.filename == "":
        return jsonify({"error": "Empty filename"}), 400

    try:
        text = load_text_file(file)
        chunks = chunk_text(text)

        add_documents(chunks)

        return jsonify({
            "message": "Document uploaded successfully",
            "chunks_added": len(chunks)
        })

    except Exception as e:
        return jsonify({"error": str(e)}), 500
```

✔ Upload
✔ Chunk
✔ Embed
✔ Store
✔ Done

---

## 5️⃣ How to Test the Upload Endpoint

### 📄 Create a test file: `sample.txt`

```text
Retrieval-Augmented Generation improves LLM accuracy.
It works by retrieving relevant documents before generating answers.
ChromaDB stores embeddings for fast similarity search.
```

<div style="page-break-after: always;"></div>

### ▶️ Upload via `curl`

```bash
curl -X POST http://127.0.0.1:5000/upload \
     -F "file=@sample.txt"
```

### ✅ Response

```json
{
  "message": "Document uploaded successfully",
  "chunks_added": 1
}
```

## 6️⃣ Ask Questions About the Uploaded Document

```bash
curl -X POST http://127.0.0.1:5000/ask \
     -H "Content-Type: application/json" \
     -d '{"question": "Why is RAG useful?"}'
```

The answer will now come **from the uploaded content**.

---

## 📦 Final API Endpoints

| Endpoint    | Purpose                         |
| ----------- | ------------------------------- |
| `/generate` | Prompt-only generation          |
| `/upload`   | Add documents to knowledge base |
| `/ask`      | RAG-based Q&A                   |

This is **exactly how real AI products are structured**.

