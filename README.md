
````markdown
# 🌐 Multi-Agent AI System — Dynamic Query Routing

An intelligent **multi-agent system** that dynamically routes user queries to the most relevant specialized agent.  
This project combines **LLM-based reasoning** with **rule-based fallback logic** to deliver accurate and efficient information retrieval.

---

## 🚀 Overview

This system integrates multiple agents to handle different types of queries:
- 📄 **PDF RAG Agent** – Extracts and searches within uploaded documents.  
- 🌍 **Web Agent** – Retrieves real-time data from the internet.  
- 📚 **ArXiv Agent** – Fetches research papers from ArXiv.  
- 🧭 **Controller Agent** – Decides which agent to use based on query analysis.

The **Groq Mixtral-8x7b model** powers intelligent routing, while **rule-based fallback** ensures reliability in offline or ambiguous cases.

---

## 🏗️ Architecture

- **Backend**: FastAPI + Uvicorn (REST API)  
- **Frontend**: HTML5, CSS3, Vanilla JavaScript (AJAX)  
- **LLM & Embeddings**: Groq API + Sentence Transformers (MiniLM-L6-v2)  
- **Search & Retrieval**: FAISS, DuckDuckGo API, ArXiv API, PyMuPDF

```mermaid
graph TD
    A[User Query] --> B[Controller Agent]
    B -->|LLM Routing| C[Web Agent]
    B -->|LLM Routing| D[PDF RAG Agent]
    B -->|LLM Routing| E[ArXiv Agent]
    C --> F[Response]
    D --> F
    E --> F
````

---

## 🧠 Key Features

* 🔹 **Dynamic Agent Routing** — Hybrid LLM + rule-based decision engine
* 📑 **Document Search** — RAG pipeline using FAISS
* 🌐 **Live Web Retrieval** — DuckDuckGo API + scraping fallback
* 🧾 **Research Paper Access** — ArXiv API integration
* 🧰 **Real-Time Logging** — Query decisions stored in structured logs
* 🐳 **Easy Deployment** — Local + Docker support

---

## ⚡ Performance

| Component     | Avg. Response Time |
| ------------- | ------------------ |
| Total         | 0.4 – 1.2 s        |
| PDF Retrieval | 0.03 s             |
| Web Search    | 0.4 – 0.5 s        |
| ArXiv Search  | 1.5 – 2.5 s        |

Memory footprint ~650 MB (optimized with lazy initialization).

---

## 🧪 Limitations & Roadmap

**Current limitations:**

* Non-persistent FAISS index
* DuckDuckGo API rate limits
* Limited memory scalability

**Planned improvements:**

* Persistent DB with PostgreSQL
* Caching with Redis
* Context-aware conversation layer

---

## 📝 Project Structure

```
📁 project/
 ├── backend/
 │   ├── main.py
 │   ├── agents/
 │   └── utils/
 ├── frontend/
 │   ├── index.html
 │   └── script.js
 ├── requirements.txt
 ├── Dockerfile
 └── README.md
```

---

## 🧰 Tech Stack

* **Backend**: FastAPI, Pydantic, Uvicorn
* **AI**: Groq API, Sentence Transformers, FAISS
* **Data Handling**: PyMuPDF, NLTK, NumPy
* **APIs**: DuckDuckGo, ArXiv
* **Frontend**: HTML, CSS, JavaScript

---

## 📌 Usage (Basic Setup)

```bash
# Clone the repo
git clone https://github.com/<your-username>/multi-agent-system.git
cd multi-agent-system

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the server
uvicorn backend.main:app --reload
```

Visit: `http://localhost:3000` 🌍

---


```

---

Would you like me to make a **third version** that’s more **formal and research-paper style** (good for portfolios or LinkedIn)? 📝✨
```
