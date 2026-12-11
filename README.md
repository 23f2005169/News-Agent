# Chronologicals of AI

Chronologicals of AI is a research and reading platform for AI news, tools, and releases. It presents a searchable, filterable feed of articles and a dedicated article view with subfield tagging, summaries, estimated reading time, and source metadata.

The repository contains both a TanStack Start frontend and a FastAPI companion service, plus Python scripts for cleaning, tagging, embedding, and uploading ingestion data into Supabase.

## Features

- Card-based feed ordered by published date
- Source filters for articles, course materials, arXiv papers, and GitHub tools
- Text search across titles and summaries with a local fallback
- Article detail pages for full summary text
- Subfield tags and estimated reading time
- Supabase-backed public article dataset
- Python ingestion pipeline for cleaning, LLM tagging, embeddings, and upserts
- FastAPI endpoints for semantic search and cached article explainers

## Tech stack

### Web application

- TanStack Start
- React 19
- TypeScript
- TanStack Router and TanStack Query
- Tailwind CSS 4
- Radix UI and shadcn-style components
- Supabase JavaScript client
- Vite
- Vitest

### API and data

- FastAPI
- Uvicorn
- Supabase / PostgreSQL
- sentence-transformers with `BAAI/bge-small-en-v1.5`
- OpenRouter or Anthropic-compatible chat APIs
- SQLAlchemy and Neo4j dependencies
- Docker Compose

## Repository structure

```text
src/
  components/        Shared UI and site header
  integrations/      Supabase and Lovable integration helpers
  lib/               Server functions and utilities
  routes/            TanStack file-based routes
backend/
  app/
    routers/         Search and explainer API routes
    services/        Embeddings, LLM, Supabase, and graph helpers
  tests/             Backend test files
scripts/
  run_pipeline.py    End-to-end JSONL ingestion pipeline
  clean_jsonl.py     Normalize and deduplicate raw scraped records
  tag_and_summarize.py
                     LLM subfield, entity, topic, and summary tagging
  generate_embeddings.py
                     Local BGE embedding generation
  push_to_supabase.py
                     Idempotent Supabase upserts
supabase/
  migrations/        Database schema
docs/
  AI_News_Agent_HLD_LLD.md
```

## Prerequisites

- Node.js 20 or later
- npm
- Python 3.11 or later
- A Supabase project for article data
- Optional API credentials for tagging and generated explanations

## Frontend setup

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend reads article records from the configured Supabase dataset. The repository also includes Lovable Cloud integration helpers and GitHub Pages deployment configuration.

Useful commands:

```bash
npm run build
npm run lint
npm run test
npm run format
npm run preview
```

## Backend setup

Create `backend/.env` or export environment variables in your shell:

```dotenv
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your-service-role-key

OPENROUTER_API_KEY=your-openrouter-key
LLM_MODEL=anthropic/claude-haiku-4.5
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

# Alternative to OPENROUTER_API_KEY
ANTHROPIC_API_KEY=your-anthropic-key

# Optional Neo4j configuration
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-password
```

Install and start the API:

```bash
cd backend
python -m pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API entry points:

| Route | Method | Purpose |
| --- | --- | --- |
| `/` | `GET` | Service health response |
| `/search/?q=...` | `GET` | Semantic item search |
| `/explain/{item_id}` | `GET` | Cached or generated article explanation |

The search and explainer routes require Supabase configuration. The explainer uses the target item's BGE embedding and returns cached prerequisite and related-item context when available.

## Docker Compose

The repository includes a Docker Compose setup for Postgres, Neo4j, and the FastAPI service:

```bash
docker compose up --build
```

Before starting, create `backend/.env` and provide the required backend environment variables. The default Compose configuration exposes FastAPI on port `8000`, Neo4j on `7474` and `7687`, and Postgres on `5432`.

## Ingestion pipeline

Raw JSONL records can be processed end to end with:

```bash
python scripts/run_pipeline.py \
  --input data/raw/example.jsonl \
  --source-type article
```

The pipeline runs these stages:

1. HTML and whitespace cleaning
2. Content-hash deduplication
3. LLM subfield, entity, topic, and summary generation
4. Local `bge-small-en-v1.5` embedding generation
5. Idempotent upsert to the `items` Supabase table

Additional pipeline utilities:

```bash
python scripts/audit_jsonl.py data/raw/example.jsonl
python scripts/generate_embeddings.py --input tagged.jsonl --output embedded.jsonl
python scripts/push_to_supabase.py --input embedded.jsonl --dry-run
python scripts/seed_kg_nodes.py
```

Set `OPENROUTER_API_KEY` or `ANTHROPIC_API_KEY` for tagging and `SUPABASE_URL` plus `SUPABASE_SERVICE_KEY` for database writes.

## Data model

The Supabase `items` table stores the public reading collection with fields including:

- `id`
- `title`
- `summary`
- `raw_text`
- `source_type`
- `source_url`
- `published_date`
- `scraped_category`
- `subfield_tag`
- `entities`
- `relates_to_topics`
- `word_count`
- `embedding`
- `kg_node_id`

Row-level security allows public reads of `items`. Supabase RPC functions such as `match_items` and `match_items_by_source` are used by the FastAPI search and explainer features and must exist in the target database.

## Current integration status

- The feed and article pages are implemented and read from Supabase.
- Source filtering, subfield display, and local title/summary search are implemented.
- The backend semantic-search route is implemented but is not yet connected to the frontend's `BACKEND_URL`.
- Article prerequisites and related suggestions are currently UI shells and await their production data integration.
- The explainer service can generate and cache explanations in `article_explainers`.
- The repository includes chronology, deduplication, and knowledge-graph design work; not every part described in `docs/AI_News_Agent_HLD_LLD.md` is implemented in the current application.

## Deployment

The GitHub Actions workflow builds the frontend with Node.js 20 and deploys `dist` to GitHub Pages on pushes to `main`. Configure the following repository variables for Supabase:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

This project is connected to Lovable. Push through GitHub and keep the active branch in a working state; Lovable syncs commits back into the editor.

## Documentation

- [Architecture, HLD, and LLD](docs/AI_News_Agent_HLD_LLD.md)
- [Frontend route conventions](src/routes/README.md)
- [Project roadmap](roadmap.md)
