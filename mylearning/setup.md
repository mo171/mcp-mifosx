# Mifos MCP — Setup, Architecture & Testing Guide

This guide is designed for contributors joining the **`mcp-mifosx`** project. It assumes you already know **Python** and standard **tool calling / function calling**, and bridges those concepts to this repository.

---

## 1. What is Mifos?

**Mifos** (and its underlying open-source engine, **Apache Fineract**) is a core banking platform. 
- It powers financial institutions, microfinance organizations, and credit unions across the globe, serving over **100+ million unbanked and underbanked people**.
- It manages real banking entities: **Clients, Bank Accounts, Loans, Savings, Repayment Schedules, Interest Calculations, Collaterals, and KYC Documents**.
- The core engine (Apache Fineract) is written in Java and exposes a massive REST API with hundreds of endpoints and strict financial constraints.

---

## 2. What is MCP (Model Context Protocol)?

You already know **tool calling** (function calling) in Python:
```python
# Traditional Tool Calling:
# 1. You write a Python function
def get_loan(loan_id: int): ...
# 2. You write a JSON schema describing parameters
# 3. You pass the schema to an LLM
# 4. The LLM decides to call it and gives you JSON arguments
# 5. You execute the function and pass the result back
```

### The Problem MCP Solves
Before MCP, every AI framework had its own way of defining tools:
- OpenAI used `tools=[{"type": "function", ...}]`
- LangChain used `@tool` decorators with agent executors
- Claude Desktop needed custom integrations
- Cursor / LibreChat needed custom plugins

### What MCP Does
**MCP (Model Context Protocol)** was created by Anthropic as an open industry standard.
- Instead of re-writing your tools for every LLM provider, you write an **MCP Server** once.
- Any MCP-compliant client (Claude Desktop, LibreChat, Cursor, custom AI agents, n8n) connects to your server via standard input/output (`stdio`) or HTTP/SSE.
- The client automatically queries your server: *"What tools do you have?"* and your server responds with its catalog of tools and type definitions.

In Python, this project uses **`FastMCP`**, which makes exposing a tool as simple as:
```python
from fastmcp import FastMCP

mcp = FastMCP("Mifos-Banking-Agent")

@mcp.tool()
def get_client_details(client_id: int) -> dict:
    """Fetch details for a specific bank client by ID."""
    return {"id": client_id, "name": "Octavio Paz"}
```

---

## 3. Why is this MCP Server Needed?

Why can't an AI model just call the Apache Fineract banking REST API directly?

1. **API Complexity**: Fineract's API is huge and complex. Creating a loan requires specific payload structures, date formatting (`dd MMMM yyyy`), tenant headers (`Fineract-Platform-TenantId`), and lookup IDs that an LLM would easily hallucinate.
2. **Safety & Validation**: Financial actions involve real money. We cannot let an LLM send negative loan amounts or invalid interest rates.
3. **Stateless Adapter**: `mcp-mifosx` acts as the safety gate and translator. It validates inputs, ensures safe error handling, calls the bank backend, and translates banking errors into clear messages the AI can understand.

---

## 4. Does it Interact with AI in these Tool Calls?

A very common question: **"Does the MCP server itself call an AI model inside the tool execution?"**

> [!IMPORTANT]
> **No.** The MCP Server does NOT call an AI model. 
> The MCP Server is the **hands and feet** of the AI; the **AI Client** is the brain.

### The Complete Flow:
```
1. Human Officer
      │ "What is the status of loan #42 for client John?"
      ▼
2. AI Client (Brain: Claude / GPT-4 / Ollama)
      │ Analyzes query, checks available MCP tool list,
      │ decides to invoke tool: `get_loan_details(loan_id=42)`
      ▼
3. MCP Server (mcp-mifosx: Hands & Feet)
      │ 1. Receives tool call over MCP protocol (stdio/SSE)
      │ 2. Validates inputs (e.g., loan_id must be a positive integer)
      │ 3. Executes HTTP GET to Fineract: `/fineract-provider/api/v1/loans/42`
      │ 4. Formats bank JSON and returns it
      ▼
4. AI Client (Brain)
      │ Receives: `{"loanId": 42, "status": "Active", "principal": 5000}`
      │ Generates user response: "Loan #42 is Active with a principal of $5,000."
      ▼
5. Human Officer receives answer.
```

The MCP Server is strictly **stateless and deterministic**. It receives structured parameters, calls the bank REST API, and returns structured data.

---

## 5. Local Setup & Commands (Using `uv`)

This repository is already configured with `uv` (a fast Python package and virtual environment manager).

### Step 1: Navigate to the `python` directory
```powershell
cd c:\movin\opensource\mcp-mifosx\python
```

### Step 2: Virtual Environment Setup
The virtual environment has already been created in `python/.venv`. If you ever need to recreate it from scratch:
```powershell
uv venv .venv
uv pip install -r requirements.txt pytest ruff
```

### Step 3: Environment Configuration (`.env`)
The file `python/.env` has been created for local development:
```ini
# Core banking API target (dummy/local defaults)
MIFOSX_BASE_URL=https://localhost:8443/fineract-provider/api/v1
MIFOSX_USERNAME=mifos
MIFOSX_PASSWORD=password
MIFOSX_TENANT_ID=default
MIFOSX_SKIP_TLS_VERIFY=true

# Tool profile ('all' exposes all 49 tools during development)
MCP_AGENT_PROFILE=all
```

### Step 4: Running the Unit Tests
You can run all 167+ unit tests with `uv`:
```powershell
uv run pytest tests
```
Or activate the virtualenv in PowerShell:
```powershell
.\.venv\Scripts\activate
pytest tests
```

### Step 5: Running the MCP Server
To run the server on standard input/output (the default MCP transport):
```powershell
uv run python mcp_server.py
```

### Step 6: Testing Interactively with MCP Inspector
Anthropic provides a visual web inspector to test MCP tools in your browser:
```powershell
npx @modelcontextprotocol/inspector uv run python mcp_server.py
```
*(This starts a local web UI where you can see all tools, fill in arguments, and click "Run Tool").*

---

## 6. How Tests Mock API Responses (No Live Backend Needed!)

One of the best design choices in this repository is that **you do not need a live Apache Fineract server running on your machine to write tools and tests.**

Let's inspect an actual test from [`python/tests/test_create_loan.py`](file:///c:/movin/opensource/mcp-mifosx/python/tests/test_create_loan.py):

```python
from unittest.mock import patch
import pytest
from tools.domains.loans import create_loan
from tools.mcp_adapter import fineract_client

def test_individual_loan_uses_the_product_terms() -> None:
    # 1. Define the fake data Fineract would normally return
    fake_product_template = {
        "interestRatePerPeriod": 1.5,
        "interestType": {"id": 1, "value": "Flat"},
        "amortizationType": {"id": 0, "value": "Equal principal payments"},
        "interestCalculationPeriodType": {"id": 0, "value": "Daily"},
        "transactionProcessingStrategyCode": "principal-interest-penalties-fees-order-strategy",
    }

    # 2. Intercept HTTP calls using unittest.mock.patch
    with patch("tools.domains.loans.get_fineract_today", return_value="14 October 2026"), \
         patch.object(fineract_client, "execute_get", return_value=fake_product_template) as mock_get, \
         patch.object(fineract_client, "execute_post", return_value={"loanId": 9}) as mock_post:
        
        # 3. Call the Python domain function directly
        result = create_loan.func(client_id=3, principal=10000, term_months=12, product_id=4)
        
        # 4. Verify the function returned the mocked output
        assert result == {"loanId": 9}

    # 5. Verify the tool called the correct Fineract GET endpoint
    mock_get.assert_called_once_with("loans/template?templateType=individual&clientId=3&productId=4")

    # 6. Verify the tool sent the correct payload in the POST request
    endpoint, payload = mock_post.call_args.args
    assert endpoint == "loans"
    assert payload["clientId"] == 3
    assert payload["productId"] == 4
    assert payload["principal"] == 10000
    assert payload["interestRatePerPeriod"] == 1.5
```

### Why this is so powerful:
1. **`patch.object(fineract_client, "execute_get", return_value=...)`**:
   - Replaces the network call with a fake Python dictionary.
   - When the tool runs `fineract_client.execute_get(...)`, no HTTP request is made. It instantly receives `fake_product_template`.
2. **`mock_post.call_args`**:
   - Captures the exact endpoint and JSON payload that the tool prepared.
   - You can assert that the tool correctly translated the parameters into Fineract's expected format.
3. **Testing Error Handling**:
   - You can test what happens when Fineract is down or returns a 404 error without ever touching a real server:
   ```python
   with patch.object(fineract_client, "execute_get", return_value={"error": "Not Found", "status_code": 404}):
       result = create_loan.func(3, 10000, 12, product_id=99)
       assert "Could not load the terms of loan product 99" in result["error"]
   ```

---

## 7. Summary Checklist for Writing a New Tool

When you add a new tool to `mcp-mifosx`:
1. **Locate the domain file** in `python/tools/domains/` (e.g., `clients.py`, `loans.py`, or create a new one like `documents.py`).
2. **Write the domain function** with `@tool` and clear docstrings.
3. **Register the tool** in `python/mcp_server.py` using `@mcp.tool()` and `@safe_tool`.
4. **Add input validation** in `python/core/validation_engine.py` (if new parameter types are introduced).
5. **Write a unit test** in `python/tests/test_<feature>.py` using `unittest.mock.patch` to verify endpoint URLs and payloads.
6. **Run tests**:
   ```powershell
   uv run pytest tests/test_<feature>.py
   ```
