# Genie

A local, open-source take on [Databricks Genie](https://www.databricks.com/product/genie): upload Excel workbooks, ask questions in plain English, and get back the SQL, the result table, and a written answer.

```
Excel / CSV  →  SQLite tables  →  your question  →  LLM-written SQL  →  result  →  LLM narrative
```

## What it does

- **Import spreadsheets.** Every sheet in a workbook becomes a SQLite table. Headers are normalised to safe `snake_case` names, empty rows/columns are dropped, dates and booleans are converted, and a catalog tracks row counts and column mappings.
- **Bring your own model.** Paste an OpenRouter API key and pick any model id. The key lives in Streamlit session memory only — it is never written to disk.
- **Ask in plain English.** The LLM sees the database schema plus a few sample rows, writes SQLite SQL, and the app runs it read-only. If the query fails, the error is sent back once for an automatic repair.
- **Get a real answer.** Results appear as a dataframe with CSV download, the generated SQL is shown in an expander, and the LLM narrates the numbers. Follow-up questions use prior turns for context.
- **Try it instantly.** A sample two-sheet sales workbook is generated locally from a button in the app.

## Quick start

Requires Python 3.10+.

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
streamlit run app.py
```

With plain pip:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Open <http://localhost:8501>. Then:

1. Paste an OpenRouter key from <https://openrouter.ai/keys> into the sidebar.
2. Click **Load sample workbook**, or upload your own `.xlsx` / `.xlsm` / `.xls` / `.csv`.
3. Ask something like *"Which region had the highest revenue, and how did it trend by month?"*

## Configuration

Environment variables (a `.env` file is read automatically):

| Variable | Default | Purpose |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | empty | Pre-fills the key field |
| `GENIE_MODEL` | `openai/gpt-4o-mini` | Default OpenRouter model id |
| `OPENROUTER_BASE_URL` | `https://openrouter.ai/api/v1` | Any OpenAI-compatible gateway |
| `GENIE_DB_PATH` | `data/genie.db` | SQLite database location |
| `GENIE_DATA_DIR` | `data/` | Data directory fallback |
| `GENIE_APP_URL` | local placeholder | Sent as HTTP-Referer to OpenRouter |

Set them in a `.env` (see `.env.example`) or in the shell before starting the app.

## How a question flows

1. `genie/db.py` renders the schema: tables, row counts, columns and three sample rows per table.
2. `genie/prompts.py` builds a strict SQL-generation prompt (SQLite dialect, single read-only statement, `CANNOT_ANSWER:` when the data cannot answer).
3. `genie/llm.py` calls OpenRouter through the OpenAI SDK and extracts the SQL.
4. `genie/db.py` wraps the statement in an outer `LIMIT`, opens the database with a read-only URI and `PRAGMA query_only=1`, and aborts queries that exceed 20 seconds.
5. On a SQL error, the model gets the error and one chance to repair the query.
6. The result (up to 40 rows for context) goes back to the model for a short markdown answer.
7. The UI shows the answer, the result table, a CSV download, and the SQL.

## Safety and privacy

- Query execution is physically read-only: the connection uses SQLite's `mode=ro` URI plus `query_only`, and only a single `SELECT`/`WITH` statement is accepted.
- Results are capped at 500 rows and 20 seconds to protect the UI.
- **Your data leaves this machine when you ask a question.** The question, schema, sample rows, and result sample are sent to OpenRouter (and from there to the model provider) using your key. Tables themselves stay in `data/genie.db`.
- The app has no authentication and is intended to run locally. Do not expose the Streamlit port publicly as-is.

## Project layout

```
app.py                 Streamlit UI: sidebar, chat, uploads, sample data
genie/
  ask.py               end-to-end question pipeline
  config.py            paths, limits, model defaults
  db.py                catalog, schema introspection, guarded query execution
  ingest.py            Excel/CSV → cleaned pandas → SQLite tables
  llm.py               OpenRouter client, SQL extraction, error mapping
  prompts.py           SQL-generation and answer prompts
  sample.py            generated demo workbook
tests/test_core.py     ingestion, query guard, pipeline tests
streamlit config: .streamlit/config.toml
```

## Tests

```bash
python -m unittest discover -s tests -v
```

The suite covers multi-sheet ingestion, header sanitisation, read-only enforcement, row caps, malformed SQL, and the ask/repair pipeline (with a fake LLM).

## Current limitations

- One SQLite file per app; there is no multi-user workspace or permissions layer.
- `.xlsb` is not supported; `.xlsx`, `.xlsm`, `.xls` and `.csv` are.
- Excel formulas are read as cached values via openpyxl; recalculation is not performed.
- No charts yet — results are tables plus the written answer.

## License

MIT License — Copyright (c) 2026 Ameen Araf Ali Khan. See [LICENSE](LICENSE).
