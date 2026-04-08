# RAG Contextual Retrieval — n8n Workflow

An n8n workflow implementing **Contextual Retrieval** — an advanced RAG technique that improves document chunk retrieval accuracy by enriching each chunk with its surrounding context before embedding.

![Workflow Preview](workflow-preview.png)

## What it does

This workflow handles two things:

**Document ingestion pipeline:**
- Accepts PDF, DOCX, or plain text files
- Splits documents into chunks (5 000 chars with overlap)
- For each chunk — uses GPT-4.1-nano to generate a short context summary situating the chunk within the full document
- Stores enriched chunks + embeddings in Supabase (pgvector)

**Chat interface:**
- Users chat via n8n's built-in chat trigger
- AI Agent (GPT-4o-mini) retrieves relevant chunks from the vector store
- Postgres-backed conversation memory for multi-turn dialogue

## Stack

| Component | Tool |
|-----------|------|
| Orchestration | n8n |
| LLM (chat) | OpenAI GPT-4o-mini |
| LLM (contextualization) | OpenAI GPT-4.1-nano |
| Embeddings | OpenAI text-embedding-ada-002 |
| Vector store | Supabase (pgvector) |
| Chat memory | PostgreSQL |
| Doc parsing | n8n Extract from File (PDF), docx-converter node |

## Why Contextual Retrieval?

Standard RAG splits documents into chunks and embeds them as-is. When chunks are retrieved in isolation, they often lose context — a chunk saying *"the revenue increased by 12%"* doesn't say compared to what, or in what period.

Contextual Retrieval (from [Anthropic's research](https://www.anthropic.com/news/contextual-retrieval)) prepends each chunk with a brief AI-generated summary of where that chunk fits in the document before embedding. This significantly improves retrieval precision.

## How to use

1. Import `RAG Contextual Retrieval.json` into your n8n instance
2. Configure credentials:
   - OpenAI API key
   - Supabase API key + project URL
   - PostgreSQL connection (for chat memory)
3. Create the Supabase table and `match_documents_yt` RPC function (pgvector setup)
4. Activate the workflow and use the chat trigger to start querying your documents

## Supabase setup

Run this in the Supabase SQL editor to create the required table and match function:

```sql
-- Enable pgvector
create extension if not exists vector;

-- Documents table
create table documents_yt (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

-- Match function
create or replace function match_documents_yt(
  query_embedding vector(1536),
  match_count int default 5,
  filter jsonb default '{}'
) returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
) language plpgsql as $$
begin
  return query
  select
    id,
    content,
    metadata,
    1 - (embedding <=> query_embedding) as similarity
  from documents_yt
  where metadata @> filter
  order by embedding <=> query_embedding
  limit match_count;
end;
$$;
```

## License

MIT
