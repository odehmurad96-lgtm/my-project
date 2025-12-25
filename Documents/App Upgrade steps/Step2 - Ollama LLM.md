# 🔁 Replace Mock LLM with **Phi 3 (Ollama)**

We will **only touch one file**:
`app/llm.py`

Everything else stays the same ✅

---

## ✅ Prerequisites (Quick Check)

Make sure:

```bash
ollama run phi3
```

works in your terminal **before running Flask**.

Ollama must be running locally on:

```
http://localhost:11434
```

---

## 📦 Update `requirements.txt`

Add `requests`:

```text
flask
requests
```

Install requests library:

```bash
pip install requests
```

<div style="page-break-after: always;"></div>


## 🧠 **Updated `app/llm.py` (Llama 3 via Ollama)**

Replace the entire file with this:

```python
import requests

OLLAMA_URL = "http://localhost:11434/api/generate"
MODEL_NAME = "phi3"


def call_phi3(prompt: str) -> str:
    """
    Calls Llama 3 locally using Ollama.
    """

    payload = {
        "model": MODEL_NAME,
        "prompt": prompt,
        "stream": False
    }

    response = requests.post(OLLAMA_URL, json=payload, timeout=60)

    if response.status_code != 200:
        raise RuntimeError(
            f"Ollama error: {response.status_code} - {response.text}"
        )

    return response.json()["response"]
```

---

## 🔁 Update `app/routes.py`

Change **only one line**.

### ❌ Before

```python
from app.llm import mock_llm
```

### ✅ After

```python
from app.llm import call_phi3
```
<div style="page-break-after: always;"></div>

And inside the endpoint:

### ❌ Before

```python
result = mock_llm(prompt)
```

### ✅ After

```python
result = call_phi3(prompt)
```

---

## ▶️ Run the App

### Start Ollama (if not already running)

```bash
ollama run phi3
```

(You can exit after the model loads — Ollama keeps the server alive.)

---

### Start Flask

```bash
python run.py
```

<div style="page-break-after: always;"></div>


## 🧪 Test the Endpoint

```bash
curl -X POST http://127.0.0.1:5000/generate \
     -H "Content-Type: application/json" \
     -d '{"text": "Generative AI is changing how software is built."}'
```

### ✅ Expected Response

```json
{
  "prompt_used": "...",
  "result": "• Generative AI is transforming software development...\n• ..."
}
```

This is now **real LLM output**, not a mock.

---

## 🏗️ Architecture (Still Clean)

```
Request
 → Prompt Template
 → Llama 3 (Ollama)
 → Structured Response
```

Same app.
Better brain 🧠.
