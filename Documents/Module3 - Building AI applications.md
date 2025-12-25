# 🟧 **Module 3 — Building GenAI Applications**

## 🎯 **Learning Objectives**

By the end of this module, students will understand:

* How to design an AI-powered application
* The typical architecture of GenAI apps
* How to integrate LLMs into backend systems
* How to structure prompts programmatically
* Why we use chains, functions, and routers
* How to build a minimal working AI product
* How local LLMs (Ollama) or mock LLMs fit into real apps

This module explains **how to move from notebooks → real applications**.



# 🧩 **1. What Is an AI Application?**

A GenAI application consists of:

1. **Input** (user query, text, document)
2. **Processing** (retrieval, logic, prompt construction)
3. **Model interaction** (LLM call OR mock model)
4. **Output** (JSON, summary, formatted text)
5. **UI or API layer** (optional frontend or REST API)

This structure is similar whether you are using:

* OpenAI
* Local LLMs (Ollama)
* Mistral
* DeepSeek
* Or mock models (our workshop version)

<div style="page-break-after: always;"></div>

# 🏛️ **2. Architecture of a Typical GenAI App**

Most modern AI apps include:

### **1. Backend Layer**

* Python (Flask/FastAPI)
* Node.js (optional)
* Prompt templates
* Embeddings for retrieval
* RAG or direct LLM calls
* Output parsers

### **2. Model Layer**

* Mock LLMs (safe for workshop)
* Optional → Ollama for local LLMs
* Optional → Cloud APIs

### **3. Interface Layer**

* Command-line
* Web UI (Flask, Streamlit)
* Chat interface
* Mobile app
* Notebooks (for prototyping)

### **4. Data Layer**

* Documents
* Embeddings DB (Chroma, FAISS)
* Logs & evaluation outputs

This is how AI apps scale from prototypes to products.

<div style="page-break-after: always;"></div>

# 🧱 **3. Step-by-Step Logic Inside an AI App**

### **Step 1 — Receive Input**

User enters a question or uploads a file.

### **Step 2 — Preprocess**

Clean text, parse documents, validate input.

### **Step 3 — Extract or Retrieve Knowledge**

* Optional: RAG
* Optional: Tools
* Optional: Local model reasoning

### **Step 4 — Build Prompt Programmatically**

The system assembles:

* Task
* Context
* Format instructions
* Minimum example
* Constraints

### **Step 5 — Call the Model**

Could be:

* A simple internal function (mock LLM)
* A real LLM (OpenAI/Groq/etc.)
* A local offline model (Ollama)

### **Step 6 — Parse Output**

Enforce structure:

* JSON schema
* Markdown format
* Extract fields
* Validate (if LangChain → Output Parsers)

### **Step 7 — Return Final Output**

Send response to user or forward to UI.

<div style="page-break-after: always;"></div>

# 🔌 **4. Prompt Templates in Real Applications**

Prompt engineering becomes **codified** in apps.

Instead of writing this by hand:

```
Summarize the text below:
{text}
```

We write:

```python
prompt = PROMPT_TEMPLATE.format(text=document)
```

This allows:

* Reusability
* Consistency
* Predictability
* Parameterized prompts
* Automated testing
* Experimentation

Templates are the backbone of scalable AI apps.

<div style="page-break-after: always;"></div>

# 🧰 **5. Using Functions, Tools & Chains**

Modern LLM apps use:

### **Functions / Tool Calls**

LLMs can trigger:

* Web searches
* Math tools
* Retrieval
* Database queries

### **Chains**

A sequence of operations:

1. Retrieve
2. Format prompt
3. Generate output
4. Post-process

### **Routers**

Models choose which chain to use based on the query.

### **Memory**

Keep track of previous interactions.

LangChain makes this structure easier to implement.

<div style="page-break-after: always;"></div>

# 🧬 **6. Choosing an LLM for the App**

We emphasize three options:

### **Option 1 — Mock Models (Workshop Default)**

* 100% safe & offline
* No API keys
* Perfect for teaching app architecture

### **Option 2 — Local Models (Optional: Ollama)**

* Free, offline
* Good for student projects
* Supports Llama 3, Mistral, Phi, DeepSeek

### **Option 3 — Cloud APIs (Advanced)**

* OpenAI, Gemini, Mistral, Groq
* Best quality
* Costs money
* Requires rate limit handling

Students gain foundational skills while remaining cost-free.



# 📡 **7. Flask App Architecture Explained**

A simple GenAI app exposes a single endpoint such as:

`POST /generate`

This endpoint:

1. Validates input
2. Builds prompt
3. Calls model
4. Parses output
5. Returns JSON

This teaches students how LLM applications are deployed in the real world.

<div style="page-break-after: always;"></div>

# 🧪 **8. Error Handling & Safety**

In production apps, we must:

* Validate user input
* Prevent prompt injection
* Handle empty or malformed data
* Apply output schemas
* Rate limit or retry failed model calls
* Log model behavior

These considerations make AI apps reliable.



# 📊 **9. Evaluating an AI Application**

Good AI apps provide:

* Consistent accuracy
* Clear structured output
* Useful responses
* Stable behavior on repeated inputs
* Transparent errors
* Fast responses
* Safe content filtering

Evaluation is an ongoing process, not a one-time step.



# 🚀 **10. Transition to Practice**

In the practical session, students will:

1. Open a Flask-based AI app
2. Add prompt templates
3. Integrate retrieval (optional)
4. Use a mock LLM function
5. Build and run an API endpoint
6. Test it with real text
7. Extend it with local LLMs (optional Ollama section)

This module brings the entire workshop together:
**From theory → RAG → app building → local LLM integration**.
