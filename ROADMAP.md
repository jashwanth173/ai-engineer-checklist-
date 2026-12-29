# AI Engineer Roadmap 2027

## Phase 1: Python foundations

### Core

- [x] Data types
- [x] Operators, conditions and loops
- [x] Strings
- [x] Lists and tuples
- [x] Sets and dicts
- [x] Comprehensions
- [x] Functions, `*args` and `**kwargs`
- [x] Lambdas and scope

### OOP

- [ ] Classes, objects and constructors
- [ ] Inheritance
- [ ] Polymorphism
- [ ] Encapsulation and abstraction
- [ ] Composition
- [ ] Dunder methods
- [ ] Dataclasses

### Intermediate

- [ ] Iterators and generators
- [ ] Decorators
- [ ] Context managers
- [ ] Exception handling
- [ ] File and JSON handling

### Production Python

- [ ] Type hints
- [ ] Modules and packages
- [ ] Logging
- [ ] Environment variables
- [ ] Project structure
- [ ] Linting
- [ ] pytest
- [ ] Debugging

### uv

- [ ] Virtual environments
- [ ] Dependencies
- [ ] pyproject.toml
- [ ] Lock files

### Async

- [ ] Event loop
- [ ] Coroutines and tasks
- [ ] asyncio.gather
- [ ] Timeouts and cancellation
- [ ] Retries
- [ ] Concurrency limits

### Pydantic

- [ ] Models
- [ ] Field and custom validators
- [ ] Nested models
- [ ] Serialisation
- [ ] Settings

### Additional

- [ ] Git and GitHub (start on day one)
- [ ] Data structures and algorithms

### Project

- [ ] Build a typed CLI tool that calls several APIs concurrently

## Phase 2: Backend and deployment

### HTTPS and REST

- [ ] Request and response cycle
- [ ] TLS basics
- [ ] Methods, status codes and headers
- [ ] Pagination
- [ ] API keys and JWT
- [ ] CORS

### FastAPI

- [ ] Routes and parameters
- [ ] Validation
- [ ] Dependency injection
- [ ] Middleware
- [ ] Error handling
- [ ] Background tasks
- [ ] Streaming
- [ ] API docs

### SQL and PostgreSQL

- [ ] CRUD
- [ ] Joins
- [ ] Aggregation
- [ ] Subqueries and CTEs
- [ ] Window functions
- [ ] Schema design and normalisation
- [ ] Indexes
- [ ] Transactions

### Linux

- [ ] Shell commands
- [ ] Permissions
- [ ] Processes
- [ ] Networking
- [ ] SSH

### Docker

- [ ] Images and containers
- [ ] Dockerfile
- [ ] Volumes
- [ ] Networks
- [ ] Compose

### Additional

- [ ] SQLAlchemy
- [ ] Alembic
- [ ] Redis
- [ ] Task queues
- [ ] Webhooks
- [ ] WebSockets
- [ ] OAuth
- [ ] CI/CD
- [ ] Cloud deployment

### Project

- [ ] Build a FastAPI service with Postgres, running in Docker

## Phase 3: LLMs

### Internals

- [ ] Transformers
- [ ] Self-attention and multi-head attention
- [ ] Positional encoding
- [ ] Embeddings
- [ ] Training vs inference

### Tokens and generation

- [ ] Tokenization and BPE
- [ ] Context window
- [ ] Temperature and top-p
- [ ] Max tokens
- [ ] Hallucination

### Frontier model APIs

- [ ] System prompts
- [ ] Structured outputs
- [ ] Tool calling
- [ ] Streaming
- [ ] Rate limits

### Cost

- [ ] Token economics
- [ ] Prompt caching
- [ ] Latency
- [ ] Model selection
- [ ] Batch processing

### Context engineering

- [ ] Prompt design
- [ ] Few-shot examples
- [ ] History trimming
- [ ] Summarisation

### Decision APIs

- [ ] Classification
- [ ] Routing
- [ ] Fixed-answer questions

### Additional

- [ ] Multimodal inputs
- [ ] Open-weight models
- [ ] Ollama
- [ ] vLLM

### Project

- [ ] Build the email automation with categorisation and draft replies

## Phase 4: Search and RAG

### Embeddings and pgvector

- [ ] Embedding models
- [ ] Cosine similarity and dot product
- [ ] HNSW and IVFFlat indexes
- [ ] Metadata filtering

### Chunking

- [ ] Parsing and cleaning
- [ ] Fixed and recursive chunking
- [ ] Semantic and structure-based chunking
- [ ] Overlap

### Search

- [ ] TF-IDF
- [ ] BM25
- [ ] Vector search
- [ ] Hybrid search
- [ ] Reciprocal rank fusion

### Advanced RAG

- [ ] Reranking
- [ ] Query rewriting
- [ ] Multi-query retrieval
- [ ] Parent-child retrieval
- [ ] Citations
- [ ] Access control

### RAG evaluation

- [ ] recall@k
- [ ] Precision
- [ ] Faithfulness
- [ ] Relevance

### Additional

- [ ] Agentic RAG
- [ ] GraphRAG
- [ ] Semantic caching

### Project

- [ ] Build and deploy a Q&A app over your own documents

## Internship checkpoint

- [ ] 2-3 projects on GitHub with clear READMEs
- [ ] At least one deployed app
- [ ] One-page resume
- [ ] Interview practice: Python, SQL, REST APIs, DSA
- [ ] Start applying

## Phase 5: Agents and MCP

### Agents

- [ ] Agent loop
- [ ] Tools
- [ ] Planning and ReAct
- [ ] Workflows vs agents
- [ ] Multi-agent systems

### MCP

- [ ] Clients and servers
- [ ] Tools, resources and prompts
- [ ] Transports
- [ ] Authentication

### Stateful architecture

- [ ] State and sessions
- [ ] Persistence
- [ ] Checkpoints
- [ ] Resuming after failure

### LangGraph

- [ ] Nodes, edges and state
- [ ] Branching and loops
- [ ] Subgraphs

### Memory

- [ ] Short-term
- [ ] Long-term
- [ ] Semantic
- [ ] Episodic

### Human in the loop

- [ ] Interrupts
- [ ] Approvals
- [ ] Corrections

### Official SDKs

- [ ] OpenAI Agents SDK
- [ ] Claude Agent SDK
- [ ] Google ADK

### Additional

- [ ] Speech-to-text
- [ ] Text-to-speech
- [ ] Turn-taking

### Project

- [ ] Build the voice agent for calling leads, starting text-only

## Phase 6: Production readiness

### Automated evals

- [ ] Test datasets
- [ ] Rule-based checks
- [ ] LLM-as-judge
- [ ] Regression tests

### Observability

- [ ] Tracing
- [ ] Logs and metrics
- [ ] Latency
- [ ] Token and cost tracking

### Guardrails and security

- [ ] Prompt injection
- [ ] Input and output checks
- [ ] Personal data
- [ ] Secrets
- [ ] Tool permissions
- [ ] Sandboxing

### Fallback APIs

- [ ] Retries and backoff
- [ ] Timeouts
- [ ] Model fallback
- [ ] Circuit breakers

### Additional

- [ ] Load testing
- [ ] Rate limiting
- [ ] User feedback

### Project

- [ ] Add evals, tracing, guardrails and fallbacks to your projects

## Phase 7: Fine-tuning

### Basics

- [ ] NumPy
- [ ] PyTorch
- [ ] Training loops and loss
- [ ] Overfitting
- [ ] Linear algebra and probability

### Strict-domain data

- [ ] Collection
- [ ] Cleaning
- [ ] Labelling
- [ ] Instruction format
- [ ] Data splits

### Methods

- [ ] Transfer learning
- [ ] LoRA
- [ ] QLoRA
- [ ] Quantisation

### Tools

- [ ] Hugging Face Transformers
- [ ] PEFT
- [ ] TRL

### Testing and release

- [ ] Base model comparison
- [ ] Out-of-domain refusal
- [ ] Model serving

### Additional

- [ ] Preference tuning (DPO)

### Project

- [ ] Fine-tune and evaluate a model for one strict domain
