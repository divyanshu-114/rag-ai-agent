
# RAG Agent with OpenRouter & Inngest

A Retrieval-Augmented Generation (RAG) system that uses OpenRouter for LLM inference (GPT-4o-mini, etc.) and embeddings, Qdrant as a vector database, Inngest for durable execution workflows, and Streamlit for the user interface.

## Tech Stack
- **Backend:** FastAPI, Python 3.14
- **Orchestration:** [Inngest](https://www.inngest.com/)
- **Frontend:** Streamlit
- **Vector Database:** [Qdrant](https://qdrant.tech/)
- **LLM Provider:** [OpenRouter](https://openrouter.ai/) (compatible with OpenAI client)

## Prerequisites
- **Python 3.12+** (Project uses `uv` for dependency management)
- **Node.js** (Required for Inngest CLI)
- **Docker** (Recommended for running Qdrant locally)

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repo-url>
   cd ai-agent
   ```

2. **Install Python dependencies**:
   ```bash
   # Using uv (recommended)
   uv sync
   # Or using pip
   pip install -r requirements.txt
   ```

3. **Set up environment variables**:
   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=sk-or-v1-...  # Your OpenRouter API Key
   INNGEST_SIGNING_KEY=dummy    # Can be a dummy value for local dev
   INNGEST_API_BASE=http://127.0.0.1:8288/v1
   ```

## Running the Application

For the system to work, you need to run four components simultaneously. It is recommended to use separate terminal tabs.

### 1. Start Vector Database (Qdrant)
Run Qdrant using Docker:
```bash
docker run -p 6333:6333 -p 6334:6334 qdrant/qdrant
```
*Note: The code defaults to looking for Qdrant at `http://localhost:6333`.*

### 2. Start Backend Server
This runs the FastAPI app which hosts the Inngest functions.
```bash
uv run uvicorn main:app --reload
```

### 3. Start Inngest Dev Server
This handles the event-driven workflows.
```bash
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

### 4. Start Frontend
Launch the Streamlit interface.
```bash
uv run streamlit run streamlit_app.py
```

## Features
- **PDF Ingestion**: Upload a PDF via the Streamlit UI. The backend splits the text into chunks, generates embeddings using OpenRouter, and stores them in Qdrant.
- **Q&A**: Ask questions about the uploaded content. The system retrieves relevant chunks from Qdrant and uses the LLM to generate an answer.

## Troubleshooting

### Qdrant Connection Issues
If you see errors related to `QdrantClient`, ensure your Docker container is running and accessible at port 6333.
*Note: This project uses `client.query_points(...)` for searching, compatible with newer `qdrant-client` versions.*

### Poor Search Results
If you switch embedding providers (e.g., from OpenAI to OpenRouter) or models, **you must clear your vector database** and re-ingest your documents. The embedding vectors are incompatible between different models.
To reset:
1. Stop the Qdrant container.
2. Remove the `qdrant_storage` directory (if using local storage mapping).
3. Restart Qdrant and re-upload your PDFs via the UI.
