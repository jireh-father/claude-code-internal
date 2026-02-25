# System Reminder: CLAUDE.md 내용

> `<system-reminder>` 안에 `# claudeMd` 마크다운 헤더로 시작.
> 3개 파일의 내용이 `Contents of /path (설명):` 텍스트 레이블로 구분됨.

---

```xml
<system-reminder>
As you answer the user's questions, you can use the following context:
# claudeMd
Codebase and user instructions are shown below. Be sure to adhere to these instructions. IMPORTANT: These instructions OVERRIDE any default behavior and you MUST follow them exactly as written.

Contents of /Users/ilseo/.claude/CLAUDE.md (user's private global instructions for all projects):

# Global Claude Code Instructions

These instructions apply to all projects and override default behaviors.

## Documentation Requirements

### Before Adding or Modifying Features
- **Always check for existing planning documents or PRD (Product Requirements Document)** in the `.claude/docs/` directory or project root before making feature changes.
- If related documentation exists, **update it** to reflect the changes being made.
- If no documentation exists for the feature being modified, **create a new documentation file** describing the update (e.g., `.claude/docs/feature_name_update.md`).

## File Modification Rules

### What to Modify
- **Source code files only** unless explicitly instructed otherwise.
- Do NOT modify data files, log files, or configuration files unless the user specifically requests it.

### Thoroughness Requirements
- **Search exhaustively** for all files that need to be modified. Do not miss any related files.
- Be **extremely meticulous and detailed** when identifying files to change.
- Consider **all side effects** carefully before making changes.
- Check for:
  - Import statements that reference modified code
  - Tests that cover modified functionality
  - Type definitions and interfaces
  - Configuration files that reference modified components
  - Documentation that describes modified behavior

## Quality Assurance Process

### After Completing Modifications
1. **Review all changes** to verify they match the intended modifications.
2. **Check for syntax errors** in all modified files.
3. **Run relevant tests** to ensure nothing is broken.
4. **Verify no files were missed** that should have been updated.

### General Approach
- Do not rush. Be **careful and methodical**.
- Analyze thoroughly before making changes.
- Search comprehensively for related code.
- Modify with precision.
- Review with attention to detail.

## Interviewing
Follow the user instructions and interview me in detail using the AskUserQuestionTool about literally anything: technical implementation, UI & UX, concerns, tradeoffs, etc. but make sure the questions are not obvious. be very in-depth and continue interviewing me continually until it's complete. then, write the spec to a file.

Contents of /Users/ilseo/source/DeepShoppingAgent/CLAUDE.md (project instructions, checked into the codebase):

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DeepShoppingAgent is a Korean AI-powered shopping assistant that combines product knowledge crawling from the web, vector-based knowledge aggregation, and an interactive chatbot interface. The system uses LangChain/LangGraph agents with Elasticsearch for hybrid search (text + vector) and integrates with Gmarket for real-time product searches.

## Development Commands

### Running the Web Application
```bash
# Start Elasticsearch first (in separate terminal), do not run in local env
cd elasticsearch-9.2.0 && bin/elasticsearch

# Start FastAPI server
conda activate deepshoppingagent
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Knowledge Pipeline Scripts
```bash
# Crawl product knowledge from web
python scripts/crawl_web_knowledge.py --category "running shoes" --num-results 100 --user-location US

# Aggregate knowledge with vector deduplication
python scripts/aggregate_knowledges_by_embed_model.py \
  --input-dir ./crawling_results/success \
  --output-dir ./aggregated_results \
  --similarity-threshold 0.85

# Index knowledge to Elasticsearch
python scripts/ingest_web_knowledges.py \
  --input-dir ./crawling_results/success \
  --es-host localhost --es-port 9200
```

### Install Dependencies
```bash
pip install -r requirements.txt
playwright install chromium  # For web scraping
```

## Architecture

### Agent System (app/services/)
- **agent.py**: Main LangChain agent with shopping assistant system prompt. Uses `create_agent` from langchain.agents with Azure OpenAI.
- **deep_agent.py**: Alternative agent using `deepagents` library with planning capabilities (write_todos, file management).
- **free_agent.py**: Another agent variant.
- **AGENT_TYPE env var**: Controls which agent is loaded (`agent`, `deep_agent`, or `free_agent`).

### Tool Categories (app/services/)
- **tool.py**: Core search tools - `internet_search` (Tavily), `search_product_category`, `semantic_search_knowledges`, `semantic_search_products_*`, `count_knowledges_by_hybrid_search*`. All tools use Elasticsearch with vector embeddings (all-MiniLM-L6-v2, 384 dimensions).
- **shopping_tools.py**: E-commerce tools for address management, cart, orders, payments, delivery tracking, CS inquiries. Uses MySQL via aiomysql.
- **gmarket_tools.py**: Gmarket-specific tools for product search, detail scraping, reviews, Q&A. Uses BeautifulSoup for HTML parsing.

### API Layer (app/routers/)
- **chat.py**: SSE streaming endpoint `/api/chat` for real-time agent responses.
- **conversations.py**: CRUD for chat history persistence.
- **gmarket.py**: Direct Gmarket scraping endpoints.
- **embedding.py**: Embedding similarity analysis endpoints.

### Data Storage
- **Elasticsearch**: Product knowledge with vector embeddings (`knowledges` index). Supports kNN vector search + full-text hybrid queries.
- **MySQL**: Shopping data (orders, cart, addresses, CS) and chat history (conversations, messages tables).
- **InMemorySaver**: LangGraph checkpointer for agent conversation state.

### Frontend (templates/, static/)
- **index.html**: Main chat interface with SSE streaming, Gmarket search buttons, follow-up questions.
- **embedding.html**: Embedding similarity analysis tool.

## Environment Variables

Key variables in `.env`:
- `AGENT_TYPE`: `agent` | `deep_agent` | `free_agent`
- `AZURE_OPENAI_*`: Azure OpenAI credentials and deployment name
- `TAVILY_API_KEY`: For internet search
- `ELASTICSEARCH_HOST`: Default `http://localhost:9200`
- `EMBEDDING_MODEL_NAME`: Default `sentence-transformers/all-MiniLM-L6-v2`
- `MYSQL_*`: Database connection for shopping/chat data
- `LANGSMITH_API_KEY`: For tracing (project: `deep-shopping-agent`)

## Key Patterns

### Tool Development
All tools use the `@tool` decorator from langchain.tools and follow a pattern:
```python
@tool
async def my_tool(param: str) -> Dict[str, Any]:
    writer = _get_writer()  # For SSE streaming status updates
    writer("Tool status message")
    # ... tool logic
```

### Elasticsearch Queries
Tools combine kNN vector search with term filters:
- `semantic_query`/`semantic_query_list`: For vector similarity
- `keyword_query`/`keyword_query_list`: For exact matching
- Category, brand, product_name filters applied separately

### Agent Response Streaming
The agent streams via SSE with message types:
- `model_response`: AI text chunks
- `tool_status`: Tool execution status
- `end`: Stream completion


Contents of /Users/ilseo/.claude/projects/-Users-ilseo-source-DeepShoppingAgent/memory/MEMORY.md (user's auto-memory, persists across conversations):

# DeepShoppingAgent Memory

## Architecture (tool_v2.py, ~1026 lines)
- `semantic_search_knowledges` (line ~459): @tool, unified multi-condition search + counting
  - Returns `{products: [...], counting: {intersection_count, condition_counts, total_conditions}}`
  - Single ES query: function_score + terms agg + bucket_selector + sibling counting aggs
  - Statistics from per-product condition/opposite_condition sub-agg doc_counts (no extra ES queries)
- `count_knowledges` / `_count_knowledges`: DELETED (merged into semantic_search_knowledges)
- `knowledge_tools_v2.py` exports only `semantic_search_knowledges`

## ES Query Patterns
- Vector similarity: `(cosineSimilarity(params.qv, 'knowledge_vector') + 1.0) / 2.0` → [0,1]
- BM25 keyword: `1.0 / (1.0 + Math.exp(-_score))` → sigmoid normalization
- Product grouping: `terms` agg on `product_name.keyword` + `top_hits` sub-agg
- For "product" knowledge_type: uses only `knowledge_vector` (threshold 0.7)
- `bucket_selector` enforces AND across conditions at product-bucket level
- Condition sub-aggs use cosine sim script filter (doc_count = per-condition knowledge count)
- Sibling counting aggs: `counting_intersection` (all conditions script filter) + `counting_condition_{i}`

## Key Design Decisions (2026-02-09)
- Converted multi-condition functions from N ES queries → single ES query
- BM25 at document-level function_score, attribute_filters at document-level bool.filter
- Statistics: opposite_condition sub-aggs in products terms agg → no separate ES queries
- Counting merged into search: sibling aggs provide intersection + per-condition counts

# Environment

# currentDate
Today's date is 2026-02-25.

      IMPORTANT: this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task.
</system-reminder>
```
