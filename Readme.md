# 🚀 Backend + AI Engineering Journey

**101 Days Commitment · 2 Hours Daily · One Commit at a Time 🔥**

Goal: Go from fundamentals → production backend developer → **AI Backend Engineer**.

---

## 🗺️ Roadmap Overview

| Days | Topics | Target |
|------|--------|--------|
| 1–20 | JavaScript + TypeScript | Strong fundamentals |
| 21–40 | Node.js + Express + REST APIs | Backend development |
| 41–55 | SQL + PostgreSQL + Prisma | Database |
| 56–65 | Auth, Security, Testing, Redis, Docker | Production backend |
| 66–80 | Python + LLM fundamentals | AI Engineering |
| 81–90 | RAG + LangChain + LangGraph | AI applications |
| 91–101 | Agents + Tools + Deployment | AI Backend Engineer |

---

## 📅 Phase 1: JavaScript + TypeScript (Days 1–20)

### JavaScript (Days 1–12)
- **Day 1–2:** Variables, data types, operators, type coercion, template literals
- **Day 3–4:** Functions — declarations, expressions, arrow functions, closures, scope & hoisting
- **Day 5–6:** Arrays & objects deep dive — map/filter/reduce, destructuring, spread/rest, optional chaining
- **Day 7–8:** `this`, prototypes, classes, inheritance
- **Day 9–10:** Async JS — event loop, callbacks, promises, async/await, error handling
- **Day 11:** ES6+ extras — modules (import/export), Map/Set, symbols, iterators, generators
- **Day 12:** 🛠️ **Mini project:** Expense tracker (vanilla JS, localStorage)

### TypeScript (Days 13–20)
- **Day 13–14:** Why TS, setup, basic types, type inference, `tsconfig.json`
- **Day 15–16:** Interfaces vs types, unions, intersections, literal types, enums
- **Day 17:** Generics — functions, interfaces, constraints
- **Day 18:** Utility types (`Partial`, `Pick`, `Omit`, `Record`), type narrowing, type guards
- **Day 19:** TS with Node — ts-node, build setup, declaration files
- **Day 20:** 🛠️ **Mini project:** Rewrite expense tracker in TypeScript (strict mode)

## 📅 Phase 2: Node.js + Express + REST APIs (Days 21–40)

### Node.js Core (Days 21–27)
- **Day 21–22:** Node architecture, REPL, CommonJS vs ESM, npm/pnpm, package.json scripts
- **Day 23–24:** Core modules — `fs`, `path`, `os`, `events` (EventEmitter), `http` (raw server)
- **Day 25–26:** Streams, buffers, piping; process, env variables
- **Day 27:** 🛠️ **Mini project:** CLI task manager (file-based, in TypeScript)

### Express + REST (Days 28–40)
- **Day 28–29:** Express setup (with TS), routing, middleware chain
- **Day 30–31:** Req/res cycle — params, query, body, headers; REST design & status codes
- **Day 32–33:** Error handling middleware, async error wrapper, custom error classes
- **Day 34–35:** Validation with Zod, request DTOs
- **Day 36:** File uploads (multer), static files
- **Day 37–38:** Pagination, filtering, sorting, API versioning, clean project structure (routes → controllers → services)
- **Day 39:** API docs with Swagger/OpenAPI + Postman collections
- **Day 40:** 🛠️ **Mini project:** Notes/Todo REST API (TS + Express + Zod, file storage)

## 📅 Phase 3: SQL + PostgreSQL + Prisma (Days 41–55)

- **Day 41–42:** DB fundamentals — RDBMS concepts, SQL vs NoSQL, when to use what
- **Day 43–45:** SQL core — SELECT, WHERE, ORDER BY, LIMIT; INSERT/UPDATE/DELETE; aggregate functions, GROUP BY, HAVING
- **Day 46–47:** Joins (inner/left/right/full), subqueries, views
- **Day 48:** Indexes, EXPLAIN basics, transactions & ACID
- **Day 49:** PostgreSQL specifics — data types, JSONB, constraints, relationships design
- **Day 50–51:** Prisma — schema, migrations, CRUD queries, relations
- **Day 52–53:** Prisma advanced — transactions, aggregations, pagination patterns, seeding
- **Day 54:** DB design practice — design schemas for 3 real apps (e-commerce, chat, booking)
- **Day 55:** 🛠️ **Mini project:** Blog API with Postgres + Prisma (users, posts, comments, likes)

## 📅 Phase 4: Production Backend (Days 56–65)

- **Day 56–57:** Auth — bcrypt password hashing, JWT (access + refresh tokens), RBAC roles
- **Day 58:** Security — helmet, CORS, rate limiting, injection attacks, OWASP top 10 awareness
- **Day 59–60:** Testing — Jest/Vitest basics, unit tests for services, supertest for API integration tests
- **Day 61–62:** Redis — caching (cache-aside), sessions, rate limiting with Redis
- **Day 63–64:** Docker — Dockerfile, docker-compose (API + Postgres + Redis), env configs
- **Day 65:** 🛠️ **Milestone project:** Production-ready Auth API — register/login/refresh/roles, tested, dockerized

## 📅 Phase 5: Python + LLM Fundamentals (Days 66–80)

### Python for AI (Days 66–72)
- **Day 66–67:** Python syntax sprint — variables, functions, lists/dicts/sets, comprehensions (fast, you know programming now)
- **Day 68:** OOP in Python, modules, virtual environments (venv/uv), pip
- **Day 69:** Async Python, type hints, Pydantic
- **Day 70–71:** FastAPI — routes, request/response models, dependency injection
- **Day 72:** 🛠️ **Mini project:** FastAPI CRUD API with Pydantic validation

### LLM Fundamentals (Days 73–80)
- **Day 73:** How LLMs work — tokens, embeddings, context window, temperature, top-p
- **Day 74–75:** OpenAI/Gemini API — chat completions, system prompts, streaming responses
- **Day 76:** Prompt engineering — few-shot, chain-of-thought, structured outputs (JSON mode)
- **Day 77:** Function calling / tool use with LLM APIs
- **Day 78:** Embeddings deep dive — semantic search, cosine similarity
- **Day 79:** Vector databases — pgvector/Chroma basics, storing & querying embeddings
- **Day 80:** 🛠️ **Mini project:** Semantic search API over your own notes (FastAPI + embeddings + pgvector)

## 📅 Phase 6: RAG + LangChain + LangGraph (Days 81–90)

- **Day 81–82:** RAG concept — chunking strategies, retrieval, augmented generation pipeline
- **Day 83:** Document loaders & text splitters — PDFs, markdown, web pages
- **Day 84–85:** LangChain — chains, prompt templates, output parsers, memory
- **Day 86:** Retrieval in LangChain — retrievers, re-ranking, hybrid search basics
- **Day 87–88:** LangGraph — state graphs, nodes & edges, conditional routing, cycles
- **Day 89:** Evaluating RAG — relevance, faithfulness, simple eval setup
- **Day 90:** 🛠️ **Milestone project:** "Chat with your PDF" RAG app (FastAPI + LangChain + pgvector, streaming answers)

## 📅 Phase 7: Agents + Tools + Deployment (Days 91–101)

- **Day 91–92:** Agent fundamentals — ReAct pattern, planning, tool calling loops
- **Day 93–94:** Build agents with LangGraph — multi-step agent with tools (search, calculator, DB query)
- **Day 95:** MCP (Model Context Protocol) basics — what it is, building a simple MCP server
- **Day 96:** Multi-agent patterns — supervisor/worker, handoffs
- **Day 97:** Guardrails — input/output validation, cost control, observability (LangSmith/logging)
- **Day 98–99:** Deployment — dockerize the AI app, deploy API + vector DB (Render/Railway/VPS), CI with GitHub Actions
- **Day 100:** 🏆 **Capstone:** AI Agent backend — an agent that answers from your docs (RAG) + calls real tools (DB, web search), with auth, rate limiting, Docker, deployed live
- **Day 101:** 🎉 Polish — READMEs, API docs, demo video, update resume & LinkedIn as **AI Backend Engineer**

---

## ⏱️ Daily 2-Hour Split

| Time | What |
|------|------|
| 60–70 min | Learn (docs, course, reading) |
| 40–50 min | Code / build (apply immediately) |
| 5–10 min | Notes + commit + log progress |

## 📏 Rules

1. ✅ Minimum 1 commit every day — no zero days
2. 📝 Keep daily notes in `notes/day-XX.md`
3. 🔁 Sunday = revision + catch-up (don't move on with gaps)
4. 🚫 No tutorial hell — every phase ends with a build
5. 📣 Share milestone projects on LinkedIn (Day 65, 90, 100)

## 📚 Resources

- [JavaScript.info](https://javascript.info) · [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Node.js Docs](https://nodejs.org/docs) · [Express Docs](https://expressjs.com)
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com) · [Prisma Docs](https://www.prisma.io/docs)
- [FastAPI Docs](https://fastapi.tiangolo.com) · [OpenAI Cookbook](https://cookbook.openai.com)
- [LangChain Docs](https://python.langchain.com) · [LangGraph Docs](https://langchain-ai.github.io/langgraph/)
- [roadmap.sh/backend](https://roadmap.sh/backend) · [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)

---

**Progress: Day 0 / 101 — Let's go! 🔥**
