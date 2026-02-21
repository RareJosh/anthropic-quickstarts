# CLAUDE.md — Anthropic Quickstarts

This file provides guidance for AI assistants working in this repository.

## Repository Overview

`anthropic-quickstarts` is a monorepo containing three independent demo applications that showcase different Claude/Anthropic API capabilities. Each project lives in its own top-level directory with its own dependencies, tooling, and README.

```
anthropic-quickstarts/
├── computer-use-demo/       # Python/Streamlit — Claude controls a desktop
├── customer-support-agent/  # Next.js — Claude-powered support chat with RAG
├── financial-data-analyst/  # Next.js — Claude analyzes financial data + charts
├── pyproject.toml           # Root-level pyright config (computer-use-demo)
├── .pre-commit-config.yaml  # Pre-commit hooks (scoped to computer-use-demo/)
└── README.md
```

Each project is self-contained. Changes to one project do not affect the others. Always `cd` into the relevant project directory before running commands.

---

## Project 1: computer-use-demo

A Docker-based Python application where Claude 3.5 Sonnet controls a virtual Ubuntu desktop via the Computer Use beta API.

### Stack
- **Language**: Python 3.11.6
- **UI**: Streamlit
- **API**: Anthropic Python SDK (`anthropic[bedrock,vertex]>=0.37.0`) with Computer Use beta
- **Linting/formatting**: Ruff (`ruff.toml`)
- **Type checking**: Pyright
- **Tests**: pytest + pytest-asyncio
- **Runtime**: Docker (Ubuntu 22.04 base image with Xvfb, noVNC, x11vnc, Firefox ESR)

### Key files
| File | Purpose |
|------|---------|
| `computer_use_demo/loop.py` | Core agentic loop — calls Anthropic API, dispatches tool calls |
| `computer_use_demo/streamlit.py` | Streamlit UI entry point |
| `computer_use_demo/tools/` | Tool implementations: `computer.py`, `bash.py`, `edit.py`, `collection.py` |
| `computer_use_demo/tools/base.py` | `BaseAnthropicTool`, `ToolResult`, `CLIResult`, `ToolFailure`, `ToolError` |
| `image/` | Docker image startup scripts (Xvfb, VNC, noVNC, tint2) |
| `Dockerfile` | Multi-service container setup |
| `pyproject.toml` | Pyright venv config + pytest options |
| `ruff.toml` | Ruff lint/format rules |

### API providers
The app supports three providers (selectable via Streamlit sidebar):
- `anthropic` — Direct API with `ANTHROPIC_API_KEY`
- `bedrock` — AWS Bedrock with boto3 credentials
- `vertex` — Google Vertex AI with `CLOUD_ML_REGION` env var

Default models are declared in `PROVIDER_TO_DEFAULT_MODEL_NAME` in `loop.py`.

### Development setup
```bash
cd computer-use-demo
./setup.sh          # Creates .venv, installs dev-requirements.txt, installs pre-commit hooks
source .venv/bin/activate
```

### Running locally (Docker)
```bash
cd computer-use-demo
docker build -t computer-use-demo .
docker run -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
           -p 8501:8501 -p 5900:5900 -p 6080:6080 -p 8080:8080 \
           computer-use-demo
```

Services exposed by the container:
- `8501` — Streamlit UI
- `5900` — VNC
- `6080` — noVNC (browser-based VNC)
- `8080` — Landing page

### Running tests
```bash
cd computer-use-demo
pytest tests/                      # Run all tests
pytest tests/loop_test.py          # Test agentic loop (uses mocks)
pytest tests/tools/bash_test.py    # Test bash tool
pytest tests/tools/computer_test.py
pytest tests/tools/edit_test.py
```

Tests mock the Anthropic client; no real API key is needed.

### Linting and type checking
```bash
cd computer-use-demo
ruff check .           # Lint
ruff format .          # Format
pyright                # Type check (requires .venv activated)
```

Pre-commit hooks run ruff (autofix + lint + format) and pyright automatically on `git commit` and `git push` for files under `computer-use-demo/`.

### Core architecture

The `sampling_loop` in `loop.py` is an async loop:
1. Optionally trims old screenshots from the message history (`_maybe_filter_to_n_most_recent_images`)
2. Calls `client.beta.messages.with_raw_response.create(...)` with the `computer-use-2024-10-22` beta flag
3. Dispatches any `tool_use` content blocks to `ToolCollection.run()`
4. Appends tool results back to the messages list
5. Exits when a response contains no tool calls

`ToolResult` is a frozen dataclass with fields `output`, `error`, `base64_image`, and `system`. Tools return subclasses (`CLIResult`, `ToolFailure`) or raise `ToolError`.

### Conventions
- All tool classes implement `BaseAnthropicTool` (abstract `__call__` and `to_params`)
- Use `StrEnum` for enumerations (`APIProvider`, `Sender`)
- Ruff rules enforced: A, ASYNC, B, E, F, I, PIE, RUF200, T20, UP, W (E501 and ASYNC230 ignored)
- Python 3.11.6 — use modern type hints (`X | Y`, `list[T]`)

---

## Project 2: customer-support-agent

A Next.js 14 customer support chat application. Claude answers user questions using RAG context retrieved from an AWS Bedrock Knowledge Base.

### Stack
- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **AI**: `@anthropic-ai/sdk ^0.27.1` + `@ai-sdk/anthropic ^0.0.34`
- **RAG**: AWS Bedrock Agent Runtime (`@aws-sdk/client-bedrock-agent-runtime`)
- **UI**: React 18, Tailwind CSS, Radix UI primitives, shadcn/ui
- **Markdown rendering**: `react-markdown` + `rehype-highlight` + `rehype-raw`
- **Runtime**: Node.js ≥18.17.0

### Key files
| File | Purpose |
|------|---------|
| `app/api/chat/route.ts` | POST handler — RAG retrieval + Claude call + Zod validation |
| `app/lib/utils.ts` | `retrieveContext()` — AWS Bedrock RAG retrieval; `cn()` utility |
| `app/lib/customer_support_categories.json` | Category definitions for inquiry classification |
| `config.ts` | Build-time feature flags for sidebar visibility |
| `components/ChatArea.tsx` | Main chat UI |
| `components/LeftSidebar.tsx` / `RightSidebar.tsx` | Optional sidebars |
| `components/ui/` | shadcn/ui component library |

### Environment variables
| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key |
| `BAWS_ACCESS_KEY_ID` | Yes (RAG) | AWS access key for Bedrock |
| `BAWS_SECRET_ACCESS_KEY` | Yes (RAG) | AWS secret key for Bedrock |

Note: AWS credentials use the `BAWS_` prefix (not `AWS_`) to avoid conflicts with the AWS SDK's own env var handling.

### Development
```bash
cd customer-support-agent
npm install
npm run dev         # Full layout (both sidebars)
npm run dev:left    # Left sidebar only
npm run dev:right   # Right sidebar only
npm run dev:chat    # Chat only (no sidebars)
```

Layout variants are controlled by `NEXT_PUBLIC_INCLUDE_LEFT_SIDEBAR` and `NEXT_PUBLIC_INCLUDE_RIGHT_SIDEBAR` env vars (set by npm scripts).

### Building
```bash
npm run build       # Full layout
npm run build:chat  # Chat-only build
npm run lint        # ESLint
```

### API route behavior (`app/api/chat/route.ts`)
1. Receives `{ messages, model, knowledgeBaseId }` in POST body
2. Calls `retrieveContext()` to query AWS Bedrock Knowledge Base (gracefully degrades if unavailable)
3. Constructs a system prompt embedding RAG context and category list
4. Prefills the assistant turn with `"{"` to force JSON output
5. Calls `anthropic.messages.create()` with `temperature: 0.3`, `max_tokens: 1000`
6. Parses and validates response with Zod against `responseSchema`
7. Returns JSON with: `response`, `thinking`, `user_mood`, `suggested_questions`, `debug`, `matched_categories`, `redirect_to_agent`
8. Attaches RAG sources as `x-rag-sources` response header

### Conventions
- Zod is used for all API response validation
- The Bedrock region is hardcoded to `us-east-1` in `app/lib/utils.ts` — change if needed
- `sanitizeHeaderValue()` strips non-ASCII from headers before sending
- The system prompt targets Anthropic support use case; modify for your domain

---

## Project 3: financial-data-analyst

A Next.js 14 financial analysis chat app. Users upload CSV, PDF, or image files; Claude analyzes them and generates interactive charts via tool use.

### Stack
- **Framework**: Next.js 14 (App Router, Edge runtime)
- **Language**: TypeScript
- **AI**: `@anthropic-ai/sdk ^0.29.0`
- **Charts**: Recharts
- **PDF parsing**: `pdfjs-dist`
- **UI**: React 18, Tailwind CSS, Radix UI primitives, shadcn/ui, Lucide icons

### Key files
| File | Purpose |
|------|---------|
| `app/api/finance/route.ts` | Edge API route — Claude call with `generate_graph_data` tool |
| `app/finance/page.tsx` | Main chat + chart split-pane UI (`AIChat` component) |
| `components/ChartRenderer.tsx` | Renders `ChartData` using Recharts |
| `components/FilePreview.tsx` | File preview before sending |
| `types/chart.ts` | `ChartData` type definitions |
| `utils/fileHandling.ts` | `readFileAsText`, `readFileAsBase64`, `readFileAsPDFText` |

### Environment variables
| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key |

### Development
```bash
cd financial-data-analyst
npm install
npm run dev
npm run build
npm run lint
```

App is available at `http://localhost:3000`; the finance chat is at `/finance`.

### API route behavior (`app/api/finance/route.ts`)
- Runs on Edge runtime (`export const runtime = "edge"`)
- Defines a `generate_graph_data` tool with schema for chart types: `bar`, `multiBar`, `line`, `pie`, `area`, `stackedArea`
- Calls `anthropic.messages.create()` with the tool defined
- When Claude uses the tool, the chart data is returned in the response
- Supports file uploads: images sent as base64 vision blocks; PDFs and text files decoded and prepended to message content

### Chart types supported
`bar`, `multiBar`, `line`, `pie`, `area`, `stackedArea` — defined in `types/chart.ts` and enforced in the tool schema.

### File upload handling
- **Images**: Sent as `image` content blocks with base64 encoding
- **PDFs**: Extracted to text via `pdfjs-dist`, base64-encoded as `text/plain`
- **Text/CSV**: Read as text, base64-encoded as `text/plain`
- Decoded server-side and prepended to the message as `File contents of <filename>:\n\n<text>`

### Model selection
UI allows switching between `claude-3-haiku-20240307` and `claude-3-5-sonnet-20240620` at runtime.

---

## CI/CD

GitHub Actions workflows are in `.github/workflows/` and run on PRs and pushes to `main` when files under `computer-use-demo/` or `.github/` change.

| Workflow | Jobs |
|----------|------|
| `tests.yaml` | `ruff` lint, `pyright` type check, `pytest` (Python 3.11.6) |
| `build.yaml` | Docker build for `amd64` and `arm64`, container health checks (Streamlit, VNC, noVNC, landing page), push to `ghcr.io/anthropics/anthropic-quickstarts` |

The Next.js projects do not have CI configured in this repo.

---

## Common patterns across projects

### API key handling
- All projects read `ANTHROPIC_API_KEY` from environment variables
- Never hardcode API keys; use `.env.local` for Next.js projects

### Anthropic SDK usage
- Python: `from anthropic import Anthropic` / `AnthropicBedrock` / `AnthropicVertex`
- TypeScript: `import Anthropic from "@anthropic-ai/sdk"`
- The Computer Use demo uses `client.beta.messages` with `betas=["computer-use-2024-10-22"]`

### Tool use pattern
Tool results flow: model returns `tool_use` block → application executes tool → result sent back as `tool_result` content block → model continues.

### Error handling
- Python tools raise `ToolError` for recoverable errors; the loop wraps results in `ToolFailure`
- Next.js API routes return structured JSON error responses with `status: 500`

---

## What to avoid

- Do not run `npm install` or `pip install` commands at the repo root — dependencies are project-scoped
- Do not modify `pyproject.toml` at the root for anything other than pyright/pytest config for `computer-use-demo`
- The pre-commit hooks only apply to `computer-use-demo/` (`files: ^computer-use-demo/` in `.pre-commit-config.yaml`)
- The `BAWS_ACCESS_KEY_ID` / `BAWS_SECRET_ACCESS_KEY` naming in `customer-support-agent` is intentional — do not rename to standard `AWS_` prefix
- The Computer Use demo's system prompt (`SYSTEM_PROMPT` in `loop.py`) is tuned for the Docker environment; modifying it may break expected agent behavior
