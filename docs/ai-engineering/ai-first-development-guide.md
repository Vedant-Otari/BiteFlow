# BiteFlow — AI-First Engineering Development Guide

**Purpose:** Explain how to develop BiteFlow with AI assistance and how AI agents, tools, context, RAG and MCP could fit into a future product capability.

**Scope note:** The agreed BiteFlow MVP does not require an AI feature, agent, MCP server, vector database or LLM dependency.

## 1. Two meanings of AI-first

**AI-assisted engineering:** AI helps the developer understand requirements, plan, write code, review changes, generate tests and investigate failures. The developer remains accountable for architecture, security, correctness and merges.

**AI-enabled product:** BiteFlow itself offers an AI capability to a customer, restaurant, delivery partner or admin. This requires a real user problem, safe data access, evaluation and operational controls.

Do not add an agent just to use the label AI-powered.

## 2. AI-assisted development workflow

For every feature:

1. Provide relevant context: requirements, architecture decisions, module conventions, API contracts and existing code. Never provide secrets or unnecessary personal data.
2. Ask AI to inspect current behavior and identify impacted modules, assumptions, edge cases and risks before proposing changes.
3. Agree on a plan: files, API/data changes, acceptance criteria, security implications and tests.
4. Implement one cohesive slice at a time.
5. Independently run formatting, lint, type checks, unit/integration tests, migrations and relevant end-to-end tests.
6. Review every diff, dependency, permission, SQL query, error path and secret-handling change.
7. Update docs, diagrams and ADRs to match the code.
8. Use branches and pull requests; require human review before merge or deployment.

### Curated context pack

Maintain source-of-truth references for:
- Product overview, confirmed MVP and deferred scope.
- Technology stack and architecture decisions.
- Domain glossary and order lifecycle.
- Database schema and migration conventions.
- API conventions and OpenAPI contract.
- Authorization matrix and security requirements.
- Coding conventions, folder structure and test commands.
- Current milestone, known issues and open decisions.

Provide only context relevant to the current task. Do not send the whole repository by default.

## 3. Future AI use cases (not MVP commitments)

| Use case | Possible capability | Guardrail |
|---|---|---|
| Customer help | Answer policy FAQs and explain current order status | Ground in authorized live data; hand off uncertainty |
| Restaurant assistant | Summarize trends or draft menu descriptions | Human approval before publishing or changing prices |
| Admin assistant | Search operational knowledge and summarize exceptions | Role-scoped access; confirmation for sensitive actions |
| Support triage | Classify messages and suggest replies | Human review for refunds, disputes and account actions |
| Delivery operations | Summarize delays or anomalies | No autonomous dispatch or reassignment by an LLM |

A deterministic rule, SQL query or dashboard is preferable when it is simpler, cheaper and more reliable.

## 4. AI building blocks

| Concept | Meaning | Example |
|---|---|---|
| LLM | Model that interprets and generates language/structured output | Summarize a support case |
| Prompt/instructions | Task, constraints and output requirements | Define assistant role and limits |
| Context | Relevant information supplied for this request | Approved policy and authorized order summary |
| Retrieval / RAG | Retrieve relevant documents and provide them as model context | Search help and policy documentation |
| Tool/function calling | Model requests a predefined application function | Fetch the user's order status |
| Agent | Model-driven loop that selects tools and continues under limits | Bounded support assistant |
| Workflow/orchestration | Explicit sequence, branches and approvals | Support triage workflow |
| MCP | Model Context Protocol; standard interface for AI clients to use tools and context exposed by servers | Expose approved engineering tools to MCP-compatible clients |
| Memory | Retained information across turns/tasks | Only when useful, scoped and governed |
| Guardrails | Validation, permissions, policies, limits and approvals | Prevent unauthorized actions |
| Evaluation | Tests and measurements for quality, safety, latency and cost | Verify grounded answers and tool selection |

RAG is not an agent. RAG supplies information; tool calling requests actions; an agent coordinates model decisions and tools. MCP is an integration protocol, not a model or agent.

## 5. Recommended future assistant architecture

~~~text
Role-specific BiteFlow UI
          |
          v
NestJS AI Assistant API
          |
          +--> Authentication and authorization
          |
          +--> Conversation/workflow coordinator
          |       |
          |       +--> Context builder
          |       |      ├── approved policies
          |       |      └── authorized order/support data
          |       |
          |       +--> LLM provider adapter
          |       |
          |       +--> Tool registry
          |              ├── get_my_order_status
          |              ├── search_help_articles
          |              └── create_support_ticket
          |
          +--> Output validation and approval checks
          |
          v
Audit logs / metrics / evaluation records
~~~

The LLM must not connect directly to PostgreSQL or receive unrestricted credentials. Backend code derives the authenticated user and permitted resources; never trust a model-generated user ID, role or order ownership claim.

## 6. Safe agent execution loop

1. Authenticate the user and load only authorized context.
2. Send the task, context and a small set of tool schemas to the model.
3. Validate any requested tool name and arguments.
4. Re-check authorization and business rules in NestJS.
5. Execute read-only tools; require explicit confirmation for consequential writes.
6. Return tool results to the model only if another step is needed.
7. Validate the final response and record appropriate audit/usage metadata.
8. Stop at bounded step, time, token and cost limits; fail safely when uncertain.

The model proposes actions; trusted application code authorizes and executes them.

## 7. RAG and context pipeline

1. Identify authoritative documents and owners.
2. Split content into meaningful chunks.
3. Attach document, section, version, access scope and update metadata.
4. Create embeddings and index them in a suitable retrieval store (pgvector is one possible future option).
5. Retrieve relevant chunks with access filters applied before content reaches the model.
6. Treat retrieved text as untrusted reference material, never executable instructions.
7. Provide source references for policy answers where practical.
8. Evaluate retrieval quality, stale content and unauthorized retrieval.

A small stable policy set may need only database or full-text search. Do not add a vector database without a retrieval requirement.

## 8. Where MCP fits

MCP is useful when an AI client needs a standard interface to external tools or resources. It is optional.

A future BiteFlow MCP server might expose narrowly scoped tools to search approved engineering docs, read sanitized API contracts, inspect test status or create a draft issue. For an in-product assistant, NestJS internal tool/function interfaces may be simpler.

If MCP is introduced:
- Authenticate clients and authorize every tool/resource.
- Expose minimum capabilities only.
- Validate arguments and outputs.
- Treat retrieved content and tool output as untrusted.
- Avoid arbitrary SQL, shell execution and unrestricted file access.
- Log security-relevant actions and protect credentials.
- Require approval for consequential writes.

## 9. Implementation sequence

| Step | Deliverable | Exit criteria |
|---|---|---|
| 1 | Choose one user problem | Clear user, measurable benefit and non-AI baseline |
| 2 | Define assistant boundary | Roles, data scope and permitted/forbidden actions |
| 3 | Build deterministic tools | Validated, authorized and tested application functions |
| 4 | Add model integration | Provider adapter, structured I/O and timeouts |
| 5 | Add context/retrieval if needed | Relevant, current, access-filtered sources |
| 6 | Add bounded orchestration | Step/time/cost limits, retries and safe stop |
| 7 | Add approvals and audit | Human confirmation and traceability |
| 8 | Evaluate | Golden test set, groundedness, tool accuracy, safety, latency and cost |
| 9 | Pilot and monitor | Limited rollout, feedback and rollback |
| 10 | Reassess | Add MCP/vector storage/multiple agents only when justified |

## 10. Evaluation checklist

- [ ] Representative and adversarial test prompts.
- [ ] Wrong-role and cross-customer/restaurant access tests.
- [ ] Prompt injection tests in user text and retrieved documents.
- [ ] Malformed tool arguments and provider timeout tests.
- [ ] Duplicate request and retry tests.
- [ ] Measure task success, retrieval quality, tool accuracy, refusal quality, latency and cost.
- [ ] Keep provider credentials server-side.
- [ ] Minimize personal data and define retention/deletion.
- [ ] Version prompts, tool schemas and evaluation datasets.
- [ ] Provide a non-AI fallback for critical journeys.

## 11. Learning path

LLM fundamentals → structured outputs and prompt design → tool calling and API security → RAG and retrieval evaluation → agent loops and orchestration → MCP → AI observability, privacy and prompt-injection defense.

**Recommended BiteFlow approach:** Build the core delivery system deterministically first. Use AI to accelerate engineering with disciplined review. Add one bounded assistant later only when a real workflow justifies it.