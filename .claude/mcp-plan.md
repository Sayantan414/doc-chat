# Plan: doc-chat MCP server (Step 6)

Status: **approved, not started.** No dependencies installed, no code written yet.
Work on the **currently checked-out branch** (the user chose not to create a new branch).
Commit per task with messages like `Step 6 Task N: ...`, matching the existing history.
The user is learning AI engineering: explain what each part does and why while implementing.

## Context

doc-chat (this repo) is a RAG app: Angular client, Express API, Ollama/Groq LLMs, Postgres + pgvector, Redis + BullMQ.
Step 5 is done: hybrid search (vector + keyword, merged with RRF), HNSW index, prompt-injection defences,
conversation history and eval scripts.

**Problem:** the search is only usable from doc-chat's own UI. AI agents (Claude Desktop, Claude Code, Cursor) can't query the user's PDFs.

**Goal:** add an MCP server next to doc-chat so any MCP client can search, ask about and ingest documents.
Reuse existing code (no rewrites) and change no behaviour of the existing API or UI.

**Resume outcome:** "Exposed a hybrid-search RAG pipeline as an MCP server with typed tools, resources and prompts,
usable from Claude Desktop / Claude Code, verified by automated tests and evals."

## Key design decisions (and why)

| Decision | Why |
|---|---|
| Separate entry point `server/src/mcp/server.ts`, not inside Express | MCP clients launch the server as a child process and talk over stdin/stdout. It must work without the API running, like `worker.ts` is its own process. |
| stdio transport first; Streamable HTTP optional later | stdio is the simplest and the standard for local servers. |
| TypeScript SDK `@modelcontextprotocol/sdk` + `zod` | Backend is TypeScript. zod schemas become the tools' JSON Schema. |
| Thin adapter over existing logic | `searchChunks`, `buildRagMessages`, `llm`, `ingestPdf` already exist and are eval-tested. |
| stdout guard, imported first | With stdio, stdout is the protocol channel: any `console.log` corrupts it and the client disconnects. Existing modules log to stdout (`db/redis.ts:24`, `ingest/embed.ts:60,71,121`, `llm/GroqProvider.ts:76`, `retrieval/rewrite.ts:85,92`). Redirect `console.log` (and `info`/`debug`) to stderr inside the MCP process only, so API and worker logs stay unchanged. |
| Fix the working directory in the same guard | `config.ts` loads `.env` from the cwd, and MCP clients start the process from an unknown cwd. The guard does `process.chdir(<project root>)`, computed from `import.meta.url`. ESM evaluates imports in order, so importing the guard first runs it before `config.ts`. |
| Read-only by default; no delete tool | An agent (or an injected instruction in a PDF) must not be able to delete data. Deleting stays in the UI. Ingest is allowed, but only from one folder. |

## What to build

### Tools

| Tool | Input | Does | Why |
|---|---|---|---|
| `list_documents` | none | All PDFs: id, name, chunk count, uploaded date | The agent needs ids before it can filter searches. |
| `search_documents` | `query`, `topK` (1–20, default 5), `documentIds?` | Hybrid search; returns passages labelled `[name, page N]` | **Main tool.** The client's model writes better answers itself; raw passages are fastest and need no local LLM. |
| `ask_documents` | `question`, `documentIds?` | Full RAG (search → prompt → local LLM); returns answer + sources | Shows the whole pipeline (citations, injection rules); useful for weak clients. Good interview talking point (search vs ask trade-off). |
| `ingest_pdf` | `fileName` (inside `pdfs/` only) | Load, chunk, embed; sends **progress notifications** | Lets an agent add knowledge; teaches MCP progress notifications. |

For every tool:
- **Clear description.** The model decides when to call a tool from its description, so this is prompt engineering. Say that `ask_documents` is slow.
- **Annotations:** `readOnlyHint: true` on list/search/ask; `idempotentHint: true` on ingest (duplicates are already skipped by file hash).
- **Errors as tool results, never crashes:** return `isError: true` with a readable message, e.g. "Postgres is not reachable, run `docker compose up -d`" or "Unknown document id(s): 99".
- **Same validation as `routes/chat.ts`:** question max 2000 chars, max 100 `documentIds`, positive int ids ≤ 2147483647, unknown ids rejected.

### Resources

| Resource | Content | Why |
|---|---|---|
| `doc-chat://documents` | Document list (JSON) | Lets clients attach documents in their UI; teaches tools vs resources. |
| `doc-chat://documents/{id}` (template) | All chunks of one document, ordered by page | Whole-document summaries where top-5 search is not enough; teaches resource templates. |

### Prompts

| Prompt | Arguments | Why |
|---|---|---|
| `summarize_document` | `documentId` | One-click summary with page citations. |
| `quiz_me` | `documentId`, `count` | Study questions; covers the third MCP primitive. |

## File layout

```
server/src/
  documents/findDocuments.ts   NEW: findDocuments() + DocumentInfo moved out of routes/documents.ts
  documents/documentIds.ts     NEW: parseDocumentIds() + checkDocumentsExist() moved out of routes/chat.ts
  routes/documents.ts          CHANGED: import from the shared module (same behaviour)
  routes/chat.ts               CHANGED: import from the shared module (same behaviour, still throws httpError 400)
  mcp/
    stdioGuard.ts              console.log -> stderr, chdir to project root
    server.ts                  entry: import guard first, createServer(), connect StdioServerTransport, close pool/redis on shutdown
    createServer.ts            builds McpServer and registers all tools/resources/prompts (reused by tests and HTTP)
    tools/listDocuments.ts
    tools/searchDocuments.ts
    tools/askDocuments.ts
    tools/ingestPdf.ts
    resources.ts
    prompts.ts
    format.ts                  search results -> labelled text; errors -> isError results
  scripts/checkMcp.ts          NEW: in-memory client test of every tool
docs/mcp.md                    setup, architecture diagram, design reasons
```

- `createServer()` is split from `server.ts` so tests can run the same server over `InMemoryTransport`, and HTTP can reuse it later.
- The shared helpers move out of route files because both the API and MCP need them; keep one copy. The shared `parseDocumentIds` should throw a plain error type that `chat.ts` maps to `httpError(400, ...)` and MCP maps to `isError`.

### Existing code to reuse

- `searchChunks(question, topK, documentIds)`, `searchHybrid`, `embedQuery`: `server/src/retrieval/search.ts`
- `buildRagMessages(question, chunks)`, `stripDocumentTags`: `server/src/retrieval/prompt.ts`
- `llm.chat(messages, { temperature: 0, signal })`: `server/src/llm/index.ts` (async iterable of tokens)
- `ingestPdf(filePath, name, onProgress)`, `BadPdfError`, `IngestResult`: `server/src/ingest/embed.ts`
- `pool`: `server/src/db/pool.ts`; `redis`: `server/src/db/redis.ts`
- `findDocuments` (currently private in `server/src/routes/documents.ts`)
- `parseDocumentIds`, `checkDocumentsExist` (currently private in `server/src/routes/chat.ts`)

### Deliberately left out

- **BullMQ queue for ingest:** it needs the worker running, and the worker deletes the file after ingesting, which would delete the user's own PDF. Call `ingestPdf` directly with progress notifications.
- **Answer cache and conversation history in `ask_documents`:** MCP clients keep their own conversation. Keep v1 simple.

## Tasks (one commit each)

1. **Task 1: setup + first tool.** `npm i @modelcontextprotocol/sdk zod`; add `stdioGuard.ts`, `server.ts`, `createServer.ts` with only `list_documents`; add script `"mcp": "tsx server/src/mcp/server.ts"`. Test with the MCP Inspector.
   *Why first:* prove the whole path (process → stdio → DB → result) with a tiny tool, so stdout, `.env` and cwd problems show up early.
2. **Task 2: `search_documents`.** Move the shared helpers, add the tool with labelled results and annotations.
3. **Task 3: connect clients.** Claude Desktop and Claude Code config in `docs/mcp.md`; try real questions and refine tool descriptions from how the model actually uses them.
4. **Task 4: `ask_documents`.** search → `buildRagMessages` → `llm.chat`, joined into one answer plus sources; LLM failure → `isError`.
5. **Task 5: `ingest_pdf`.** Only files inside `pdfs/`: `path.resolve` then reject anything outside the folder (path traversal) and non-`.pdf` names. Duplicate → return the earlier document. Send progress notifications when the client passes a progress token.
   *Why the folder limit:* an agent, or an instruction injected into a PDF, must not be able to read arbitrary files.
6. **Task 6: resources + prompts.**
7. **Task 7: tests and eval.** `scripts/checkMcp.ts` with `InMemoryTransport` + SDK `Client`: (a) list tools and check schemas, (b) run `eval/bitcoin.json` questions through `search_documents` and assert the results equal direct `searchChunks` results, (c) error cases (unknown id, empty query, path outside `pdfs/`) return `isError`.
   *Why:* proves the MCP layer changes nothing; this is what separates a serious project from a demo.
8. **Task 8: security check.** Run `search_documents` against the injection PDF in `eval/injection`. Wrap each passage in `<document>` tags with a note that the text is data, not instructions, and reuse `stripDocumentTags`. *Why:* PDF text now goes straight into the client model's context.
9. **Task 9 (optional): Streamable HTTP transport.** `/mcp` route in Express using the same `createServer()`; bind to localhost only and validate the `Origin` header (DNS rebinding protection).
10. **Task 10: docs + demo.** `docs/mcp.md`: diagram (Claude Desktop → stdio → MCP server → hybrid search → pgvector), tool list, design reasons from this plan, and a 1–2 minute demo video script.

## Verification

Prerequisites: `docker compose up -d` (Postgres + Redis) and Ollama running.

1. `npm run typecheck` passes.
2. MCP Inspector: `npx @modelcontextprotocol/inspector npx tsx server/src/mcp/server.ts`; call every tool, resource and prompt by hand.
3. `npx tsx server/src/scripts/checkMcp.ts` passes.
4. Nothing broke: `npx tsx server/src/scripts/checkCitations.ts eval/bitcoin.json --retrieval-only` gives the same numbers as before; after `npm run dev`, the UI's documents list and chat still work (the helpers were moved).
5. Real clients: Claude Desktop via `%APPDATA%\Claude\claude_desktop_config.json`; ask "What does my bitcoin PDF say about double spending?" and check that `search_documents` is called and page numbers appear. Claude Code: `claude mcp add doc-chat -- npx tsx <abs path>/server/src/mcp/server.ts`.
6. stdout safety: trigger logging paths (Redis stopped, Groq rate limit); the server must stay connected and logs must go to stderr.

## Risks and notes

- **SDK API changes between versions** (e.g. `registerTool` vs `tool`). Check the installed version's README before writing code, and match the zod version the SDK expects.
- **Slow local models:** `ask_documents` and `ingest_pdf` can take minutes. Progress notifications keep ingest alive; say "slow" in `ask_documents`' description.
- **Windows paths:** the user's home path contains a space (`SAYANTAN SADHU`). Use forward slashes and correct JSON escaping in client configs, and document it.
- Environment: Node 20, TypeScript 7, ESM (`"type": "module"`, NodeNext imports with `.js` extensions), `tsx` to run, `tsc` only for type checking.
