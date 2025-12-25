# 🟩 **Module 2 — Retrieval-Augmented Generation (RAG) & LangChain**

## 🎯 **Learning Objectives**

By the end of this module, students will understand:

* Why LLMs hallucinate and how RAG fixes it
* How embeddings represent meaning
* What chunking is and why it matters
* How vector databases work
* The core pipeline of RAG
* How LangChain helps build modular AI systems
* Common mistakes in RAG design



# 🧠 **1. Why RAG Exists**

LLMs are powerful but have limitations:

* They **do not have real-time access** to databases
* They **hallucinate** missing information
* They cannot store or retrieve large documents
* Their knowledge is limited to their training date

**RAG (Retrieval-Augmented Generation)** solves these issues by combining:

* **Search** (retrieval)
* **Generative AI** (LLM)

This allows the model to **access external knowledge** safely and accurately.



# 🔍 **2. What Is RAG?**

**Retrieval-Augmented Generation** means:

1. You store documents somewhere
2. You convert them into embeddings
3. You search for the most relevant chunks
4. You provide those chunks as context to the LLM
5. The LLM generates accurate, grounded answers

This reduces hallucination dramatically.

<div style="page-break-after: always;"></div>

# 🧬 **3. Embeddings: The Core of RAG**

Embeddings are **numerical vector representations** of text.

Key properties:

* Similar text → similar vectors
* Different text → distant vectors
* Search becomes a **math problem**, not string matching

Good embeddings = good retrieval.



# 🧱 **4. Chunking (Splitting Text into Pieces)**

LLMs cannot ingest entire books or PDFs at once.

So we **split text into chunks**, such as:

* 300 tokens
* 500 tokens
* Paragraph-based
* Sentence-based

If chunks are too small → the model loses context
If chunks are too big → retrieval becomes noisy

You will learn optimal chunking strategies in the practical part.



# 💽 **5. Vector Databases**

A vector database stores:

* Embeddings
* Metadata
* Document IDs
* References

Examples:

* **FAISS** (open-source)
* **ChromaDB** (popular for learning)
* **POSTGRESQL** (has a built-in vector data type for storing vectors and usually a good option if you want to leverage your SQL skills)
* Pinecone
* Weaviate
* Milvus

They allow fast similarity search:
“Find the top 3 chunks most relevant to this question.”

<div style="page-break-after: always;"></div>


# 🔄 **6. The RAG Pipeline (Step-by-Step)**

## **1. Load Documents**

PDFs, text files, websites, lecture notes, knowledge bases.

## **2. Chunk the Documents**

Split into manageable sections.

## **3. Embed Each Chunk**

Convert chunks into vectors.

## **4. Store in a Vector Database**

FAISS / Chroma / Pinecone.

## **5. Embed the User Query**

Same embedding model.

## **6. Retrieve Relevant Chunks**

Similarity search.

## **7. Send Chunks + Query to the LLM**

Structured context injection.

## **8. Generate Final Answer**

LLM responds with grounded output.

This becomes the standard pattern for building document-based AI apps.

<div style="page-break-after: always;"></div>

# 🧩 **7. Why RAG Beats Fine-Tuning (Most of the Time)**

### Fine-tuning:

* Expensive
* Slow
* Requires large datasets
* Hard to maintain
* Risky for factual tasks

### RAG:

* Easy
* Cheap
* Fast
* Works with any data
* No need to retrain
* Transparent and controllable

Most knowledge-based AI systems today are **RAG systems**, not fine-tuned models.


# 🔧 **8. Introduction to LangChain**

LangChain is a framework that helps you build powerful GenAI apps by organizing:

* Prompts
* Chains
* Memory
* Tools
* Retrievers
* Agents
* Output validators

It provides a **modular architecture** to avoid writing boilerplate code.

<div style="page-break-after: always;"></div>


# 🟦 **9. LangChain Components You Need to Know**

### **1. LLMs**

The language model (e.g., Llama 3 via Ollama, OpenAI, or a mock model).

### **2. Embeddings**

Transform text into vectors.

### **3. Document Loaders**

Load PDFs, DOCX, HTML, etc.

### **4. Text Splitters**

Chunking tools.

### **5. VectorStores**

FAISS, Chroma, Pinecone.

### **6. Retrievers**

Convert queries into relevant documents.

### **7. Chains**

Sequences of steps (prompt → retrieval → LLM).

### **8. Output Parsers**

Force structure (JSON, lists, numbers).

<div style="page-break-after: always;"></div>

# 📦 **10. RAG Chain Structure**

## **a. Basic RAG Chain**

1. Query
2. Retrieve relevant chunks
3. Insert into prompt
4. LLM generates answer

## **b. Conversational RAG**

Maintains context of previous messages.

## **c. Multi-step RAG**

Iterative retrieval & summarization pipeline.



# ⚠️ **11. Common RAG Mistakes**

* Overly large chunks
* Irrelevant embeddings
* Bad metadata organization
* Giving the LLM too many chunks
* Forgetting formatting instructions
* Not isolating the retrieved content
* Asking the model to guess missing info
* Not evaluating retrieval quality



# 📊 **12. Evaluating RAG Systems**

Evaluation focuses on:

* Retrieval accuracy
* Relevance of chunks
* Consistency
* Faithfulness
* Output structure
* Error rate

A RAG system is only as good as its **retrieval**.

<div style="page-break-after: always;"></div>

# 🚀 **13. Why RAG Matters**

RAG enables:

* AI document assistants
* AI for research
* PDF chatbots
* Medical/legal assistants
* Knowledge-base tools
* Q&A systems
* Data analysis
* Study aids

Most “AI apps” you see online are actually **RAG apps**.



# 🌉 **14. Transition to Practice**

In the hands-on session, students will:

1. Load a sample text
2. Chunk it
3. Embed it
4. Store vectors
5. Build a simple RAG chain
6. Query it
7. Inspect whether retrieval is correct
8. Improve chunking & prompts
