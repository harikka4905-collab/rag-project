# 🤖 Qdrant Hybrid RAG Assistant

A Retrieval-Augmented Generation (RAG) application that answers questions about company policies using **Hybrid Search (Dense + Sparse Retrieval)** with Qdrant and Google Gemini.

## 🚀 Project Overview

This project combines semantic search and keyword-based search to retrieve relevant information from a pre-built Qdrant vector database.

The retrieved documents are passed to Google Gemini to generate context-based answers.

## ✨ Features

- Hybrid retrieval using Dense and Sparse embeddings.
- Qdrant vector database integration.
- Hugging Face sentence embeddings.
- BM25 sparse retrieval.
- Google Gemini for AI-powered responses.
- Streamlit interactive user interface.
- Displays retrieved document chunks for transparency.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | User interface |
| LangChain | RAG framework |
| Qdrant | Vector database |
| Hugging Face | Dense embeddings |
| FastEmbed BM25 | Sparse retrieval |
| Google Gemini | Language model |
| Python-dotenv | Environment variable management |

## 🏗️ Architecture

1. User enters a question through the Streamlit interface.
2. Dense and sparse retrieval are used through Qdrant Hybrid Search.
3. The top 3 relevant document chunks are retrieved.
4. Retrieved context is passed to Google Gemini.
5. Gemini generates an answer using the retrieved context.
6. The answer and retrieved chunks are displayed in Streamlit.

## 📁 Project Structure

```text
rag-project/
│
├── app.py
├── requirements.txt
├── .gitignore
├── .env
├── .rag/
└── qdrant_db/
```

**Note:** `.env`, `.rag`, and `qdrant_db` are local resources and are not committed to GitHub.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/harikka4905-collab/rag-project.git
```

### 2. Navigate to the project folder

```bash
cd rag-project
```

### 3. Create a virtual environment

```bash
python -m venv .rag
```

### 4. Activate the virtual environment (Windows)

```powershell
.\.rag\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the Gemini API key

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_google_gemini_api_key
```

Replace the placeholder with your actual Gemini API key.

### 7. Configure the Qdrant database

Place your existing Qdrant database folder in the project root.

The application expects:
- Database path: `./qdrant_db`
- Collection name: `company_policy`

The database must contain the pre-built collection required by the application.

### 8. Run the application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to access the application.

## 🔍 Example Usage

Ask questions about company policies, such as:

- What is the budget code for AI researchers?
- How many wellness days do employees receive?

The application retrieves relevant information and generates an answer using Gemini.

## 🔐 Security

- API keys are stored in `.env`.
- Environment files are excluded from Git.
- Virtual environments are excluded from Git.
- Local Qdrant database files are excluded from Git.

**Never upload your API keys or private credentials to GitHub.**

## 👩‍💻 Author

**Harikka**

GitHub: https://github.com/harikka4905-collab

---

⭐ If you find this project useful, consider giving the repository a star!
