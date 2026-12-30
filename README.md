# Multi-PDF RAG Chatbot

A Streamlit chatbot that answers questions about uploaded PDF files using Retrieval-Augmented Generation (RAG).

## Features

- Upload and process multiple PDF files
- Extract text from PDF documents
- Split text into searchable chunks
- Create Gemini embeddings
- Store and search chunks with FAISS
- Answer questions with Groq
- Maintain conversation history during the Streamlit session

## Requirements

- Windows PowerShell
- Python 3.14 or a compatible Python 3.x version
- A Groq API key
- A Google Gemini API key

## Setup

Open PowerShell in the project directory:

```powershell
cd "C:\Users\kavya\RAG Project"
```

Create a virtual environment:

```powershell
py -3.14 -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r ".vscode\requirements.txt"
```

## Environment Variables

Copy `.env.example` to `.env`:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and add your real keys:

```dotenv
GROQ_API_KEY=your-groq-api-key
GEMINI_API_KEY=your-gemini-api-key
GROQ_MODEL=openai/gpt-oss-120b
```

The app accepts `GEMINI_API_KEY` or `GOOGLE_API_KEY`.

Never commit `.env` or real API keys. `.env` is ignored by `.gitignore`.

## Run the App

With the virtual environment activated:

```powershell
streamlit run app.py
```

Or without activating:

```powershell
& ".\.venv\Scripts\python.exe" -m streamlit run app.py
```

Open:

```text
http://localhost:8501
```

## Usage

1. Upload one or more PDF files from the sidebar.
2. Click **Process PDFs**.
3. Wait for the text extraction, chunking, embedding, and FAISS index creation.
4. Enter a question and click **Submit**.
5. Use **Clear Chat History** to remove conversation memory.

## Large PDF Processing

Streamlit's 200 MB upload limit is only the maximum upload size. It does not change Gemini's API quota.

Large text-based PDFs can create many embedding requests. The Gemini free tier has request limits. If the app displays `429 RESOURCE_EXHAUSTED`, wait for the retry delay shown in the error or use a paid Gemini API plan with a higher quota.

## Project Files

- `app.py` - Streamlit application and RAG logic
- `.env.example` - Example environment variable names
- `.gitignore` - Files excluded from Git
- `.vscode/requirements.txt` - Python dependencies
- `.vscode/settings.json` - VS Code Python settings

## Security

- Keep `.env` local.
- Rotate API keys immediately if a real key was committed or exposed.
- Do not paste real API keys into issues, screenshots, README files, or chat messages.
