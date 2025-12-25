# ❌ **What Not To Do in Prompt Engineering**

Below are the most common mistakes students and professionals make when working with AI models.


### ### **1. Being Too Vague**

**Bad:**
“Explain AI.”

**Why it fails:**
No context, no target audience, no constraints.

**Fix:**
Specify role, audience, length, depth, and tone.

---

### **2. Mixing Multiple Unrelated Tasks in One Prompt**

**Bad:**
“Explain AI, summarize this text, and generate ideas for a project.”

**Why it fails:**
Models get confused; outputs become inconsistent.

**Fix:**
Break into separate prompts.

---

### **3. No Output Format**

**Bad:**
“Analyze this for me.”

**Fix:**
Always specify:

* JSON
* Bullet points
* Table
* Headings
* Length limits

---

### **4. Overstuffing Instructions**

**Bad:**
“Explain AI simply but also use advanced terms but also keep it short but also detailed.”

**Fix:**
One clear objective → optional constraints → clean structure.

<div style="page-break-after: always;"></div>

### **5. Conflicting or Impossible Instructions**

**Bad:**
“Give me 3 bullet points, each one 200 words long.”
<br></br>

**Fix:**
“Give me 3 bullet points, each one 200 characters long.”


### **6. Asking the Model to “Cite Sources”**

LLMs do **not** access real sources unless using RAG.

**Bad:**
“Give me your sources.”

**Fix:**
Use retrieval tools instead of demanding citations.

---

### **7. Not Constraining Creativity**

**Bad:**
“Rewrite this however you want.”

**Fix:**
State the style (formal, academic, humorous, technical, etc.).

---

### **8. Forgetting to Add Guardrails**

Students often forget to ask the model to:

* Avoid hallucinating
* Only answer from provided text
* Respond with “I don't know” if uncertain

---

### **9. No Examples (When Needed)**

Few-shot prompting can dramatically improve output.

---

### **10. Not Reviewing or Testing the Prompt**

A prompt needs iteration. Seeing a bad result means:

→ refine
→ test again
→ adjust constraints