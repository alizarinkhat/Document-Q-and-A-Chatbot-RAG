# Document Q&A Chatbot (Django + RAG)


A Django REST API that lets an admin upload documents (DOCX), indexes them in a local vector store (ChromaDB), and answers user questions using only the content of those documents, through an LLM served by OpenRouter.

## Repository contents

This repository distributes the project as a single archive: **`Archive.zip`**. Download it and extract it before following the setup steps below.

## Features

- Upload and manage documents through the admin-only Documents API
- Automatic text extraction from `.docx` files (paragraphs and tables)
- Chunking and embedding into ChromaDB for retrieval
- Question answering (RAG) that cites its sources and refuses to answer beyond the documents
- Stored question/answer history linked to the source documents

## Tech stack

- Python 3.14, Django 6, Django REST Framework
- ChromaDB, LangChain, OpenAI-compatible client
- OpenRouter as the LLM gateway
- SQLite, Docker / Docker Compose

## Setup

### 1. Extract and create a virtual environment

```bash
unzip Archive.zip
cd <extracted-folder>
python3 --version
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 2. Create the `.env` file

Copy `env.example` (in the project root) to `.env` and fill in the values:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here   # a valid OpenRouter key is required
OPENROUTER_MODEL=openai/gpt-4o-mini              # default model; change if needed
SECRET_KEY=your_django_secret_key_here
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
```

### 3. Database and server

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py check
python manage.py runserver 127.0.0.1:8000
```

Endpoints:

- Admin: http://127.0.0.1:8000/admin/
- Documents: http://127.0.0.1:8000/api/documents/
- Questions: http://127.0.0.1:8000/api/questions/

### Option: Docker Compose

Create the `.env` file as described above, then:

```bash
docker compose up --build
```

In another terminal, create an admin user:

```bash
docker compose exec web python manage.py createsuperuser
```

The API is then available at http://127.0.0.1:8000.

## API overview

| Endpoint | Methods | Access | Description |
|---|---|---|---|
| `/api/documents/` | GET, POST, PUT, PATCH, DELETE | Admin | Manage documents; uploads are processed and indexed automatically |
| `/api/questions/` | GET | Public | List previous questions and answers |
| `/api/questions/` | POST | Public | Ask a question; returns the generated answer and its sources |

## Notes

- Answers are generated only from retrieved document chunks. If the documents do not contain the answer, the system says so.
- Keep `.env` private and never commit your API keys.
