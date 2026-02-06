# ObjectiveAI Index

> **Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using **ensembles of LLMs**. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

**API:** https://api.objective-ai.io | [Website](https://objective-ai.io) | [Discord](https://discord.gg/gbNFHensby) | [npm](https://www.npmjs.com/package/objectiveai) | [crates.io](https://crates.io/crates/objectiveai)

---

## Table of Contents

- [Core Concepts](#core-concepts)
- [Repository Structure](#repository-structure)
- [objectiveai-rs (Rust SDK)](#objectiveai-rs-rust-sdk)
- [objectiveai-api (API Server)](#objectiveai-api-api-server)
- [objectiveai-js (TypeScript SDK)](#objectiveai-js-typescript-sdk)
- [objectiveai-rs-wasm-js (WASM Bindings)](#objectiveai-rs-wasm-js-wasm-bindings)
- [objectiveai-function-agent-js (Function Agent)](#objectiveai-function-agent-js-function-agent)
- [objectiveai-github-discord-notifier](#objectiveai-github-discord-notifier)
- [objectiveai-web (Web Interface)](#objectiveai-web-web-interface)
- [Key Design Principles](#key-design-principles)
- [How It All Fits Together](#how-it-all-fits-together)

---

## Core Concepts

### Ensemble LLM
A fully-specified configuration of a single upstream LLM including model identity (e.g., `openai/gpt-4o`), prompt structure (prefix/suffix messages), decoding parameters (temperature, top_p, etc.), output mode (`instruction`, `json_schema`, `tool_call`), and provider preferences. **Content-addressed:** IDs are computed deterministically from the definition using XXHash3-128.

### Ensemble
A collection of Ensemble LLMs used together for voting. Ensembles are **immutable** (any change produces a new ID), **do NOT contain weights** (weights are execution-time parameters), and are **deduplicated** (duplicate LLMs merged with counts summed). Total LLM count must be between 1 and 128.

### Weights
Execution-time parameters controlling each LLM's influence. Weights are external to Ensembles (same Ensemble can behave differently with different weights), learnable via training (Profiles), and never baked into definitions.

### Vector Completions
The core primitive. Produces **scores**, not text:
1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses (probabilistically via logprobs)
4. Votes are combined using **weights** to produce **scores**
5. Returns a vector of scores that sums to 1

**Probabilistic Voting:** ObjectiveAI bypasses the sampler using logprobs to capture the model's full preference distribution. A prefix tree (`pfx.rs`) structures responses around logprobs limits, enabling voting over hundreds of options.

### Functions
Composable scoring pipelines. **Data in -> Score(s) out.** Functions execute a list of **tasks** (Vector Completions or other Functions) and produce either a **Scalar** (single score in [0, 1]) or **Vector** (array of scores summing to ~1). Functions are GitHub-hosted as `function.json` at repository root, referenced by `owner/repo`.

### Profiles
Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs -- it learns optimal **weights** over fixed models. Training provides a dataset of inputs with expected outputs, and ObjectiveAI adjusts weights to minimize loss. Profiles are GitHub-hosted as `profile.json`.

### Expression System
Functions use **expressions** for dynamic behavior:
- **JMESPath** (`{"$jmespath": "..."}`) - JSON query language
- **Starlark** (`{"$starlark": "..."}`) - Python-like configuration language (not Turing-complete)

Expressions power input maps, task skip/map conditions, task input resolution, and output transformations.

---

## Repository Structure

```
objectiveai/
├── CLAUDE.md                          # Comprehensive project documentation
├── README.md                          # Project overview
├── Cargo.toml                         # Rust workspace definition
├── Cargo.lock                         # Rust dependency lock
├── package.json                       # npm workspace definition
├── package-lock.json                  # npm dependency lock
├── LICENSE                            # MIT License
├── objectiveai-rs/                    # Rust SDK (core crate)
├── objectiveai-api/                   # API server (self-hostable)
├── objectiveai-rs-wasm-js/            # WASM bindings for browser/Node.js
├── objectiveai-js/                    # TypeScript SDK (npm: objectiveai)
├── objectiveai-function-agent-js/     # Function Agent SDK (@objectiveai/function-agent)
├── objectiveai-github-discord-notifier/ # GitHub-to-Discord webhook bridge
└── objectiveai-web/                   # Next.js web interface
```

**Key top-level files:**
- [objectiveai/CLAUDE.md](objectiveai/CLAUDE.md) - Comprehensive developer documentation
- [objectiveai/README.md](objectiveai/README.md) - Project overview and getting started
- [objectiveai/Cargo.toml](objectiveai/Cargo.toml) - Rust workspace (members: objectiveai-api, objectiveai-rs, objectiveai-rs-wasm-js)
- [objectiveai/package.json](objectiveai/package.json) - npm workspace (members: objectiveai-function-agent-js, objectiveai-js, objectiveai-web)

---

## objectiveai-rs (Rust SDK)

The core crate providing data structures, validation, deterministic ID computation, client-side Function compilation, and an optional HTTP client.

**Package:** `objectiveai` v0.1.5 on crates.io | Rust edition 2024

### Key Dependencies
- `jmespath` (0.5.0) - JSON query language for expressions
- `starlark` (0.13.0) - Python-like configuration language
- `twox-hash` - XXHash3-128 for content-addressed IDs
- `rust_decimal` - High-precision decimal arithmetic
- `serde` / `serde_json` - Serialization/deserialization
- `reqwest` + `reqwest-eventsource` - HTTP client with SSE (optional `http` feature)

### File Index

#### Root
- [objectiveai/objectiveai-rs/Cargo.toml](objectiveai/objectiveai-rs/Cargo.toml) - Crate configuration, dependencies, features
- [objectiveai/objectiveai-rs/src/lib.rs](objectiveai/objectiveai-rs/src/lib.rs) - Library entry point, module re-exports, crate documentation
- [objectiveai/objectiveai-rs/src/error.rs](objectiveai/objectiveai-rs/src/error.rs) - Error types
- [objectiveai/objectiveai-rs/src/prefixed_uuid.rs](objectiveai/objectiveai-rs/src/prefixed_uuid.rs) - UUID with prefix utilities

#### auth/ - Authentication
- [objectiveai/objectiveai-rs/src/auth/mod.rs](objectiveai/objectiveai-rs/src/auth/mod.rs) - Auth module root
- [objectiveai/objectiveai-rs/src/auth/api_key.rs](objectiveai/objectiveai-rs/src/auth/api_key.rs) - API key types
- [objectiveai/objectiveai-rs/src/auth/request.rs](objectiveai/objectiveai-rs/src/auth/request.rs) - Auth request types
- [objectiveai/objectiveai-rs/src/auth/response.rs](objectiveai/objectiveai-rs/src/auth/response.rs) - Auth response types
- [objectiveai/objectiveai-rs/src/auth/http.rs](objectiveai/objectiveai-rs/src/auth/http.rs) - Auth HTTP client

#### ensemble_llm/ - Ensemble LLM Configuration
- [objectiveai/objectiveai-rs/src/ensemble_llm/mod.rs](objectiveai/objectiveai-rs/src/ensemble_llm/mod.rs) - Module overview, documents content-addressed identity
- [objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs](objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs) - **Core types:** `EnsembleLlmBase` (model, output_mode, messages, sampling params), `WithFallbacksAndCount`, validation (`prepare()`, `validate()`, `id()`)
- [objectiveai/objectiveai-rs/src/ensemble_llm/output_mode.rs](objectiveai/objectiveai-rs/src/ensemble_llm/output_mode.rs) - OutputMode enum (`instruction`, `json_schema`, `tool_call`)
- [objectiveai/objectiveai-rs/src/ensemble_llm/provider.rs](objectiveai/objectiveai-rs/src/ensemble_llm/provider.rs) - Provider preferences
- [objectiveai/objectiveai-rs/src/ensemble_llm/reasoning.rs](objectiveai/objectiveai-rs/src/ensemble_llm/reasoning.rs) - Reasoning configuration
- [objectiveai/objectiveai-rs/src/ensemble_llm/stop.rs](objectiveai/objectiveai-rs/src/ensemble_llm/stop.rs) - Stop sequences
- [objectiveai/objectiveai-rs/src/ensemble_llm/verbosity.rs](objectiveai/objectiveai-rs/src/ensemble_llm/verbosity.rs) - Output verbosity level
- [objectiveai/objectiveai-rs/src/ensemble_llm/response.rs](objectiveai/objectiveai-rs/src/ensemble_llm/response.rs) - Response types
- [objectiveai/objectiveai-rs/src/ensemble_llm/http.rs](objectiveai/objectiveai-rs/src/ensemble_llm/http.rs) - HTTP client

#### ensemble/ - Ensemble Definitions
- [objectiveai/objectiveai-rs/src/ensemble/mod.rs](objectiveai/objectiveai-rs/src/ensemble/mod.rs) - Module overview, documents immutability and deduplication
- [objectiveai/objectiveai-rs/src/ensemble/ensemble.rs](objectiveai/objectiveai-rs/src/ensemble/ensemble.rs) - **Core types:** `EnsembleBase`, `Ensemble` (with content-addressed ID). TryFrom validates, merges duplicates, sorts by full_id, computes XXHash3-128 ID (base62-encoded to 22 chars)
- [objectiveai/objectiveai-rs/src/ensemble/response.rs](objectiveai/objectiveai-rs/src/ensemble/response.rs) - Response types
- [objectiveai/objectiveai-rs/src/ensemble/http.rs](objectiveai/objectiveai-rs/src/ensemble/http.rs) - HTTP client

#### chat/completions/ - Chat Completions
- [objectiveai/objectiveai-rs/src/chat/mod.rs](objectiveai/objectiveai-rs/src/chat/mod.rs) - Chat module root
- [objectiveai/objectiveai-rs/src/chat/completions/mod.rs](objectiveai/objectiveai-rs/src/chat/completions/mod.rs) - Chat completions module (request, response, http)
- [objectiveai/objectiveai-rs/src/chat/completions/http.rs](objectiveai/objectiveai-rs/src/chat/completions/http.rs) - HTTP client
- **Request types:**
  - [objectiveai/objectiveai-rs/src/chat/completions/request/mod.rs](objectiveai/objectiveai-rs/src/chat/completions/request/mod.rs)
  - [objectiveai/objectiveai-rs/src/chat/completions/request/chat_completion_create_params.rs](objectiveai/objectiveai-rs/src/chat/completions/request/chat_completion_create_params.rs) - Create params
  - [objectiveai/objectiveai-rs/src/chat/completions/request/message.rs](objectiveai/objectiveai-rs/src/chat/completions/request/message.rs) - Message types
  - [objectiveai/objectiveai-rs/src/chat/completions/request/model.rs](objectiveai/objectiveai-rs/src/chat/completions/request/model.rs) - Model specification
  - [objectiveai/objectiveai-rs/src/chat/completions/request/tool.rs](objectiveai/objectiveai-rs/src/chat/completions/request/tool.rs) - Tool definitions
  - [objectiveai/objectiveai-rs/src/chat/completions/request/tool_choice.rs](objectiveai/objectiveai-rs/src/chat/completions/request/tool_choice.rs) - Tool choice
  - [objectiveai/objectiveai-rs/src/chat/completions/request/provider.rs](objectiveai/objectiveai-rs/src/chat/completions/request/provider.rs) - Provider config
  - [objectiveai/objectiveai-rs/src/chat/completions/request/response_format.rs](objectiveai/objectiveai-rs/src/chat/completions/request/response_format.rs) - Response format
  - [objectiveai/objectiveai-rs/src/chat/completions/request/prediction.rs](objectiveai/objectiveai-rs/src/chat/completions/request/prediction.rs) - Prediction config
- **Response types:**
  - [objectiveai/objectiveai-rs/src/chat/completions/response/mod.rs](objectiveai/objectiveai-rs/src/chat/completions/response/mod.rs)
  - [objectiveai/objectiveai-rs/src/chat/completions/response/usage.rs](objectiveai/objectiveai-rs/src/chat/completions/response/usage.rs) - Usage/cost tracking
  - [objectiveai/objectiveai-rs/src/chat/completions/response/logprobs.rs](objectiveai/objectiveai-rs/src/chat/completions/response/logprobs.rs) - Log probability data
  - [objectiveai/objectiveai-rs/src/chat/completions/response/finish_reason.rs](objectiveai/objectiveai-rs/src/chat/completions/response/finish_reason.rs) - Finish reasons
  - [objectiveai/objectiveai-rs/src/chat/completions/response/role.rs](objectiveai/objectiveai-rs/src/chat/completions/response/role.rs) - Role enum
  - [objectiveai/objectiveai-rs/src/chat/completions/response/image.rs](objectiveai/objectiveai-rs/src/chat/completions/response/image.rs) - Image responses
  - [objectiveai/objectiveai-rs/src/chat/completions/response/util.rs](objectiveai/objectiveai-rs/src/chat/completions/response/util.rs) - Response utilities
  - **Unary:** [objectiveai/objectiveai-rs/src/chat/completions/response/unary/](objectiveai/objectiveai-rs/src/chat/completions/response/unary/) - `chat_completion.rs`, `choice.rs`, `message.rs`, `object.rs`, `tool_call.rs`
  - **Streaming:** [objectiveai/objectiveai-rs/src/chat/completions/response/streaming/](objectiveai/objectiveai-rs/src/chat/completions/response/streaming/) - `chat_completion_chunk.rs`, `choice.rs`, `delta.rs`, `object.rs`, `tool_call.rs`

#### vector/completions/ - Vector Completions
- [objectiveai/objectiveai-rs/src/vector/mod.rs](objectiveai/objectiveai-rs/src/vector/mod.rs) - Vector module root
- [objectiveai/objectiveai-rs/src/vector/completions/mod.rs](objectiveai/objectiveai-rs/src/vector/completions/mod.rs) - Vector completions module
- [objectiveai/objectiveai-rs/src/vector/completions/http.rs](objectiveai/objectiveai-rs/src/vector/completions/http.rs) - HTTP client
- **Request:**
  - [objectiveai/objectiveai-rs/src/vector/completions/request/mod.rs](objectiveai/objectiveai-rs/src/vector/completions/request/mod.rs)
  - [objectiveai/objectiveai-rs/src/vector/completions/request/vector_completion_create_params.rs](objectiveai/objectiveai-rs/src/vector/completions/request/vector_completion_create_params.rs) - Create params
  - [objectiveai/objectiveai-rs/src/vector/completions/request/ensemble.rs](objectiveai/objectiveai-rs/src/vector/completions/request/ensemble.rs) - Ensemble in request
- **Response:**
  - [objectiveai/objectiveai-rs/src/vector/completions/response/mod.rs](objectiveai/objectiveai-rs/src/vector/completions/response/mod.rs)
  - [objectiveai/objectiveai-rs/src/vector/completions/response/usage.rs](objectiveai/objectiveai-rs/src/vector/completions/response/usage.rs) - Usage tracking
  - [objectiveai/objectiveai-rs/src/vector/completions/response/vote.rs](objectiveai/objectiveai-rs/src/vector/completions/response/vote.rs) - Vote types
  - **Unary:** [objectiveai/objectiveai-rs/src/vector/completions/response/unary/](objectiveai/objectiveai-rs/src/vector/completions/response/unary/) - `vector_completion.rs`, `chat_completion.rs`, `object.rs`
  - **Streaming:** [objectiveai/objectiveai-rs/src/vector/completions/response/streaming/](objectiveai/objectiveai-rs/src/vector/completions/response/streaming/) - `vector_completion_chunk.rs`, `chat_completion_chunk.rs`, `object.rs`
- **Cache:** [objectiveai/objectiveai-rs/src/vector/completions/cache/](objectiveai/objectiveai-rs/src/vector/completions/cache/) - `request.rs`, `response.rs`, `http.rs`

#### functions/ - Functions, Tasks, Profiles, Expressions
- [objectiveai/objectiveai-rs/src/functions/mod.rs](objectiveai/objectiveai-rs/src/functions/mod.rs) - Module overview: Functions transform input into scores
- [objectiveai/objectiveai-rs/src/functions/function.rs](objectiveai/objectiveai-rs/src/functions/function.rs) - **Core:** `RemoteFunction` (Scalar/Vector), `InlineFunction` (Scalar/Vector), compilation methods (`compile_tasks()`, `compile_input_maps()`, `compile_output_length()`, `compile_input_split()`, `compile_input_merge()`)
- [objectiveai/objectiveai-rs/src/functions/task.rs](objectiveai/objectiveai-rs/src/functions/task.rs) - **Task types:** `ScalarFunctionTask`, `VectorFunctionTask`, `VectorCompletionTask`. Each supports `skip`, `map`, `input`, `output` expressions. `CompiledTask` = `One(Task)` | `Many(Vec<Task>)`
- [objectiveai/objectiveai-rs/src/functions/profile.rs](objectiveai/objectiveai-rs/src/functions/profile.rs) - **Profile types:** `RemoteProfile`, `InlineProfile`, `TaskProfile` (RemoteFunction, InlineFunction, VectorCompletion with ensemble + weights)
- [objectiveai/objectiveai-rs/src/functions/response.rs](objectiveai/objectiveai-rs/src/functions/response.rs) - Function response types
- [objectiveai/objectiveai-rs/src/functions/http.rs](objectiveai/objectiveai-rs/src/functions/http.rs) - HTTP client
- **Expression engine:**
  - [objectiveai/objectiveai-rs/src/functions/expression/mod.rs](objectiveai/objectiveai-rs/src/functions/expression/mod.rs) - Expression module overview
  - [objectiveai/objectiveai-rs/src/functions/expression/expression.rs](objectiveai/objectiveai-rs/src/functions/expression/expression.rs) - `Expression` enum (JMESPath | Starlark), `WithExpression<T>`, `OneOrMany<T>`, `compile_one()` / `compile_one_or_many()`
  - [objectiveai/objectiveai-rs/src/functions/expression/input.rs](objectiveai/objectiveai-rs/src/functions/expression/input.rs) - `Input` enum (Object, Array, String, Number, etc.), `InputExpression`, `InputSchema` (with validation), `InputMaps`
  - [objectiveai/objectiveai-rs/src/functions/expression/params.rs](objectiveai/objectiveai-rs/src/functions/expression/params.rs) - `Params` context (input, output, map), `TaskOutput` variants, `VectorCompletionOutput`, `FunctionOutput` (Scalar/Vector/Err)
  - [objectiveai/objectiveai-rs/src/functions/expression/runtime.rs](objectiveai/objectiveai-rs/src/functions/expression/runtime.rs) - **JMESPath runtime** with custom functions: `add`, `subtract`, `multiply`, `divide`, `mod`, `zip_map`, `l1_normalize`
  - [objectiveai/objectiveai-rs/src/functions/expression/starlark.rs](objectiveai/objectiveai-rs/src/functions/expression/starlark.rs) - **Starlark evaluation engine** with custom functions: `sum`, `abs`, `float`, `round`. Injects variables (`input`, `output`, `map`) into evaluation context
  - [objectiveai/objectiveai-rs/src/functions/expression/error.rs](objectiveai/objectiveai-rs/src/functions/expression/error.rs) - Expression errors
- **Executions:**
  - [objectiveai/objectiveai-rs/src/functions/executions/mod.rs](objectiveai/objectiveai-rs/src/functions/executions/mod.rs)
  - [objectiveai/objectiveai-rs/src/functions/executions/http.rs](objectiveai/objectiveai-rs/src/functions/executions/http.rs) - Execution HTTP client
  - [objectiveai/objectiveai-rs/src/functions/executions/retry_token.rs](objectiveai/objectiveai-rs/src/functions/executions/retry_token.rs) - Retry token for resuming
  - **Request:** [objectiveai/objectiveai-rs/src/functions/executions/request/](objectiveai/objectiveai-rs/src/functions/executions/request/) - `body.rs`, `path.rs`, `reasoning.rs`, `request.rs`, `strategy.rs`
  - **Response Unary:** [objectiveai/objectiveai-rs/src/functions/executions/response/unary/](objectiveai/objectiveai-rs/src/functions/executions/response/unary/) - `function_execution.rs`, `function_execution_task.rs`, `reasoning_summary.rs`, `task.rs`, `vector_completion_task.rs`
  - **Response Streaming:** [objectiveai/objectiveai-rs/src/functions/executions/response/streaming/](objectiveai/objectiveai-rs/src/functions/executions/response/streaming/) - `function_execution_chunk.rs`, `function_execution_task_chunk.rs`, `reasoning_summary_chunk.rs`, `task_chunk.rs`, `vector_completion_task_chunk.rs`
- **Profile Computations (Training):**
  - [objectiveai/objectiveai-rs/src/functions/profiles/mod.rs](objectiveai/objectiveai-rs/src/functions/profiles/mod.rs)
  - [objectiveai/objectiveai-rs/src/functions/profiles/http.rs](objectiveai/objectiveai-rs/src/functions/profiles/http.rs)
  - [objectiveai/objectiveai-rs/src/functions/profiles/response.rs](objectiveai/objectiveai-rs/src/functions/profiles/response.rs)
  - [objectiveai/objectiveai-rs/src/functions/profiles/computations/](objectiveai/objectiveai-rs/src/functions/profiles/computations/) - Request: `body.rs`, `dataset.rs`, `path.rs`, `request.rs`. Response: `fitting_stats.rs`, streaming chunks, unary responses

#### http/ - HTTP Client
- [objectiveai/objectiveai-rs/src/http/mod.rs](objectiveai/objectiveai-rs/src/http/mod.rs) - HTTP module
- [objectiveai/objectiveai-rs/src/http/client.rs](objectiveai/objectiveai-rs/src/http/client.rs) - HTTP client implementation
- [objectiveai/objectiveai-rs/src/http/error.rs](objectiveai/objectiveai-rs/src/http/error.rs) - HTTP errors

---

## objectiveai-api (API Server)

Self-hostable REST API server built with Axum. Can be run locally or imported as a library to build custom servers.

**Package:** `objectiveai-api` v0.1.5 | Rust edition 2024

### Key Dependencies
- `objectiveai` (path dependency to core SDK)
- `axum` - Web framework
- `tokio` - Async runtime
- `dashmap` - Concurrent caching
- `reqwest` - HTTP client for upstream calls

### Running Locally
```bash
cd objectiveai-api
OPENROUTER_API_KEY=sk-or-... cargo run --release
```

### File Index

#### Root
- [objectiveai/objectiveai-api/Cargo.toml](objectiveai/objectiveai-api/Cargo.toml) - Crate configuration
- [objectiveai/objectiveai-api/src/lib.rs](objectiveai/objectiveai-api/src/lib.rs) - Library entry point, exports all modules
- [objectiveai/objectiveai-api/src/main.rs](objectiveai/objectiveai-api/src/main.rs) - **REST API server entry point.** Loads env config, creates HTTP clients with caching layers, defines 70+ routes for: Chat Completions, Vector Completions, Functions, Profiles, Auth, Ensembles, Ensemble LLMs. Supports streaming via SSE, CORS for all origins, backoff/retry config.
- [objectiveai/objectiveai-api/src/error.rs](objectiveai/objectiveai-api/src/error.rs) - Error response handling
- [objectiveai/objectiveai-api/src/util.rs](objectiveai/objectiveai-api/src/util.rs) - Streaming and indexing utilities

#### ctx/ - Request Context (Dependency Injection)
- [objectiveai/objectiveai-api/src/ctx/mod.rs](objectiveai/objectiveai-api/src/ctx/mod.rs) - Context module overview
- [objectiveai/objectiveai-api/src/ctx/ctx.rs](objectiveai/objectiveai-api/src/ctx/ctx.rs) - `Context<CTXEXT>` struct with `ext` (custom extension for BYOK), `cost_multiplier`, and per-request caches for ensembles/ensemble_llms to deduplicate concurrent fetches
- [objectiveai/objectiveai-api/src/ctx/ctx_ext.rs](objectiveai/objectiveai-api/src/ctx/ctx_ext.rs) - Context extension trait
- [objectiveai/objectiveai-api/src/ctx/default_ctx_ext.rs](objectiveai/objectiveai-api/src/ctx/default_ctx_ext.rs) - Default extension impl

#### auth/ - Authentication
- [objectiveai/objectiveai-api/src/auth/mod.rs](objectiveai/objectiveai-api/src/auth/mod.rs)
- [objectiveai/objectiveai-api/src/auth/client.rs](objectiveai/objectiveai-api/src/auth/client.rs) - Auth client
- [objectiveai/objectiveai-api/src/auth/objectiveai.rs](objectiveai/objectiveai-api/src/auth/objectiveai.rs) - ObjectiveAI auth impl

#### chat/completions/ - Chat Completions
- [objectiveai/objectiveai-api/src/chat/completions/mod.rs](objectiveai/objectiveai-api/src/chat/completions/mod.rs)
- [objectiveai/objectiveai-api/src/chat/completions/client.rs](objectiveai/objectiveai-api/src/chat/completions/client.rs) - Chat client with backoff and streaming
- [objectiveai/objectiveai-api/src/chat/completions/error.rs](objectiveai/objectiveai-api/src/chat/completions/error.rs)
- **Upstream (OpenRouter):**
  - [objectiveai/objectiveai-api/src/chat/completions/upstream/mod.rs](objectiveai/objectiveai-api/src/chat/completions/upstream/mod.rs)
  - [objectiveai/objectiveai-api/src/chat/completions/upstream/client.rs](objectiveai/objectiveai-api/src/chat/completions/upstream/client.rs) - Upstream client
  - [objectiveai/objectiveai-api/src/chat/completions/upstream/upstream.rs](objectiveai/objectiveai-api/src/chat/completions/upstream/upstream.rs) - Upstream trait
  - [objectiveai/objectiveai-api/src/chat/completions/upstream/params.rs](objectiveai/objectiveai-api/src/chat/completions/upstream/params.rs) - Upstream params
  - **OpenRouter:** [objectiveai/objectiveai-api/src/chat/completions/upstream/openrouter/](objectiveai/objectiveai-api/src/chat/completions/upstream/openrouter/) - Request types (`chat_completion_create_params.rs`, `prompt.rs`, `provider.rs`, `tools.rs`, etc.), Response types (`chat_completion_chunk.rs`, `usage.rs`)
- **Usage Handler:** [objectiveai/objectiveai-api/src/chat/completions/usage_handler/](objectiveai/objectiveai-api/src/chat/completions/usage_handler/) - `usage_handler.rs`, `log_usage_handler.rs`

#### vector/completions/ - Vector Completions
- [objectiveai/objectiveai-api/src/vector/completions/mod.rs](objectiveai/objectiveai-api/src/vector/completions/mod.rs) - Vector completions orchestration module
- [objectiveai/objectiveai-api/src/vector/completions/client.rs](objectiveai/objectiveai-api/src/vector/completions/client.rs) - **Orchestrator client.** Validates responses, fetches ensemble, handles retry via previous votes, creates streaming responses
- [objectiveai/objectiveai-api/src/vector/completions/pfx.rs](objectiveai/objectiveai-api/src/vector/completions/pfx.rs) - **Prefix tree for probabilistic voting.** `Pfx` enum (A-T labels), `PfxTree` (Branch/Leaf), generates prefix keys matching logprobs count (typically 20), enables voting over hundreds of options
- [objectiveai/objectiveai-api/src/vector/completions/response_key.rs](objectiveai/objectiveai-api/src/vector/completions/response_key.rs) - Response key utilities
- [objectiveai/objectiveai-api/src/vector/completions/get_vote.rs](objectiveai/objectiveai-api/src/vector/completions/get_vote.rs) - Vote extraction
- [objectiveai/objectiveai-api/src/vector/completions/error.rs](objectiveai/objectiveai-api/src/vector/completions/error.rs)
- **Cache:** [objectiveai/objectiveai-api/src/vector/completions/cache/](objectiveai/objectiveai-api/src/vector/completions/cache/) - Global cache client
- **Cache Vote Fetcher:** [objectiveai/objectiveai-api/src/vector/completions/cache_vote_fetcher/](objectiveai/objectiveai-api/src/vector/completions/cache_vote_fetcher/) - Retrieve votes from global cache
- **Completion Votes Fetcher:** [objectiveai/objectiveai-api/src/vector/completions/completion_votes_fetcher/](objectiveai/objectiveai-api/src/vector/completions/completion_votes_fetcher/) - Fetch votes from actual LLM inference (excludes cached/RNG votes, includes retries)
- **Usage Handler:** [objectiveai/objectiveai-api/src/vector/completions/usage_handler/](objectiveai/objectiveai-api/src/vector/completions/usage_handler/)

#### functions/ - Function Execution
- [objectiveai/objectiveai-api/src/functions/mod.rs](objectiveai/objectiveai-api/src/functions/mod.rs) - Functions module
- [objectiveai/objectiveai-api/src/functions/client.rs](objectiveai/objectiveai-api/src/functions/client.rs) - Function operations (list, get, usage)
- [objectiveai/objectiveai-api/src/functions/flat_task_profile.rs](objectiveai/objectiveai-api/src/functions/flat_task_profile.rs) - **Key file:** Flattens nested Function + Profile trees for parallel execution. `FlatTaskProfile` enum (Function, MapFunction, VectorCompletion, MapVectorCompletion). `get_flat_task_profile()` recursively builds flattened tasks, fetches remote resources, compiles expressions, validates Profile-Function structure match
- **Executions:**
  - [objectiveai/objectiveai-api/src/functions/executions/mod.rs](objectiveai/objectiveai-api/src/functions/executions/mod.rs)
  - [objectiveai/objectiveai-api/src/functions/executions/client.rs](objectiveai/objectiveai-api/src/functions/executions/client.rs) - **Execution client.** `compute_weighted_function_output()` (weighted average with L1-normalized weights), `apply_task_output_expression()`, orchestrates flattened tasks
  - [objectiveai/objectiveai-api/src/functions/executions/client_tests.rs](objectiveai/objectiveai-api/src/functions/executions/client_tests.rs) - Execution tests
  - [objectiveai/objectiveai-api/src/functions/executions/error.rs](objectiveai/objectiveai-api/src/functions/executions/error.rs)
  - **Usage Handler:** [objectiveai/objectiveai-api/src/functions/executions/usage_handler/](objectiveai/objectiveai-api/src/functions/executions/usage_handler/)
- **Function Fetcher:** [objectiveai/objectiveai-api/src/functions/function_fetcher/](objectiveai/objectiveai-api/src/functions/function_fetcher/) - Fetches Function definitions from GitHub
- **Profile Fetcher:** [objectiveai/objectiveai-api/src/functions/profile_fetcher/](objectiveai/objectiveai-api/src/functions/profile_fetcher/) - Fetches Profile definitions from GitHub
- **Retrieval Client:** [objectiveai/objectiveai-api/src/functions/retrieval_client/](objectiveai/objectiveai-api/src/functions/retrieval_client/) - List functions, usage stats
- **Pair Retrieval Client:** [objectiveai/objectiveai-api/src/functions/pair_retrieval_client/](objectiveai/objectiveai-api/src/functions/pair_retrieval_client/) - Function-Profile pairs, usage stats
- **Profiles:** [objectiveai/objectiveai-api/src/functions/profiles/](objectiveai/objectiveai-api/src/functions/profiles/) - Profile operations
  - [objectiveai/objectiveai-api/src/functions/profiles/client.rs](objectiveai/objectiveai-api/src/functions/profiles/client.rs)
  - **Computations (Training):** [objectiveai/objectiveai-api/src/functions/profiles/computations/](objectiveai/objectiveai-api/src/functions/profiles/computations/) - `client.rs` (training orchestration), `objectiveai.rs` (API impl)
  - **Retrieval Client:** [objectiveai/objectiveai-api/src/functions/profiles/retrieval_client/](objectiveai/objectiveai-api/src/functions/profiles/retrieval_client/)

#### ensemble/ - Ensemble Management
- [objectiveai/objectiveai-api/src/ensemble/mod.rs](objectiveai/objectiveai-api/src/ensemble/mod.rs)
- [objectiveai/objectiveai-api/src/ensemble/client.rs](objectiveai/objectiveai-api/src/ensemble/client.rs)
- **Fetcher:** [objectiveai/objectiveai-api/src/ensemble/fetcher/](objectiveai/objectiveai-api/src/ensemble/fetcher/) - `fetcher.rs` (trait), `caching_fetcher.rs`, `objectiveai.rs`
- **Retrieval Client:** [objectiveai/objectiveai-api/src/ensemble/retrieval_client/](objectiveai/objectiveai-api/src/ensemble/retrieval_client/)

#### ensemble_llm/ - Ensemble LLM Management
- [objectiveai/objectiveai-api/src/ensemble_llm/mod.rs](objectiveai/objectiveai-api/src/ensemble_llm/mod.rs)
- [objectiveai/objectiveai-api/src/ensemble_llm/client.rs](objectiveai/objectiveai-api/src/ensemble_llm/client.rs)
- **Fetcher:** [objectiveai/objectiveai-api/src/ensemble_llm/fetcher/](objectiveai/objectiveai-api/src/ensemble_llm/fetcher/) - `fetcher.rs`, `caching_fetcher.rs`, `objectiveai.rs`
- **Retrieval Client:** [objectiveai/objectiveai-api/src/ensemble_llm/retrieval_client/](objectiveai/objectiveai-api/src/ensemble_llm/retrieval_client/)

---

## objectiveai-js (TypeScript SDK)

The official JavaScript/TypeScript SDK for the ObjectiveAI API.

**Package:** `objectiveai` v1.4.0 on npm | ESM + CommonJS dual build | Zod 4 for runtime validation

### File Index

#### Root
- [objectiveai/objectiveai-js/package.json](objectiveai/objectiveai-js/package.json) - Package configuration
- [objectiveai/objectiveai-js/tsconfig.json](objectiveai/objectiveai-js/tsconfig.json) - TypeScript config (ES2020 target, strict mode)
- [objectiveai/objectiveai-js/tsup.config.ts](objectiveai/objectiveai-js/tsup.config.ts) - Build config (dual ESM/CJS, WASM file copying)
- [objectiveai/objectiveai-js/src/index.ts](objectiveai/objectiveai-js/src/index.ts) - Main exports: `Auth`, `Chat`, `Ensemble`, `EnsembleLlm`, `Functions`, `Vector`, `ObjectiveAI`, `Stream`, `ObjectiveAIFetchError`

#### Core Infrastructure
- [objectiveai/objectiveai-js/src/client.ts](objectiveai/objectiveai-js/src/client.ts) - **Main `ObjectiveAI` class.** HTTP client with Bearer auth, configurable via `apiKey`/`apiBase`/env vars. Methods: `get_unary()`, `post_unary()`, `delete_unary()`, `get_streaming()`, `post_streaming()`, `delete_streaming()`. Supports AbortSignal cancellation.
- [objectiveai/objectiveai-js/src/error.ts](objectiveai/objectiveai-js/src/error.ts) - `ObjectiveAIFetchError` class (extends Error), `ObjectiveAIError` type, JSON error parsing
- [objectiveai/objectiveai-js/src/stream.ts](objectiveai/objectiveai-js/src/stream.ts) - `Stream<T>` class (AsyncIterable), SSE parsing, `[DONE]` detection, `abort()`, `toArray()`
- [objectiveai/objectiveai-js/src/json.ts](objectiveai/objectiveai-js/src/json.ts) - `JsonValue` and `JsonValueExpression` recursive types with Zod schemas
- [objectiveai/objectiveai-js/src/merge.ts](objectiveai/objectiveai-js/src/merge.ts) - Merge utilities for optional/nullable values

#### auth/ - Authentication
- [objectiveai/objectiveai-js/src/auth/index.ts](objectiveai/objectiveai-js/src/auth/index.ts) - Auth namespace exports
- [objectiveai/objectiveai-js/src/auth/api_key/](objectiveai/objectiveai-js/src/auth/api_key/) - `api_key.ts` (types), `http.ts` (endpoints), OpenRouter BYOK keys
- [objectiveai/objectiveai-js/src/auth/credits/](objectiveai/objectiveai-js/src/auth/credits/) - `credits.ts` (types), `http.ts` (endpoints)

#### ensemble/ - Ensemble Types
- [objectiveai/objectiveai-js/src/ensemble/ensemble.ts](objectiveai/objectiveai-js/src/ensemble/ensemble.ts) - `EnsembleBase` and `Ensemble` types
- [objectiveai/objectiveai-js/src/ensemble/http.ts](objectiveai/objectiveai-js/src/ensemble/http.ts) - Ensemble API endpoints
- [objectiveai/objectiveai-js/src/ensemble/wasm.ts](objectiveai/objectiveai-js/src/ensemble/wasm.ts) - WASM validation binding

#### ensemble_llm/ - Ensemble LLM Types
- [objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts](objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts) - `EnsembleLlmBase` (model, output_mode, messages, all sampling params), `WithFallbacksAndCount`, `EnsembleLlm`
- [objectiveai/objectiveai-js/src/ensemble_llm/output_mode.ts](objectiveai/objectiveai-js/src/ensemble_llm/output_mode.ts) - Output mode types
- [objectiveai/objectiveai-js/src/ensemble_llm/provider.ts](objectiveai/objectiveai-js/src/ensemble_llm/provider.ts) - Provider types
- [objectiveai/objectiveai-js/src/ensemble_llm/reasoning.ts](objectiveai/objectiveai-js/src/ensemble_llm/reasoning.ts) - Reasoning types
- [objectiveai/objectiveai-js/src/ensemble_llm/stop.ts](objectiveai/objectiveai-js/src/ensemble_llm/stop.ts) - Stop sequence types
- [objectiveai/objectiveai-js/src/ensemble_llm/verbosity.ts](objectiveai/objectiveai-js/src/ensemble_llm/verbosity.ts) - Verbosity types
- [objectiveai/objectiveai-js/src/ensemble_llm/http.ts](objectiveai/objectiveai-js/src/ensemble_llm/http.ts) - HTTP endpoints
- [objectiveai/objectiveai-js/src/ensemble_llm/wasm.ts](objectiveai/objectiveai-js/src/ensemble_llm/wasm.ts) - WASM validation binding

#### chat/completions/ - Chat Completions
- [objectiveai/objectiveai-js/src/chat/completions/http.ts](objectiveai/objectiveai-js/src/chat/completions/http.ts) - `create()` function (streaming/non-streaming overloads)
- **Request:** [objectiveai/objectiveai-js/src/chat/completions/request/](objectiveai/objectiveai-js/src/chat/completions/request/) - `chat_completion_create_params.ts`, `message.ts`, `model.ts`, `tool.ts`, `tool_choice.ts`, `provider.ts`, `response_format.ts`, `prediction.ts`
- **Response Unary:** [objectiveai/objectiveai-js/src/chat/completions/response/unary/](objectiveai/objectiveai-js/src/chat/completions/response/unary/) - `chat_completion.ts`, `choice.ts`, `message.ts`, `response_object.ts`, `tool_call.ts`
- **Response Streaming:** [objectiveai/objectiveai-js/src/chat/completions/response/streaming/](objectiveai/objectiveai-js/src/chat/completions/response/streaming/) - `chat_completion_chunk.ts`, `choice.ts`, `delta.ts`, `response_object.ts`, `tool_call.ts`
- **Response Common:** `usage.ts`, `logprobs.ts`, `finish_reason.ts`, `role.ts`, `response_image.ts`

#### vector/ - Vector Completions
- [objectiveai/objectiveai-js/src/vector/completions/http.ts](objectiveai/objectiveai-js/src/vector/completions/http.ts) - Vector completions endpoint
- **Request/Response:** Request types (create params, ensemble), Response types (unary + streaming, usage, votes)
- **Cache:** [objectiveai/objectiveai-js/src/vector/completions/cache/](objectiveai/objectiveai-js/src/vector/completions/cache/) - Cache request/response types

#### functions/ - Functions, Tasks, Profiles, Expressions
- [objectiveai/objectiveai-js/src/functions/function.ts](objectiveai/objectiveai-js/src/functions/function.ts) - `InlineScalarFunction`, `InlineVectorFunction`, `RemoteScalarFunction`, `RemoteVectorFunction`, `Function` union type
- [objectiveai/objectiveai-js/src/functions/task.ts](objectiveai/objectiveai-js/src/functions/task.ts) - Task expression types + compiled task types, `CompiledTask` (Task | Task[] | null)
- [objectiveai/objectiveai-js/src/functions/profile.ts](objectiveai/objectiveai-js/src/functions/profile.ts) - `TaskProfile`, `InlineProfile`, `RemoteProfile`, `Profile` union
- [objectiveai/objectiveai-js/src/functions/http.ts](objectiveai/objectiveai-js/src/functions/http.ts) - Functions API (list, retrieve, usage, pairs)
- **Expression:** [objectiveai/objectiveai-js/src/functions/expression/](objectiveai/objectiveai-js/src/functions/expression/) - `expression.ts`, `input.ts`, `params.ts`
- **Executions:** [objectiveai/objectiveai-js/src/functions/executions/](objectiveai/objectiveai-js/src/functions/executions/) - `http.ts` (4 execution endpoints + convenience `create()`), request types (`strategy.ts`, `reasoning.ts`), response types (unary + streaming)
- **Profile Computations:** [objectiveai/objectiveai-js/src/functions/profiles/computations/](objectiveai/objectiveai-js/src/functions/profiles/computations/) - `http.ts`, request types (`dataset.ts`), response types (`fitting_stats.ts`)

#### WASM Integration
- [objectiveai/objectiveai-js/src/wasm/](objectiveai/objectiveai-js/src/wasm/) - WASM bindings for client-side validation
- [objectiveai/objectiveai-js/src/functions/wasm.ts](objectiveai/objectiveai-js/src/functions/wasm.ts) - Function compilation via WASM

---

## objectiveai-rs-wasm-js (WASM Bindings)

WebAssembly bindings exposing Rust SDK functionality to JavaScript/browser environments.

**Package:** `objectiveai-wasm-js` v0.1.5 | Builds as cdylib

### File Index
- [objectiveai/objectiveai-rs-wasm-js/Cargo.toml](objectiveai/objectiveai-rs-wasm-js/Cargo.toml) - Crate configuration
- [objectiveai/objectiveai-rs-wasm-js/src/lib.rs](objectiveai/objectiveai-rs-wasm-js/src/lib.rs) - **All WASM exports:**
  - `validateEnsembleLlm(llm)` - Validate and compute Ensemble LLM ID
  - `validateEnsemble(ensemble)` - Validate and compute Ensemble ID
  - `validateFunctionInput(function, input)` - Validate input against JSON Schema
  - `compileFunctionInputMaps(function, input)` - Evaluate input_maps expressions
  - `compileFunctionTasks(function, input)` - Compile task expressions (JMESPath/Starlark)
  - `compileFunctionOutputLength(function, input)` - Compute expected output vector length
  - `compileFunctionInputSplit(function, input)` - Split input for Swiss System strategy
  - `compileFunctionInputMerge(function, input)` - Merge split inputs
  - `promptId(prompt)` - Content-addressed ID for chat messages
  - `toolsId(tools)` - Content-addressed ID for tools array
  - `vectorResponseId(response)` - Content-addressed ID for vector responses

---

## objectiveai-function-agent-js (Function Agent)

TypeScript SDK for building ObjectiveAI Functions using Claude agents. Provides autonomous Function invention, testing, and publishing.

**Package:** `@objectiveai/function-agent` v0.1.0 | CLI: `objectiveai-function-agent`

### File Index
- [objectiveai/objectiveai-function-agent-js/package.json](objectiveai/objectiveai-function-agent-js/package.json) - Package config (depends on `@anthropic-ai/claude-agent-sdk`, `objectiveai`, `zod`)
- [objectiveai/objectiveai-function-agent-js/src/index.ts](objectiveai/objectiveai-function-agent-js/src/index.ts) - Main exports: `Claude`, `GitHub`, `init`, `buildFunction`, `buildProfile`, `runTests`, `spawnApiServer`, `createFileLogger`
- [objectiveai/objectiveai-function-agent-js/src/cli.ts](objectiveai/objectiveai-function-agent-js/src/cli.ts) - CLI with `invent` and `handle-issues` commands
- [objectiveai/objectiveai-function-agent-js/src/init.ts](objectiveai/objectiveai-function-agent-js/src/init.ts) - Initialization: git setup, submodule, fetch example function-profile pairs, write SPEC.md
- [objectiveai/objectiveai-function-agent-js/src/build.ts](objectiveai/objectiveai-function-agent-js/src/build.ts) - `buildFunction()` (reads from `function/*.json`), `buildProfile()` (default 5 LLMs: gpt-4.1-nano, gemini-2.5-flash-lite, deepseek-v3.2, gpt-4o-mini, grok-4.1-fast)
- [objectiveai/objectiveai-function-agent-js/src/test.ts](objectiveai/objectiveai-function-agent-js/src/test.ts) - Comprehensive test suite: schema validation, task type validation, compiled task checks, split/merge validation, execution validation
- [objectiveai/objectiveai-function-agent-js/src/apiServer.ts](objectiveai/objectiveai-function-agent-js/src/apiServer.ts) - Local API server management (random port 10000-60000, cargo build)
- [objectiveai/objectiveai-function-agent-js/src/exampleInput.ts](objectiveai/objectiveai-function-agent-js/src/exampleInput.ts) - Example input handling
- [objectiveai/objectiveai-function-agent-js/src/logging.ts](objectiveai/objectiveai-function-agent-js/src/logging.ts) - File logger
- [objectiveai/objectiveai-function-agent-js/src/util.ts](objectiveai/objectiveai-function-agent-js/src/util.ts) - Utilities
- **Claude Agent:**
  - [objectiveai/objectiveai-function-agent-js/src/claude/index.ts](objectiveai/objectiveai-function-agent-js/src/claude/index.ts) - Claude module exports
  - [objectiveai/objectiveai-function-agent-js/src/claude/allowedTools.ts](objectiveai/objectiveai-function-agent-js/src/claude/allowedTools.ts) - Tool permissions
  - [objectiveai/objectiveai-function-agent-js/src/claude/handleIssues.ts](objectiveai/objectiveai-function-agent-js/src/claude/handleIssues.ts) - GitHub issue handling
  - [objectiveai/objectiveai-function-agent-js/src/claude/planIndex.ts](objectiveai/objectiveai-function-agent-js/src/claude/planIndex.ts) - Plan index
  - [objectiveai/objectiveai-function-agent-js/src/claude/promptResources.ts](objectiveai/objectiveai-function-agent-js/src/claude/promptResources.ts) - Prompt resources
  - **Invent:** [objectiveai/objectiveai-function-agent-js/src/claude/invent/](objectiveai/objectiveai-function-agent-js/src/claude/invent/) - `index.ts` (routes to vector/function tasks), `inventVectorTasks.ts` (depth=0), `inventFunctionTasks.ts` (depth>0)
  - **Prepare:** [objectiveai/objectiveai-function-agent-js/src/claude/prepare/](objectiveai/objectiveai-function-agent-js/src/claude/prepare/) - `index.ts`, `essay.ts`, `essayTasks.ts`, `functionType.ts`, `githubName.ts`, `handleOpenIssues.ts`, `learnExamples.ts`, `learnSubmodule.ts`, `spec.ts`
- [objectiveai/objectiveai-function-agent-js/src/github/index.ts](objectiveai/objectiveai-function-agent-js/src/github/index.ts) - GitHub integration

---

## objectiveai-github-discord-notifier

Python FastAPI webhook server bridging GitHub events to Discord notifications.

### File Index
- [objectiveai/objectiveai-github-discord-notifier/main.py](objectiveai/objectiveai-github-discord-notifier/main.py) - FastAPI server: HMAC SHA256 webhook validation, PR opened/closed and Issue opened/closed notifications, smart message truncation (2000 char Discord limit)
- [objectiveai/objectiveai-github-discord-notifier/requirements.txt](objectiveai/objectiveai-github-discord-notifier/requirements.txt) - fastapi, uvicorn, discord.py, python-dotenv, httpx
- [objectiveai/objectiveai-github-discord-notifier/Dockerfile](objectiveai/objectiveai-github-discord-notifier/Dockerfile) - Multi-stage Docker build (Python 3.12-slim)
- [objectiveai/objectiveai-github-discord-notifier/CLAUDE.md](objectiveai/objectiveai-github-discord-notifier/CLAUDE.md) - Task specification

---

## objectiveai-web (Web Interface)

Next.js 15 web application with React 19, providing documentation, account management, and API key management.

**Package:** `@objectiveai/web` v0.1.0 (private)

### Key Dependencies
- Next.js 15.2.4, React 19, Tailwind CSS 4.1.4
- `next-auth` - Authentication
- `stripe` / `@stripe/stripe-js` - Payment processing
- `objectiveai` - Core SDK
- `@dnd-kit/*` - Drag-and-drop
- `react-markdown` / `react-syntax-highlighter` - Content rendering

### File Index
- [objectiveai/objectiveai-web/package.json](objectiveai/objectiveai-web/package.json) - Package configuration
- [objectiveai/objectiveai-web/next.config.ts](objectiveai/objectiveai-web/next.config.ts) - Next.js config (transpiles objectiveai, remote image patterns)
- [objectiveai/objectiveai-web/src/app/layout.tsx](objectiveai/objectiveai-web/src/app/layout.tsx) - Root layout (Inter + Roboto Mono fonts, theme support)
- [objectiveai/objectiveai-web/src/app/page.tsx](objectiveai/objectiveai-web/src/app/page.tsx) - Home page (redirects to /docs)

**App Routes:**
- `/account/credits` - [page.tsx](objectiveai/objectiveai-web/src/app/account/credits/page.tsx) - Credit management
- `/account/keys` - [page.tsx](objectiveai/objectiveai-web/src/app/account/keys/page.tsx) - API key management
- `/docs` - [page.tsx](objectiveai/objectiveai-web/src/app/docs/page.tsx) - Documentation hub
- `/docs/sdks` - [page.tsx](objectiveai/objectiveai-web/src/app/docs/sdks/page.tsx) - SDK documentation
- `/docs/api/post/chat/completions` - Chat completions docs
- `/docs/api/post/vector/completions` - Vector completions docs
- `/docs/api/post/functions/*` - Function execution docs
- `/docs/api/get/functions/*` - Function retrieval docs
- `/docs/api/get/ensembles/*` - Ensemble docs
- `/docs/api/get/ensemble_llms/*` - Ensemble LLM docs
- `/docs/api/*/auth/*` - Auth endpoint docs
- `/privacy` - Privacy policy
- `/terms` - Terms of service

---

## Key Design Principles

1. **Content-Addressed Identities** - Reproducibility via deterministic XXHash3-128 IDs. Identical definitions always produce identical IDs.

2. **Weights Separate from Definitions** - Same Ensemble, different behaviors. Weights are execution-time parameters, never baked into entity definitions.

3. **Composition** - Functions call Functions, building complex pipelines from simple parts. Tasks can be Vector Completions or nested Functions.

4. **No Fine-Tuning** - Learn weights over fixed models. Faster, more interpretable, and cheaper than traditional fine-tuning.

5. **Cross-Environment** - Same logic in Rust (core), Node.js (via WASM), and browsers (via WASM). The Rust SDK is the source of truth.

6. **Probabilistic Voting via Logprobs** - Bypasses the sampler to capture full preference distributions. Uses prefix trees for scaling to hundreds of options.

7. **GitHub-Hosted Definitions** - Functions and Profiles are stored as JSON files in GitHub repositories, referenced by `owner/repo` with optional commit SHA for immutability.

---

## How It All Fits Together

```
                                                  GitHub Repos
                                                  +--------------------------+
                                                  | function.json            |
                                                  | profile.json             |
                                                  +------------+-------------+
                                                               |
     +-------------------+                          +----------v-----------+
     | objectiveai-js    | ---- HTTP ------------> | objectiveai-api       |
     | (TypeScript SDK)  |                          | (Axum REST API)      |
     +-------------------+                          |                      |
                                                    |  Uses:               |
     +-------------------+                          |  objectiveai-rs      |
     | objectiveai-web   | ---- HTTP ------------> |  (core crate)        |
     | (Next.js app)     |                          |                      |
     +-------------------+                          +----------+-----------+
                                                               |
     +---------------------------+                             | HTTP
     | objectiveai-rs-wasm-js    |                  +----------v-----------+
     | (WASM bindings)           |                  |    OpenRouter         |
     | Client-side               |                  |  (LLM Provider)      |
     | validation/compile        |                  +----------------------+
     +---------------------------+

     +------------------------------+
     | objectiveai-function-        |
     | agent-js                     |
     | (Claude Agent for            |
     |  autonomous Function         |
     |  invention & publishing)     |
     +------------------------------+
```

**Data Flow for Function Execution:**
1. Client sends input to API with Function + Profile references
2. API fetches Function definition from GitHub (`function.json`)
3. API fetches Profile from GitHub (`profile.json`)
4. Function tasks are flattened (`flat_task_profile.rs`) for parallel execution
5. Each Vector Completion task runs multiple LLMs via OpenRouter
6. LLMs vote using logprobs (prefix tree for large response sets)
7. Votes are weighted using Profile weights
8. Task outputs are combined via weighted average
9. Final score(s) returned to client
