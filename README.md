# 📄 PDF Chat Assistant — By Salma Bibi

AI-powered RAG chatbot — upload 2 PDFs and ask any question. Built with Python, Streamlit, Gemini API.

🔗 **Live Demo:** [pdf-chat-assistant-gemini](https://pdf-chat-assistant-gemini-dkpymfj77ttxxhwkldjdwx.streamlit.app/)

---

## 🚀 How to Run

### Step 1 — Install libraries
```bash
pip install -r requirements.txt
```

### Step 2 — Run the app
```bash
streamlit run pdf_rag_app.py
```

### Step 3 — In the browser
1. Paste your Gemini API key in the sidebar
2. Upload 1 or 2 PDF files
3. Click **Process PDFs**
4. Ask any question!

---

## 🔑 Get Gemini API Key (Free)
Go to: https://aistudio.google.com/app/apikey
Click "Create API Key" — it is free!

---

## 🧠 What This App Does — Step by Step

### Step 1: PDF Text Extraction
```python
def extract_text_from_pdf(uploaded_file):
    with pdfplumber.open(uploaded_file) as pdf:
        for page in pdf.pages:
            text += page.extract_text()
```
**What it does:** Opens the PDF file and reads all text from every page using `pdfplumber`.

---

### Step 2: Chunking
```python
def chunk_text(text, chunk_size=400, overlap=50):
    words = text.split()
    for i in range(0, len(words), step):
        chunk = " ".join(words[i : i + chunk_size])
```
**What it does:** Splits the PDF text into small pieces of 400 words each, with 50 word overlap between chunks. Overlap means no information is lost at the borders.

**Why:** A full PDF is too long to search. Small chunks make it easy to find exactly the relevant part.

---

### Step 3: Embeddings
```python
def get_embedding(text):
    result = genai.embed_content(model="models/gemini-embedding-001", content=text)
    return result["embedding"]
```
**What it does:** Converts each chunk into a list of numbers (called an embedding or vector) using Gemini's embedding model. These numbers represent the MEANING of the text.

**Why:** Computers cannot compare text directly. Numbers can be compared mathematically.

---

### Step 4: Cosine Similarity Search
```python
def cosine_similarity(vec_a, vec_b):
    dot = sum(a * b for a, b in zip(vec_a, vec_b))
    ...
    return dot / (mag_a * mag_b)

def find_top_chunks(query, chunk_store, top_k=4):
    query_vec = get_embedding(query)
    # Compare query vector with all chunk vectors
    # Return top 4 most similar chunks
```
**What it does:** When you ask a question, it converts your question to an embedding, then finds which chunks are closest in meaning using cosine similarity math.

**Why:** This is how RAG retrieval works — find meaning, not just keywords.

---

### Step 5: Prompt Building
```python
def build_prompt(question, retrieved_chunks):
    context = "\n".join([chunk["text"] for chunk in retrieved_chunks])
    prompt = f"Answer using ONLY this context:\n{context}\n\nQuestion: {question}"
```
**What it does:** Takes the top 4 relevant chunks and the user's question, builds one prompt for Gemini.

**Why:** We give Gemini only the relevant parts — not the whole PDF. This makes answers accurate and fast.

---

### Step 6: Gemini Generates Answer
```python
def ask_gemini(prompt):
    model = genai.GenerativeModel("gemini-2.5-flash")
    response = model.generate_content(prompt)
    return response.text
```
**What it does:** Sends the prompt to Gemini Flash, gets back a natural language answer.

---

## ✨ Features

- Upload up to 2 PDFs and ask questions about their content
- Answers generated only from your PDFs (RAG — no hallucination from outside knowledge)
- Shows which PDF and chunk each answer came from
- Dark theme UI with proper contrast (readable file names, buttons, and inputs)
- Question stays visible on screen while the answer is being generated

---

## 📁 Files
```
pdf_rag_app.py      ← Main app (all code here)
requirements.txt    ← Libraries to install
README.md           ← This file
```

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python | Main language |
| Streamlit | Web UI |
| pdfplumber | PDF text extraction |
| google-generativeai | Gemini API (embeddings + chat) |
| math (built-in) | Cosine similarity calculation |

**No heavy ML libraries needed** — pure Python + Gemini API does everything!

---

## 💡 What Makes This a RAG System?

**R** — Retrieval: finds the most relevant PDF chunks for your question  
**A** — Augmented: adds those chunks as context to the prompt  
**G** — Generation: Gemini generates the final answer using that context  

Without RAG, Gemini would answer from its training data and might hallucinate. With RAG, it only answers from YOUR uploaded PDFs.

---

Built by Salma Bibi | AI/ML Engineer