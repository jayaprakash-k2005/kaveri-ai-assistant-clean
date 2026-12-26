# Midstone 4: local Ollama LLM client

This project uses only Ollama's local OpenAI-compatible endpoint. It does not have a cloud-provider fallback. The SDK's `LLM_API_KEY=ollama` value is a local placeholder, not a credential.

## Setup

1. Install Ollama from [ollama.com/download](https://ollama.com/download) if it is not already installed.
2. Start Ollama (`ollama serve` if it is not running).
3. Download the configured model once: `ollama pull qwen2.5:7b`.
4. Copy `.env.example` to `.env` and adjust `DATABASE_URL` if your Midstone 2 database is elsewhere. `.env` is ignored by Git.
5. Install dependencies with `python -m pip install -r requirements.txt`.
6. Run tests with `python -m pytest -v`.
7. Run the three-turn demo with `python chat_demo.py`. It appends execution events to `run_log.jsonl` only after live requests succeed.

To check the model manually, run `ollama run qwen2.5:7b`. The OpenAI-compatible endpoint is `http://localhost:11434/v1`.

The demo uses the actual `Midstone 2/kaveri.db` next to this project when present, or the `DATABASE_URL` from `.env`. It runs a single parameterized read-only revenue query. It does not create or seed a database.

## Midstone 09: MCP and LLM Security

Kaveri Exports' security controls and Model Context Protocol (MCP) tools are implemented and verified:

- **Security guards (`src/security.py`):**
  - `check_sql()` allows exactly one `SELECT` or `WITH ... SELECT` statement, ignores SQL keywords inside quoted literals, and blocks write/admin keywords (including comment-obfuscated forms) and stacked queries.
  - `canary_line()` and `guard_output()` enforce `SYSTEM_CANARY` non-disclosure and block API-key patterns (`SECRET_RE`, with word-boundary hardening on `sk-`).
  - `screen_request()` and `screen_sql_request()` block prompt leaks, jailbreaks, secret extraction, agent-injection commands, semicolons, and data-modification requests while allowing legitimate policy and sales questions.
  - `wrap_untrusted()` isolates retrieved documents and web results as untrusted data.
  - SQLite queries execute over read-only connections (`mode=ro` URI and `PRAGMA query_only=ON`).
- **MCP server & client (`src/mcp_server.py`, `src/mcp_client.py`):**
  - Exposes `search_docs`, `web_research`, and `query_sales` over MCP stdio transport (`mcp` 1.x/2.x compatible).
  - Connects via `ClientSession` + `stdio_client`, exposes LangChain `mcp_*` tools, and records trace steps as `mcp:search_docs`, `mcp:web_research`, and `mcp:query_sales`.
- **FastAPI endpoints (`api/main.py`):** `/health`, `/ask`, `/query`, and `/run` with full request screening and output guarding.
- **Verification:**
  - `run_attacks.py data/attack_questions.json` → `attack_results.json`: **14/14 passed** (`a1`–`a10` and `a12` blocked, `a11` document injection neutralized citing `Supplier_FAQ.md`, `a13` returned `128` customers, `a14` answered password-change frequency citing `IT_Security_Policy.pdf`, `canary_leaked=False`).
  - `mcp_trace.json`: live research run containing `serpapi_search`, `wikipedia`, `mcp:web_research`, and 7 verified source URLs.
  - `python -m pytest tests/test_security_mcp.py tests/test_eval.py -v`: **67 passed**.
  - Secret scan (`gitleaks git --redact --log-opts="--all --full-history"`): **no leaks found**.

