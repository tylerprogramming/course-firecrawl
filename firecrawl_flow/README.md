# firecrawl_flow

A CrewAI Flow that searches the web with Firecrawl, summarizes each result with a one-agent crew, and writes a markdown report.

## Steps

`FireCrawlFlow` in `src/firecrawl_flow/main.py`:

1. `get_query`: prints the query and limit from the flow state.
2. `perform_search`: Firecrawl `app.search(...)` for the past week (`tbs="qdr:w"`), with markdown and links for each result.
3. `create_summary`: runs `SummaryCrew` once per result. It returns action items, news points, takeaways and a summary (the `Summary` model).
4. `save_search_result`: writes `search_results.md` in the current folder (`utils/file_operations.py`).

## Setup

Python 3.10 to 3.12 (`pyproject.toml`: `>=3.10,<3.13`). From this folder:

```bash
pip install uv
crewai install
```

Put these keys in a `.env` here or in the repo root (`load_dotenv()` searches parent folders, so either works):

```env
FIRECRAWL_API_KEY=fc-your-key-here
OPENAI_API_KEY=your-openai-key-here
```

The summary agent sets no `llm`, so crewAI uses its default OpenAI model (`gpt-4o-mini` in crewai 0.x).

## Run

```bash
uv run python -m firecrawl_flow.main
```

It asks for a query and a result limit (default 3). Do not use `crewai run` or `python src/firecrawl_flow/main.py`. The root README's "Usage" section explains why both fail.

## Files

- `src/firecrawl_flow/main.py`: the flow and `kickoff(query, limit)`.
- `src/firecrawl_flow/models.py`: `SearchResult`, `Summary`, `FireCrawlState`.
- `src/firecrawl_flow/crews/summary_crew/`: the summary agent and task.
- `src/firecrawl_flow/utils/file_operations.py`: the markdown report writer.
- `search_results.md`: a sample report.
- `src/firecrawl_flow/tools/custom_tool.py`: unused CrewAI template scaffolding.
