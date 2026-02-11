# AI Platform Architecture Proposal (AWS)

## Assumptions
- Existing AWS data platform already includes a governed lakehouse (S3 + Glue/Athena/Snowflake/Databricks equivalent), orchestration, and classical ML workflows.
- Multiple product teams are shipping AI features; platform team provides paved roads, not centralized bottlenecks.
- Regulated/PII-sensitive data exists, so production controls must be strict while sandboxes remain fast.

## 1) Target Architecture (co-existing with Data Platform)

### Design principle
Build an **AI Platform control plane + runtime plane** that reuses core data platform primitives (catalog, storage, IAM, lineage) and adds AI-specific services (model registry, prompt/version registry, eval, guardrails, LLM gateway, vector retrieval, online inference).

### Shared vs separate layers
**Shared with Data Platform**
- Identity, IAM federation, network controls, KMS, secrets management.
- Data lake/lakehouse, metadata catalog, lineage, data quality, governance policies.
- Batch/stream pipelines, observability stack, FinOps tagging/chargeback.

**AI Platform-specific**
- **Model lifecycle layer**: experiment tracking, model/prompt/artifact registry, approval workflows.
- **LLM runtime layer**: LLM gateway, tool/function-calling broker, RAG services, safety filters, prompt templates.
- **AI app framework layer**: SDKs, starter templates, agent orchestration, eval harnesses.
- **Online serving layer**: low-latency endpoints for embeddings, rerankers, classifiers, LLM apps.

### High-level AWS reference mapping
- Data/feature storage: S3 + Glue Catalog + Iceberg/Delta + DynamoDB/Redis for online state.
- Feature + training pipelines: EMR/Spark, Glue, Step Functions, Kafka/Kinesis.
- ML lifecycle: SageMaker pipelines/experiments/model registry (or MLflow managed equivalent).
- LLM abstraction: internal API gateway service routing to Bedrock + external vendors.
- Vector retrieval: managed vector DB (OpenSearch pgvector/Pinecone/Weaviate) behind retrieval API.
- AI app serving: EKS/ECS/Lambda mix; async work queues via SQS.

### Team interaction model
- **Platform team** provides golden paths, SDKs, policy-as-code, shared components.
- **Domain teams** own use-case implementations and SLAs.
- **Central governance/security** defines mandatory controls and approved model/vendor tiers.

## 2) Interoperability & Data Flow

### Core integration flows
1. **Offline to online**: curated datasets -> feature/embedding pipelines -> online stores + vector index.
2. **RAG**: source ingestion -> chunking/enrichment -> embedding -> index -> retrieval API -> LLM runtime.
3. **Agentic workflows**: orchestrator calls internal tools/APIs via typed contracts + policy checks.
4. **Feedback loop**: user interactions/labels -> event stream -> eval datasets -> retraining/re-prompting.

### Abstraction boundaries
- **LLM Gateway API**: single contract for chat/completions/embeddings/tools; provider adapters hide vendor APIs.
- **Retrieval API**: query/filters/rerank contract independent of underlying vector DB.
- **Model Serving API**: unified infer endpoint for classical ML + LLM sidecars.
- **Prompt/Policy Registry API**: versioned prompts, guardrails, and release channels (dev/canary/prod).

### Decoupling strategies
- Contract-first schemas (OpenAPI/AsyncAPI + protobuf for internal low-latency paths).
- Event-driven integration with versioned topics and schema registry.
- Vendor-specific features wrapped in optional capability flags (never leak into business logic).

## 3) Security, Privacy & Governance

### Identity and access
- IAM role-per-service + workload identity (IRSA on EKS), no static keys.
- ABAC/RBAC with environment segregation (sandbox, staging, prod accounts).
- Fine-grained data entitlements using Lake Formation tags + row/column policies.

### Data/privacy controls
- PII classification at ingest; tokenization/redaction services for LLM prompts.
- Default-deny egress; approved vendor endpoints via controlled NAT/proxy.
- Encryption in transit and at rest with KMS CMKs; customer-managed keys for sensitive domains.

### AI governance
- Model risk tiers (low/internal assistive vs high/customer-impacting).
- Mandatory production gates: eval thresholds, bias/safety checks, prompt-injection tests, legal sign-off when needed.
- Full audit trail: who changed prompt/model/tool policy, when deployed, which requests used what version.

### Vendor guardrails
- Vendor allowlist with data handling profiles (no-training retention constraints).
- Policy engine enforces prompt content classes allowed per vendor.
- Automatic fallback to internal/default models if vendor unavailable or policy-blocked.

## 4) Automation & Developer Experience

### Fast-safe SDLC
- Monorepo or federated repos with platform CLI + service templates.
- CI for: unit tests, prompt regression, eval suites, security scanning, policy checks.
- CD with progressive delivery: shadow/canary, automatic rollback on quality/cost/SLO breaches.

### Infra and platform automation
- Terraform modules for standard stacks (RAG service, agent service, model endpoint, eval job).
- GitOps for runtime configuration (prompt versions, guardrail policies, routing rules).
- Self-service portal: create AI project with budget, data scopes, approved models in <30 minutes.

### Experimentation workflow
- Experiment tracking links datasets, model versions, prompts, eval metrics, cost per run.
- Reproducible notebooks/jobs in isolated sandboxes with controlled data products.
- “Promotion by evidence”: experiment artifacts must pass predefined scorecards.

## 5) Observability & Operations

### Multi-layer observability
- **Data quality**: freshness, schema drift, null spikes, embedding distribution shifts.
- **Model quality**: offline + online drift, calibration, business KPI degradation.
- **LLM quality**: hallucination rate proxies, tool-call failure rate, refusal rate, latency percentiles.
- **Safety**: prompt injection detections, toxic output flags, PII leakage incidents.
- **Cost**: tokens/request, cache hit rate, cost per endpoint/tenant/feature.

### Operational model
- SLOs per use case (latency, availability, answer quality proxy).
- Central incident runbooks for AI-specific failures (retrieval outage, vendor regression, policy false positives).
- Continuous eval jobs on production traces with red-team datasets.

## 6) Scalability & Cost Control

### Scale patterns
- Shared multi-tenant control plane; isolated runtime namespaces/accounts for high-criticality workloads.
- Async-first for non-interactive workloads; autoscaling inference pools.
- Tiered model routing: cheap model first, escalate to expensive model conditionally.

### Cost controls
- Mandatory cost tags: team, product, use case, environment.
- Budget alarms + hard quotas for sandbox environments.
- Response/embedding caches, semantic caching, batch inference where acceptable.
- Context/window optimization and retrieval pruning to reduce token spend.

## 7) Build vs Buy Strategy

### Decision rubric
Choose based on: strategic differentiation, switching cost risk, required control, speed-to-value, and operational burden.

### Examples
- **Vector DB**: buy managed first for speed; abstract via Retrieval API to keep migration optional.
- **Orchestration/agents**: build thin orchestration layer + buy/framework underneath; avoid lock-in to one agent runtime.
- **Evaluation tooling**: buy/open-source baseline quickly, build domain-specific evaluators and scorecards in-house.
- **Feature store**: if strong existing feature platform exists, extend it; otherwise buy managed to avoid rebuilding online/offline consistency.

## 8) Enabling External Vendors (without lock-in)

### Standardized integration model
- Provider adapter interface for chat, embeddings, rerank, moderation.
- Capability matrix (context size, tool-calling, JSON mode, regional availability, data retention policy).
- Contract tests run against all adapters to guarantee behavior.

### Clean exit strategy
- Keep prompts/system instructions provider-neutral where possible.
- Store full request/response traces in internal schema for replay on alternate vendors.
- Use routing policies (A/B, failover, jurisdiction constraints) in gateway, not app code.

## 9) Platform Evolution Roadmap

### First 90 days (MVP foundations)
- Stand up LLM gateway with 2–3 approved providers.
- Launch prompt/model registry + minimal eval pipeline + audit logging.
- Deliver RAG reference architecture and reusable service template.
- Implement security baseline: IAM patterns, data redaction proxy, vendor allowlist.
- Add cost dashboards (team/use-case level) and sandbox quotas.

### 12–18 months (scale and hardening)
- Unified AI control plane portal (projects, policies, budgets, model routing).
- Advanced online eval + human feedback loops + automated retraining/re-prompting.
- Mature policy engine for jurisdiction/data-class-aware routing.
- Multi-region resiliency and standardized DR for critical AI workloads.
- Internal marketplace for reusable tools/connectors and certified AI components.

### Decisions to intentionally defer
- Single “forever” vector store choice (keep abstraction first).
- Deep custom agent framework until use cases stabilize.
- Heavy optimization of model serving infra before workload profiles are measured.

### Future-proofing choices
- API contracts and adapters over direct vendor SDK usage.
- Version everything (data, prompts, models, tools, policies).
- Separate control plane from runtime so components can evolve independently.
