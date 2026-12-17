<div align="center">

<h1>Cortadel™</h1>

<h3><em>A temporal memory graph shared across your agents.</em></h3>

<p>
  Claude Code, Codex and Cursor read and write the same memory, on a server you host.<br />
  It keeps what you decided, why, and what was true when.
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/readme/hero-light.svg" />
    <img src=".github/assets/readme/hero-light.svg" width="100%" alt="Claude Code, Codex, Cursor and any other MCP client read and write one Cortadel memory. Claude Code saves that fulfilment moved to Memphis, and Codex and Cursor recall it. A validity timeline shows the Rotterdam fact closed in July and the Memphis fact live: a search returns Memphis, and the same search with as_of May 1 returns Rotterdam." />
  </picture>
</p>

<p>
  <strong>MCP</strong>, <strong>REST</strong> and a <strong>dashboard</strong> — one self-hosted container, one port, over <strong>FalkorDB</strong> or <strong>Memgraph</strong>.
</p>

<p>
  <strong>Shared</strong> · one memory for every tool you connect &nbsp;·&nbsp;
  <strong>Adjudicated writes</strong> · contradictions are resolved, not appended &nbsp;·&nbsp;
  <strong>Bi-temporal</strong> · nothing is overwritten &nbsp;·&nbsp;
  <strong>Reranked</strong> · local cross-encoder &nbsp;·&nbsp;
  <strong>Zero-LLM reads</strong>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-5B5BD6?style=flat-square" alt="License Apache-2.0" /></a>
  <a href="https://www.nuget.org/packages/Cortadel.Sdk"><img src="https://img.shields.io/nuget/v/Cortadel.Sdk?style=flat-square&logo=nuget&logoColor=white&label=NuGet&color=004880" alt="Cortadel.Sdk on NuGet" /></a>
  <a href="https://pypi.org/project/cortadel/"><img src="https://img.shields.io/pypi/v/cortadel?style=flat-square&logo=pypi&logoColor=white&label=PyPI&color=3775A9" alt="cortadel on PyPI" /></a>
  <a href="https://www.npmjs.com/package/@cortadel/sdk"><img src="https://img.shields.io/npm/v/%40cortadel%2Fsdk?style=flat-square&logo=npm&logoColor=white&label=npm&color=CB3837" alt="@cortadel/sdk on npm" /></a>
  <img src="https://img.shields.io/badge/MCP-ready-000000?style=flat-square" alt="MCP ready" />
  <img src="https://img.shields.io/badge/graph-FalkorDB%20%7C%20Memgraph-FF4438?style=flat-square" alt="FalkorDB or Memgraph" />
</p>

<p>
  <a href="docs/getting-started.md"><b>Quickstart</b></a> &nbsp;·&nbsp;
  <a href="docs/self-hosting.md"><b>Self-hosting</b></a> &nbsp;·&nbsp;
  <a href="docs/mcp.md"><b>MCP</b></a> &nbsp;·&nbsp;
  <a href="docs/integrations.md"><b>Integrations</b></a> &nbsp;·&nbsp;
  <a href="docs/sdk-dotnet.md"><b>.NET SDK</b></a> &nbsp;·&nbsp;
  <a href="docs/sdk-python.md"><b>Python SDK</b></a> &nbsp;·&nbsp;
  <a href="docs/sdk-typescript.md"><b>TypeScript SDK</b></a> &nbsp;·&nbsp;
  <a href="docs/"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://cortadel.ai"><b>Website</b></a>
</p>

</div>

---

Coding agents can read everything in your repository. They cannot read what you decided in last week's session, in a different tool. Cortadel is where that goes: Claude Code, Codex, Cursor and any other MCP client read and write one memory, live, with no export or sync step between them.

The memory is a graph with a time axis. Most memory layers append, so when something changes you get both answers back. Here a write is intent-classified, checked against near-duplicates and given a verdict, and a superseding fact closes the earlier one with an end date rather than deleting or overwriting it. Recall returns the current answer, `as_of` returns what was true at an earlier date, and there is **no LLM call on the read path**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme/supersede-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/readme/supersede-light.svg" />
    <img src=".github/assets/readme/supersede-light.svg" width="100%" alt="The same write, Fulfilment moved to Memphis, lands in two memories. An append-only memory stores it as a second row beside We ship from the Rotterdam warehouse and returns both. Cortadel finds the near-duplicate, returns the verdict SUPERSEDES, sets an end date on the Rotterdam fact and returns only Memphis, while as_of still finds Rotterdam." />
  </picture>
</p>

Cortadel keeps what was said in a session or written to it. It does not infer a reason nobody recorded, and a decision that belongs in a commit message or an ADR should still go there.

> **What this repository is.** Cortadel's **open surface**: the official **SDKs**, the **framework integrations**, the **Claude Code & Codex plugin**, the **docs** and the **examples**, all Apache-2.0. The Cortadel **server** (memory engine + dashboard) is closed source and ships as a prebuilt container image, free to self-host for personal and development use — see [Self-hosting](docs/self-hosting.md). The **.NET SDK** ([NuGet](https://www.nuget.org/packages/Cortadel.Sdk)), **Python SDK** ([PyPI](https://pypi.org/project/cortadel/)), and **TypeScript SDK** ([npm](https://www.npmjs.com/package/@cortadel/sdk)) are all published.

|  |  |
|---|---|
| 🧠 **Temporal graph memory** | Facts, entities, and their relationships — with *when* each was true. Bi-temporal: edits **supersede**, never overwrite, so history stays queryable. |
| ✍️ **Intent-aware writes** | "Remember X", "forget X", "X is resolved" all do the right thing. Five verbs (store / invalidate / delete-entity / touch / resolve), not append-only. |
| ⚖️ **Adjudicated dedup** | A vector lookup finds near-duplicates, then an LLM returns a verdict: duplicate, supersedes, contradiction or different. A negation guard keeps "I like X" and "I don't like X" apart. |
| 🔍 **Hybrid retrieval + reranker** | Full-text and vector arms fused with RRF, then a **local cross-encoder** (bge-reranker-v2-m3) re-reads the top of the list. All enrichment happens at write time; reads make **zero LLM calls**. |
| 🧾 **Context packs** | `search_memory(context=true)` or `POST /api/v1/context` compiles a token-budgeted, cited pack of entities, live triples and claims instead of rows. Read-side and zero-LLM. |
| 🧩 **Reversible entity merge** | Duplicate entities are merged and stale ones superseded, with an LLM judge, auto-approve, and a review UI — and every merge can be undone. |
| 🌐 **Communities** | Community detection over the entity graph summarizes what your graph *means*, not just what it stores. |
| 🔌 **Two ways in** | A typed **REST API** and a **Model Context Protocol** endpoint with exactly two tools — Claude, Cursor, or your own agent connect with zero glue. |
| 📦 **One container** | API, MCP endpoint, OpenAPI UI and dashboard are one server process on one port, over **FalkorDB** or **Memgraph**. Per-user **backup / export / import**. |

## Why Cortadel is *different*

Most "AI memory" is a vector store with an LLM stapled on top. Cortadel is a **memory engine**:

- **Every tool uses the same memory.** What one agent saves to Cortadel is there for the next one, in whichever connected tool you open, without exporting anything. Claude Code captures sessions automatically through the plugin; other tools save when the agent calls the memory tool. Memories are scoped per user and, if you set one, per project, so use the same project name in every tool.
- **It decides, not just stores.** A vector store has no opinion about contradiction: six months after "we ship from Rotterdam", "we moved to Memphis" is simply a second row. Here the colliding write is adjudicated, and a `SUPERSEDES` verdict closes the earlier fact so recall stops returning it.
- **It remembers *when*, not just *what*.** Every fact is bi-temporal. Ask what was true on June 1 with `as_of` and get the answer as of that date — a superseded memory is closed, not deleted.
- **It curates itself.** Duplicate entities get merged, renamed things get superseded, and every automatic merge is **reversible** and reviewable.
- **The expensive work happens once, at write time.** The dedup verdict is part of the write itself; extraction, enrichment and community detection follow in the background. Retrieval is full-text + vector + RRF + a local reranker with **no LLM in the loop** (unless a search opts into `expand_query`, which asks the LLM for synonyms first).
- **It outlives your tools.** Any MCP client, twelve agent frameworks, three SDKs and any OpenAI-compatible model endpoint work against the same memory, so changing your coding tool or your model does not start it from zero. Switching the LLM is a setting; switching the embedding model needs a re-embed.
- **It's yours.** Self-hosted, two graph backends, and a data model you can **export** and move. Your server calls no Cortadel service; what leaves your network is whatever you send to the embedding and LLM endpoints you configure, and both can be local models.

### Why not the memory built into my AI tool?

Built-in memory belongs to one product. It typically does not follow you into another tool, and what two tools each remember about the same thing is typically not compared. Export and import move a snapshot between them; the copies can drift apart again as soon as you keep working. Cortadel is one memory that every connected tool uses at the same time, where a superseding fact closes the earlier one, whichever tool it came from.

If you only ever use one assistant and its memory is enough for you, you do not need this.

## *Benchmarks*

Retrieval quality on the two standard conversational-memory benchmarks. These are our own measurements, on **local models** (self-hosted embeddings + the local cross-encoder), on FalkorDB, on CPU; the harness and the per-question results are not in this repository:

| Benchmark | Metric | Raw fusion | + Cross-encoder rerank |
|---|---|---|---|
| **LongMemEval-s** · 500 questions | Recall@5 · @20 | 75.2% · 89.6% | **93.0% · 98.0%** |
| **LongMemEval-s** | MRR | 0.652 | **0.872** |
| **LongMemEval-s** | Mean latency per query | 1,026 ms | 10,229 ms |
| **LoCoMo** · 1,986 QA pairs over 272 memories | Recall@5 · @10 · @20 · MRR | — | **92.3% · 95.3% · 97.6% · 0.839** |

> **What these are, and what they are not.** These are **retrieval-recall** numbers — did the right evidence come back — *not* LLM-judged answer accuracy, so they do not belong in one table with competitors' answer-accuracy figures. The reranker is the reason recall is 93.0%, and the reason a reranked query costs about ten times the latency on CPU; a GPU rerank endpoint is one setting away. We publish no product latency number: the figures above are benchmark runs, and they move tenfold with configuration alone.

## How Cortadel *compares*

Capabilities, not benchmark scores — those are measured on different axes and the numbers are contested.

| Capability | **Cortadel** | Cognee | Graphiti | mem0 | Supermemory |
|---|:---:|:---:|:---:|:---:|:---:|
| Graph-native storage | ✅ | ✅ | ✅ | 🟡 | ✅ |
| Bi-temporal — valid and invalid time | ✅ | ❌ | ✅ | ❌ | 🟡 |
| Contradiction detection | ✅ | ❌ | 🟡 | ❌ | ✅ |
| Supersede rather than delete | ✅ | 🟡 | ✅ | 🟡 | ✅ |
| Entity resolution | ✅ | 🟡 | ✅ | 🟡 | ✅ |
| **Reversible merge — undo, and never re-auto-merge** | ✅ | ❌ | ❌ | ❌ | ❌ |
| Hybrid retrieval with RRF | ✅ | 🟡 | ✅ | 🟡 | ✅ |
| Cross-encoder rerank | ✅ local, in the server | ❌ | ✅ | ❌ | ✅ |
| Community detection | ✅ | 🟡 | ✅ | ❌ | 🟡 |
| Managed cloud | 🟡 Cortadel Cloud (coming) | ✅ | ❌ | ✅ | ✅ |

<sub>✅ yes · 🟡 partial · ❌ no. Competitor cells come from a July 2026 survey — capabilities move, so re-verify before citing. Zep is represented by Graphiti, its memory engine, and Graphiti matches Cortadel on most rows. The reversible-merge row is the one nothing else in the survey offers; the last row is one most of the field wins.</sub>

## Who it's *for*

<table>
<tr>
<td width="33%" valign="top">

### 🤖 I build agents

Give any MCP-capable agent (Claude, Cursor, your own) durable memory with **zero code** — point it at the endpoint.

**[→ MCP integration](docs/mcp.md)**

</td>
<td width="33%" valign="top">

### 🧑‍💻 I write the app

Typed SDKs for **.NET, Python and TypeScript**, and twelve packages that plug into your agent framework's own memory interface.

**[→ SDKs](#quick-start)** · **[→ Integrations](docs/integrations.md)**

</td>
<td width="33%" valign="top">

### 🖥️ I self-host

Your memory, your box. **One container**, a graph DB, and your own embedding and LLM endpoints — no managed cloud required.

**[→ Self-hosting](docs/self-hosting.md)**

</td>
</tr>
</table>

## *Quick start*

Two ways to get a `base_url` to point everything below at:

**Hosted** — skip running anything; use the live service at `https://app.cortadel.ai` and get an
API key from its dashboard.

**Self-hosted · 1 · Run the server.** The fastest path is the **batteries-included** compose — graph DB, embeddings, and an LLM all bundled, running on CPU (no GPU needed; the first run downloads several GB of models). To stay laptop-friendly it selects a lighter MiniLM reranker; one line in the file switches to bge-reranker-v2-m3:

```bash
curl -O https://raw.githubusercontent.com/cortadel/cortadel/main/docker-compose.yml
docker compose up   # dashboard http://localhost:3001 · REST /api/v1 · MCP /mcp/{client}
```

Or just the server, with your own graph store and model endpoints. The server needs a graph database, an embedding endpoint and an LLM endpoint, and it ships no embedding model of its own. With FalkorDB and Ollama already running on the host:

```bash
docker run -p 127.0.0.1:3001:3001 --add-host=host.docker.internal:host-gateway \
  -e CORTADEL_FalkorDb__Host=host.docker.internal:6379 \
  -e CORTADEL_Embedding__Provider=ollama \
  -e CORTADEL_Embedding__Ollama__Endpoint=http://host.docker.internal:11434/v1 \
  -e CORTADEL_Embedding__Ollama__Model=snowflake-arctic-embed2 \
  -e CORTADEL_Llm__LmStudioEndpoint=http://host.docker.internal:11434/v1 \
  -e CORTADEL_Llm__LmStudioModel=your-chat-model \
  ghcr.io/cortadel/cortadel:latest
```

The keys a deployment needs are in [Self-hosting](docs/self-hosting.md).

> ⚠️ **Auth is off by default on a self-hosted container.** With no auth secret set, every REST and MCP route answers unauthenticated, which is why both commands above publish the port on `127.0.0.1` only. Set `CORTADEL_Auth__Secret` and mint a key before the server is reachable from anywhere else — see [Authentication](docs/authentication.md).

**2 · Connect an agent (no code)** — point any MCP client at `<base_url>/mcp/claude`, e.g.
self-hosted:

```
http://localhost:3001/mcp/claude
```

or hosted:

```
https://app.cortadel.ai/mcp/claude
```

**…or use the .NET SDK:**

```bash
dotnet add package Cortadel.Sdk
```

```csharp
using Cortadel.Sdk;

using var cortadel = new CortadelClient("http://localhost:3001", userId: "alice");

// Remember
await cortadel.AddAsync("Alice prefers dark mode and ships on Fridays.");

// Recall — hybrid search, zero LLM calls on the read path
var hits = await cortadel.SearchAsync("what are alice's working preferences?", new() { TopK = 5 });
foreach (var h in hits.Results)
    Console.WriteLine($"{h.RrfScore:F2}  {h.Content}");
```

**…or the Python SDK:**

```bash
pip install cortadel
```

```python
from cortadel import CortadelClient, SearchOptions

async with CortadelClient("http://localhost:3001", "alice") as cortadel:
    # Remember
    await cortadel.add("Alice prefers dark mode and ships on Fridays.")

    # Recall — hybrid search, zero LLM calls on the read path
    hits = await cortadel.search("what are alice's working preferences?", SearchOptions(top_k=5))
    for h in hits.results:
        print(h.rrf_score, h.content)
```

**…or the TypeScript SDK:**

```bash
npm install @cortadel/sdk
```

```ts
import { CortadelClient } from "@cortadel/sdk";

const cortadel = new CortadelClient({ baseUrl: "http://localhost:3001", userId: "alice" });

// Remember
await cortadel.add("Alice prefers dark mode and ships on Fridays.");

// Recall — hybrid search, zero LLM calls on the read path
const hits = await cortadel.search("what are alice's working preferences?", { topK: 5 });
for (const h of hits.results) console.log(h.rrfScore, h.content);
```

**…or hit the REST API directly:**

```bash
curl -X POST http://localhost:3001/api/v1/memories \
  -H "content-type: application/json" \
  -d '{"user_id":"alice","text":"Alice prefers dark mode."}'
```

On REST and in the SDKs the cross-encoder pass is opt-in: pass `rerank: "cross_encoder"` (`Rerank` in .NET) on a search.

Full walkthrough: [Getting started](docs/getting-started.md) · [Python SDK reference](docs/sdk-python.md) · [TypeScript SDK reference](docs/sdk-typescript.md) · runnable [example](examples/dotnet-quickstart/) (.NET).

## MCP tools

One Streamable-HTTP endpoint — `<base_url>/mcp/{clientName}`, where `<base_url>` is
either the hosted service (`https://app.cortadel.ai`) or your own self-hosted origin
(`http://localhost:3001` below). There is no `/sse` sub-path and no user segment: `{clientName}`
becomes the memory's app name, and the API key identifies the user.

```json
{
  "mcpServers": {
    "cortadel": {
      "type": "http",
      "url": "http://localhost:3001/mcp/claude",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

| Tool | What it does |
|---|---|
| `add_memories` | Store memories (intent-aware: remember / forget / resolve). Items are auto-classified — plain text, a `"role: content"` conversation turn distilled into atomic facts, or an image URL / data-URI / base64. |
| `search_memory` | Hybrid recall (full-text + vector + RRF, reranked), or chronological browse when the query is omitted. `detail: "headline"` scans cheaply and `ids` then expands the chosen memories without a second search; `context=true` returns a token-budgeted, cited context pack instead of rows; `as_of` answers what was true at a past instant. Procedural queries inline the top learned skill as `primary_skill`. |

Two tools only, and no MCP resources or prompts. Tool results are compact text; programmatic consumers use the REST API. Entity reconciliation is REST, not MCP: `/api/v1/entities/reconcile`.

Works with **Claude Desktop · Cursor · Windsurf · VS Code · Claude Code** and any MCP-aware client. See [MCP integration](docs/mcp.md).

## Framework integrations

Already using an agent framework? Twelve first-party packages wire Cortadel into that framework's **own** memory interface — a store, a session, a middleware, a context provider — so recall before the model call and persistence after the turn happen without your agent asking. Each also exposes `search_memory` and `add_memories` as native tools for when it should ask.

**Eight TypeScript, three Python, one .NET** — the language follows the host framework, not our preference: TypeScript wherever the framework publishes a first-party TypeScript package (LangGraph, DeepAgents, the OpenAI Agents SDK and the Claude Agent SDK ship both TS and Python), Python for the three that publish nothing else, and .NET for the .NET-first Microsoft Agent Framework.

| Framework | Package | Language | What you get |
|---|---|---|---|
| **[Claude Agent SDK](docs/integrations/claude-agent-sdk.md)** | [`@cortadel/claude-agent-sdk`](integrations/claude-agent-sdk) | TypeScript | In-process MCP tools + `UserPromptSubmit` / `Stop` hooks |
| **[DeepAgents](docs/integrations/deepagents.md)** | [`@cortadel/deepagents`](integrations/deepagents) | TypeScript | `AgentMiddleware` recall/persist + native tools |
| **[LangGraph](docs/integrations/langgraph.md)** | [`@cortadel/langgraph`](integrations/langgraph) | TypeScript | `BaseStore`, memory tools, recall/persist nodes |
| **[Mastra](docs/integrations/mastra.md)** | [`@cortadel/mastra`](integrations/mastra) | TypeScript | `Processor` recall/persist + `createTool` tools |
| **[n8n](docs/integrations/n8n-nodes-cortadel.md)** | [`n8n-nodes-cortadel`](integrations/n8n-nodes-cortadel) | TypeScript | `ai_memory` sub-node + six-operation action node |
| **[OpenAI Agents SDK](docs/integrations/openai-agents.md)** | [`@cortadel/openai-agents`](integrations/openai-agents) | TypeScript | `Session`, recall input filter, function tools |
| **[OpenClaw](docs/integrations/openclaw.md)** | [`@cortadel/openclaw`](integrations/openclaw) | TypeScript | Memory corpus supplement, tools, recall/capture hooks |
| **[Vercel AI SDK](docs/integrations/vercel-ai-sdk.md)** | [`@cortadel/vercel-ai-provider`](integrations/vercel-ai-sdk) | TypeScript | `LanguageModelMiddleware` recall/persist + tools |
| **[CrewAI](docs/integrations/crewai.md)** | [`cortadel-crewai`](integrations/crewai) | Python | Drop-in `crewai.Memory`, crew tools, task listener |
| **[Google ADK](docs/integrations/google-adk.md)** | [`cortadel-google-adk`](integrations/google-adk) | Python | `BaseMemoryService`, auto-persist plugin, tools |
| **[Pydantic AI](docs/integrations/pydantic-ai.md)** | [`cortadel-pydantic-ai`](integrations/pydantic-ai) | Python | `AbstractCapability` — recall, persist, toolset |
| **[Microsoft Agent Framework](docs/integrations/microsoft-agent-framework.md)** | [`Cortadel.AgentFramework`](integrations/microsoft-agent-framework) | .NET | `AIContextProvider` + native `AIFunction` tools |

All twelve are **published at `0.1.0`** — eight on npm, three on PyPI, one on NuGet — and every npm package carries a Sigstore provenance attestation. Each framework name above links to that package's documentation page — install command, runnable quickstart, every configuration option and its honest limits; the package name links to its source. The index of all twelve, and the configuration vocabulary they share, is [Integrations](docs/integrations.md).

## How it *works*

Expensive work happens once, at write time. Reads stay LLM-free.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/readme/how-it-works-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/readme/how-it-works-light.svg" />
    <img src=".github/assets/readme/how-it-works-light.svg" width="100%" alt="Write path: a write is classified by intent, checked for near-duplicates, adjudicated as duplicate, supersedes, contradiction or different, and written once to the temporal graph; entities, relations and communities are extracted in the background. Read path, with no LLM call: a query runs a full-text arm and a vector arm against the graph, the rankings are fused with RRF, a local cross-encoder reranks them, and ranked memories or a context pack come back." />
  </picture>
</p>

The dashed step — entity and relation extraction, communities and reconciliation — runs in the background, so a write returns before it finishes.

## What's not true *yet*

- **The server is closed source.** It ships as a prebuilt image: there is no server source to read, audit or build, and configuration through environment variables is the only lever. This repository — SDKs, integrations, plugin, docs — is what is open.
- **Auth is off by default** on the self-hosted container. Turn it on before exposing the server.
- **Two MCP channels need a server flag.** The image channel of `add_memories` answers "not enabled" until `CORTADEL_Multimodal__Enabled` is set, and learned skills stay out of `search_memory` until `CORTADEL_SKILL_ARM` is set. Context packs need no flag.
- **The benchmarks ran on FalkorDB.** Memgraph is supported and a config change away, but we publish no numbers for it, and no claim that one graph engine is faster than the other.
- **No SSO and one admin role.** When auth is on, a single admin role gates the operator routes; there is no OIDC or SAML sign-in.

## What's in this repo

| Path | What |
|---|---|
| [`sdk/dotnet`](sdk/dotnet) | Official **.NET SDK** (`Cortadel.Sdk`) — a thin, typed client over the REST API. [Published on NuGet](https://www.nuget.org/packages/Cortadel.Sdk). |
| [`sdk/python`](sdk/python) | Official **Python SDK** (`cortadel`) — a thin, typed client over the REST API. [Published on PyPI](https://pypi.org/project/cortadel/). |
| [`sdk/typescript`](sdk/typescript) | Official **TypeScript SDK** (`@cortadel/sdk`) — a thin, typed client over the REST API. [Published on npm](https://www.npmjs.com/package/@cortadel/sdk). |
| [`cortadel-plugin`](cortadel-plugin) | Zero-dependency **Claude Code & Codex plugin** (`cortadel-memory`) — push-recall on every prompt, session bootstrap, async capture on stop (Claude Code), skill only (Codex). |
| [`integrations`](integrations) | Twelve **framework integration packages** — eight TypeScript (LangGraph, DeepAgents, Claude Agent SDK, OpenAI Agents SDK, Vercel AI SDK, Mastra, n8n, OpenClaw), three Python (CrewAI, Google ADK, Pydantic AI) and one .NET (Microsoft Agent Framework) — one standalone publishable package per directory. |
| [`docs`](docs) | Getting started · authentication · self-hosting · MCP · integrations · SDK reference |
| [`examples`](examples) | Runnable samples |

*Coming:* a connector API and a community-integrations registry.

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication](docs/authentication.md)
- [Self-hosting the server](docs/self-hosting.md)
- [MCP integration](docs/mcp.md)
- [Integrations](docs/integrations.md) — twelve packages in three languages: LangGraph, DeepAgents, OpenAI Agents, Claude Agent SDK, Vercel AI SDK, Mastra, n8n and OpenClaw (TypeScript), CrewAI, Google ADK and Pydantic AI (Python), Microsoft Agent Framework (.NET)
- [.NET SDK reference](docs/sdk-dotnet.md)
- [Python SDK reference](docs/sdk-python.md)
- [TypeScript SDK reference](docs/sdk-typescript.md)
- [Claude Code & Codex plugin](docs/plugin.md) — install, config, ambient memory hooks (push-recall, session bootstrap, auto-capture), data flow & privacy

## Licensing

- **This repo** — SDKs, integrations, plugin, docs, and examples — is **Apache-2.0**. Use it freely.
- **The Cortadel server** (engine + dashboard container) is closed source and **free to self-host for personal and development use**; a **commercial license** is required for business use. FalkorDB and Memgraph come under their own licences. Managed **Cortadel Cloud** is coming — see [cortadel.ai](https://cortadel.ai).

---

<div align="center">
<sub>Apache-2.0 SDKs, integrations and docs · closed-source server · <a href="https://cortadel.ai">cortadel.ai</a></sub>
</div>
