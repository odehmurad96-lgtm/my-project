# 🦙 Local LLM Setup Guide — Ollama

## 🎯 Goal

Run a **free, open-source Large Language Model locally** on your machine
→ No API keys
→ No internet after download
→ Perfect for learning & experimentation

---

## 🖥️ System Requirements

* **OS:** Windows, macOS, or Linux
* **RAM:** 8 GB minimum (16 GB recommended)
* **Disk space:** ~5–10 GB per model
* **Python:** Optional (only needed if you integrate with Python apps)

---

## 📥 Step 1 — Install Ollama

### 🔹 macOS

```bash
brew install ollama
```

Or download directly from the website:

> [https://ollama.com](https://ollama.com)

---

### 🔹 Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

---

### 🔹 Windows

1. Go to: [https://ollama.com](https://ollama.com)
2. Download the Windows installer
3. Run the installer
4. Restart your terminal if needed

<div style="page-break-after: always;"></div>

## ✅ Step 2 — Verify Installation

Open a terminal and run:

```bash
ollama --version
```

If you see a version number → 🎉 Ollama is installed correctly.

---

## 🤖 Step 3 — Download & Run Your First Model

### Recommended beginner model:

```bash
ollama run llama3
```

Other good options:

```bash
ollama run mistral
ollama run phi3
ollama run deepseek-coder
```

📌 First run will **download the model** (this may take a few minutes).

---

## 💬 Step 4 — Chat with the Model (Terminal)

Once the model is running, you can type:

```text
Explain prompt engineering in simple terms.
```

To exit:

```text
Ctrl + D
```
<div style="page-break-after: always;"></div>

## 🌐 Step 5 — Run Ollama as a Local API

Ollama automatically starts a **local server** at:

```
http://localhost:11434
```

You can now connect:

* Python apps
* Flask
* LangChain
* Any HTTP client

---

## 🐍 Step 6 — Use Ollama with Python (Optional)

### Install dependency:

```bash
pip install requests
```

### Example Python call:

```python
import requests

url = "http://localhost:11434/api/generate"

payload = {
    "model": "llama3",
    "prompt": "Explain RAG in one paragraph",
    "stream": False
}

response = requests.post(url, json=payload)
print(response.json()["response"])
```

## 🔄 Step 7 — List Installed Models

```bash
ollama list
```

<div style="page-break-after: always;"></div>

## 🧹 Step 8 — Remove a Model (Optional)

```bash
ollama rm llama3
```

---

## ⚠️ Common Issues & Fixes

### ❌ Ollama command not found

* Restart terminal
* Restart computer
* Reinstall Ollama

---

### ❌ Model is slow

* Try smaller models:

  * `phi3`
  * `mistral`
* Close other apps
* Ensure at least 8 GB RAM

---

### ❌ Port already in use

* Ollama uses `11434`
* Stop other services using that port
