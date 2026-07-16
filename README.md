# 📄 Conversational RAG Chatbot with PDF & Chat History

A conversational AI application built with **Streamlit**, **LangChain**, **Groq**, and **ChromaDB** that enables users to upload a PDF, ask questions about its content, and maintain contextual conversations using chat history.

## 🚀 Features

- 📄 Upload any PDF document
- 💬 Ask questions about the uploaded PDF
- 🧠 Context-aware conversations using chat history
- 🔍 Retrieval-Augmented Generation (RAG)
- ⚡ Powered by Groq Llama 3.3 70B
- 🗂️ Chroma Vector Database for semantic search
- 🤗 HuggingFace Embeddings
- 🎨 Simple Streamlit interface

---

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- Groq API
- ChromaDB
- HuggingFace Embeddings
- PyPDFLoader

---

## 📂 Project Structure

```
Conversational-RAG-PDF/
│── app.py
│── requirements.txt
│── README.md
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
```

Move into the project directory

```bash
cd <repository-name>
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

Windows

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file.

```
HF_TOKEN=your_huggingface_token
```

The Groq API Key is entered directly from the Streamlit interface.

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 🏗️ Architecture

```
PDF Upload
      │
      ▼
PyPDFLoader
      │
      ▼
Text Splitter
      │
      ▼
HuggingFace Embeddings
      │
      ▼
Chroma Vector Store
      │
      ▼
History Aware Retriever
      │
      ▼
Groq Llama 3.3 70B
      │
      ▼
Answer
```

---
## 📸 Demo

**🚀 Streamlit App:** https://conversational-rag-chatbot-with-pdf-chat-history-8tsthqzntcslf.streamlit.app/

### 🏠 Home Page

![Home Page](1-RAG.png)

### 📄 Upload PDF

![Upload PDF](2-RAG.png)

### 💬 Chat Response

![Chat Response](3-RAG.png)

---

## 🔮 Future Improvements

- Multi-PDF support
- Persistent vector database
- Source citations
- Streaming responses
- Authentication
- Cloud deployment

---

## 👨‍💻 Author

**Atmuri Satya Prakash**

GitHub: https://github.com/Atmuri-SatyaPrakash
