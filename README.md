# DocuParse

**Full-Stack AI Document Intelligence & Academic Paper Analysis Platform**

DocuParse is an AI-powered platform for analyzing academic papers and complex PDFs. It combines multimodal PDF processing (text, images, and tables) with hybrid retrieval and OpenAI-powered learning workflows to help users read, understand, and study documents interactively.

## Features

- **Multimodal PDF Processing:** Extracts and processes text, images, and tables from PDF documents in a unified pipeline.
- **Hybrid Retrieval (RAG):** Combines BM25 keyword search with vector search in Qdrant DB for more accurate document discovery.
- **Interactive AI Workflows:**
  - Automated quiz generation
  - Personalized study plans
  - Intelligent note-taking
  - Interactive document chat powered by OpenAI models
- **Rate Limiting & Protection:** Multi-tiered rate limiting backed by Redis to protect expensive AI endpoints from spam and overuse.

## Tech Stack

- **Frontend:** Next.js, React Query (TanStack Query), Zustand, Tailwind CSS
- **Backend:** Python, FastAPI
- **Databases & Storage:** Qdrant (Vector DB), Supabase
- **Caching & Rate Limiting:** Redis
- **AI / LLM:** OpenAI API

## Getting Started

### 1. Clone the repository

```bash
git clone [https://github.com/happydagar6/Docuparse.git](https://github.com/happydagar6/Docuparse.git)
cd Docuparse
```

### 2. Backend Setup (FastAPI)

```bash
# Navigate to your backend directory
cd backend

# Create and activate a virtual environment
python -m venv venv

# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the FastAPI server
uvicorn main:app --reload
```

### 3. Frontend Setup (Next.js)

```bash
# Navigate to your frontend directory
cd frontend

# Install dependencies
pnpm install

# Start the dev server
pnpm dev
```

### 4. Environment Variables

Configure your `.env` files with your OpenAI, Qdrant, Supabase, and Redis credentials:

```env
# Backend (.env)
OPENAI_API_KEY=your_openai_api_key
QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
REDIS_URL=redis://localhost:6379

# Frontend (.env.local)
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## Author

**Kapil Dagar**
- GitHub: [@happydagar6](https://github.com/happydagar6)
- LinkedIn: [linkedin.com/in/kapil-dagar](https://linkedin.com/in/kapil-dagar)

## License

MIT
