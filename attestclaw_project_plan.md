# Project Plan: AttestClaw
**Compliance-First, Extensible Rust Agent Harness (ZeroClaw Fork)**

---

## 1. Executive Summary & Strategic Vision

**AttestClaw** is a compliance-first, single-binary Rust autonomous agent runtime built by extending **`zeroclaw-labs/zeroclaw`**. While maintaining ZeroClaw's sub-20ms startup, <5 MB memory footprint, and native OS sandboxing (macOS Seatbelt, Linux Landlock/Bubblewrap), AttestClaw closes the critical enterprise gaps that prevent standard personal agent harnesses from operating in regulated environments:

1. **Verifiable Cryptographic Auditability:** Replacing ephemeral, turn-scoped runtime receipts with a canonicalized (RFC 8785 JCS), hash-chained audit ledger featuring pre-log DLP redaction and out-of-band Ed25519/KMS signed checkpoints.
2. **Zero-Trust Capability & Memory Governance:** Enforcing per-call capability tokens, MCP/skill provenance checks, and taint-tracked persistent memory (`MEMORY.md`) to prevent indirect prompt injection and confused-deputy escalation.
3. **Deterministic Simulation & Replay:** Enabling offline record-and-replay regression testing for async Tokio agent loops.
4. **Microkernel + Domain Pack Adaptability:** Decoupling the domain-agnostic core runtime from vertical industry logic via declarative, signable **Domain Packs**, **MCP**, and **WebAssembly (Wasm)** plugins—allowing rapid expansion across healthcare, finance, DevOps, and public sector workflows without core code forks.

---

## 2. Core Architectural Principles

### 2.1 Rebase-Safe Workspace Isolation
To pull upstream ZeroClaw security patches and features cleanly without merge friction, upstream crates (`zeroclaw-api`, `zeroclaw-runtime`, `zeroclaw-channels`, `zeroclaw-providers`, `zeroclaw-tools`) remain untouched except for thin middleware/trait wrappers (**target: <150 lines touched across upstream files**). All AttestClaw differentiation lives in dedicated `attestclaw-*` workspace crates.

### 2.2 Inference-Engine Independence
AttestClaw routes model calls strictly through `zeroclaw-api`'s `ModelProvider` trait—supporting local Apple Silicon / Linux endpoints (Ollama, Apple MLX, `llama.cpp`) as well as enterprise cloud APIs (Google Gemini / Vertex AI, AWS Bedrock, Anthropic, OpenRouter) without coupling the runtime to a single inference backend.

### 2.3 Microkernel + Domain Pack Extensibility
Industry-specific rules, workflows, redaction patterns, and tool manifests are never hardcoded into the Rust core:
* **External Systems** -> Connected via standard **Model Context Protocol (MCP)** servers.
* **Custom In-Process Business Logic** -> Executed inside resource-bounded **WebAssembly (`wasmtime`)** sandboxes.
* **Vertical Playbooks, Policies & Schemas** -> Packaged as versioned, signable **Domain Packs** loaded per tenant or deployment.

### 2.4 Commercial IP & Licensing Hygiene
* Retain ZeroClaw's root `LICENSE-MIT` and `LICENSE-APACHE` files and upstream copyright attributions.
* Isolate all `attestclaw-*` crates under clear copyright headers (`Lateos Inc.`) to support dual-licensing (open-core MIT/Apache-2.0 core + commercial enterprise extensions/Domain Packs) and satisfy cloud marketplace IP requirements (AWS Marketplace, Google Cloud Marketplace).

---

## 3. Target Workspace & Plugin Architecture

```text
attestclaw/
├── Cargo.toml                         # Workspace root (upstream + attestclaw-* crates)
├── LICENSE-MIT                        # Preserved upstream license
├── LICENSE-APACHE                     # Preserved upstream license
├── crates/
│   ├── zeroclaw-api/                  # [UPSTREAM] Core traits: ModelProvider, Tool, Memory, Channel, Observer
│   ├── zeroclaw-runtime/              # [UPSTREAM + <150 LOC hooks] Turn loop, SOP engine, OS sandboxing
│   ├── attestclaw-audit-ledger/       # [NEW] Pre-log DLP + RFC 8785 JCS hash chain + Ed25519/KMS checkpoints
│   ├── attestclaw-capability/         # [NEW] Per-call capability tokens + SHA-256/Sigstore MCP & skill checks
│   ├── attestclaw-memory-ledger/      # [NEW] Taint-tracked persistent memory sidecar (user vs. external tool)
│   ├── attestclaw-replay/             # [NEW] Deterministic JSONL trace recorder & CI Tokio replay harness
│   ├── attestclaw-domain-packs/       # [NEW] Signable vertical Domain Pack loader & JSON Schema enforcer
│   └── attestclaw-wasm-host/          # [NEW] Wasmtime plugin host for custom tenant rules & transformers
├── packs/                             # Reference Domain Packs (healthcare-ops, finops-audit, secops-triage)
└── deploy/
    ├── docker/                        # Hardened multi-stage linux/amd64 & linux/arm64 images
    ├── runpod/                        # Runpod Community Pod & Serverless CPU templates
    ├── gcp-marketplace/               # Google Cloud Marketplace K8s/Helm deployer & OCI annotations
    └── aws-marketplace/               # AWS Marketplace ECS/EKS container & S3 Object Lock configs
```

### Runtime Request & Compliance Pipeline

```text
[Ingress Channel / Trigger] (CLI, Slack, Webhook, Cron SOP, A2A/MCP Endpoint)
        │
        ▼
[Tenant & Domain Pack Resolver] ──► Loads signed Domain Pack (SOPs, DLP profile, MCP manifest, Schema)
        │
        ▼
[Core Turn Loop (zeroclaw-runtime)]
   ├──► ModelProvider (Local Ollama/MLX or Cloud Gemini/Bedrock/OpenRouter)
   ├──► Capability & Policy Gate (attestclaw-capability: RBAC, budget cap, token scope, human approval)
   ├──► Execution Layer (Built-in OS-sandboxed Tool | MCP Client | Wasmtime Plugin)
   ├──► Pre-Log DLP Redactor (attestclaw-audit-ledger: masks PHI/PII/secrets before persistence)
   ├──► Taint-Tracked Memory Writer (attestclaw-memory-ledger: tags provenance on MEMORY.md writes)
   └──► Tamper-Evident Sink (Hash-chained local log + Ed25519/KMS WORM checkpoint + OTel/SIEM export)
```

---

## 4. Phased Implementation Roadmap

### Phase 1: Repository Initialization, Recon & Toolchain Baseline (Week 1)
* **Objectives:** Establish a clean, rebase-friendly fork on macOS (`aarch64-apple-darwin`) and map exact upstream trait seams.
* **Key Tasks:**
  * Clone `zeroclaw-labs/zeroclaw` into a private `attestclaw` repo (`upstream` -> `zeroclaw-labs/zeroclaw`, `origin` -> private repo).
  * Verify `cargo check --workspace` and baseline test execution on Apple Silicon macOS.
  * Audit exact trait definitions and hook points in `zeroclaw-api` / `zeroclaw-runtime` for `Tool`, `Memory`, `AuditLogger`, and `ModelProvider`.
* **Exit Criteria:** Baseline workspace compiles cleanly; architectural hook map approved with <150 lines of upstream changes.

### Phase 2: Tamper-Evident Compliance Ledger & Pre-Log DLP (Weeks 2–3)
* **Objectives:** Build an auditor-verifiable, tamper-evident log pipeline aligned with **EU AI Act Art. 12**, **HIPAA**, and **SOC 2**.
* **Key Tasks (`attestclaw-audit-ledger`):**
  * **RFC 8785 JCS Canonical Envelope:** Hash every field (`schema_version`, `seq`, `timestamp_utc`, `principal_id`, `agent_alias`, `tenant_id`, `turn_id`, `tool_name`, `policy_decision`, `policy_or_prompt_hash`, `pre_redaction_digest`, `prev_entry_hash`, `entry_hash`) so no metadata sits outside integrity protection.
  * **Full Decision Coverage:** Record `allow`, `deny`, `require_approval`, and `redacted` outcomes (ensuring blocked tool calls and policy denials are logged identically to executions).
  * **Pre-Log DLP & Secret Redaction:** Strip API keys, JWTs, private keys, DB connection strings, and configurable PII/PHI patterns *before* writing to disk or shipping to OpenTelemetry/SIEM.
  * **Out-of-Band Signed Checkpoints:** Sign `(seq, entry_hash, checkpoint_utc)` every $N$ entries (or flush interval) using Ed25519, AWS KMS, or Google Cloud KMS, persisting checkpoints to an external/WORM store (AWS S3 Object Lock, GCS Bucket Lock, or SIEM) to detect log truncation or chain recomputation.
  * **Hardened Storage & Verification CLI:** Enforce `0700` directory and `0600` file permissions on Unix/macOS; ship `attestclaw audit verify` CLI command for offline third-party audit verification.
* **Exit Criteria:** `attestclaw audit verify` validates intact chains and detects single-byte edits, deleted records, reordered entries, or truncated tails.

### Phase 3: Zero-Trust Capability Governance & Taint-Tracked Memory (Weeks 4–5)
* **Objectives:** Prevent prompt-injection persistence and unauthorized tool escalation.
* **Key Tasks (`attestclaw-capability` & `attestclaw-memory-ledger`):**
  * **Per-Call Capability Tokens:** Issue short-lived, task-scoped tokens (HMAC/Biscuit) binding allowed tools, path/network scopes, and budget ceilings to each turn.
  * **Supply-Chain Provenance Gate:** Verify SHA-256 digests and cryptographic signatures of `SKILL.md` playbooks and MCP server manifests before loading.
  * **Taint-Tracked `MEMORY.md`:** Maintain an append-only, hash-chained provenance sidecar classifying every memory entry (`user_direct`, `trusted_skill`, `external_untrusted_tool`). Enforce policy rules blocking tainted memories from triggering privileged tools or modifying system instructions without explicit human approval.
* **Exit Criteria:** Automated indirect prompt-injection test suite confirms untrusted tool outputs written to memory cannot escalate privileges in subsequent sessions.

### Phase 4: Deterministic Record-and-Replay Testing (Week 6)
* **Objectives:** Eliminate non-determinism in CI/CD and compliance regression verification.
* **Key Tasks (`attestclaw-replay`):**
  * Capture LLM requests/responses, tool inputs/outputs, deterministic clock ticks, and memory mutations into versioned JSONL traces.
  * Build `ReplayProvider` and `ReplayToolRunner` to execute full async Tokio agent trajectories deterministically offline.
  * Provide `attestclaw replay <trace.jsonl>` CLI command to test policy updates or DLP rule changes against historical production/staging traces.
* **Exit Criteria:** Full regression suite runs offline in CI in seconds with 100% deterministic output.

### Phase 5: Future-Proof Extensibility Layer — Domain Packs, Wasm & Protocol Bridges (Weeks 7–8)
* **Objectives:** Enable rapid adaptation to new industries, tenants, and protocols without modifying core Rust crates.
* **Key Tasks (`attestclaw-domain-packs` & `attestclaw-wasm-host`):**
  * **Signable Domain Pack Format (`pack.toml` / `pack.json`):** Bundle:
    1. Domain `SKILL.md` playbooks and cron/event SOPs
    2. Industry DLP redaction profiles & human-in-the-loop approval thresholds (e.g., HIPAA PHI vs. PCI-DSS / FinOps)
    3. Pinned MCP server allowlists
    4. Enforced JSON Schema output contracts
  * **Sandboxed Wasm Extension Host (`wasmtime`):** Allow custom tenant validation rules, data normalizers, and compliance checks to run in-process with strict CPU fuel and memory limits.
  * **Standard Protocol Bridges (MCP + A2A):** Expose AttestClaw both as an **MCP client** (connecting to enterprise systems) and as a **compliance-logged MCP/A2A server/proxy** so external orchestrators can delegate tasks through AttestClaw's audit and DLP layer.
  * **Pluggable Storage Backends:** Support SQLite + local `MEMORY.md` for single-node/edge deployments alongside row-isolated PostgreSQL (`pgvector`) for multi-tenant cloud deployments.
* **Exit Criteria:** Demonstrate switching between two distinct vertical packs (e.g., Healthcare Interface Operations vs. Cloud Compliance Auditing) purely via signed configuration packs with zero Rust recompilation.

---

## 5. Multi-Channel Distribution & Ecosystem Promotion (Weeks 9–12)

### 5.1 Google Ecosystem (Google Cloud, Workspace & Gemini Enterprise)
* **Technical Integration:**
  * **Google Cloud Marketplace (Container / GKE App):** Package hardened `linux/amd64` container images with OCI marketplace annotations, Helm/Kubernetes `Application` manifests, and Google Artifact Registry deployment.
  * **Google Workspace & Cloud MCP Integration:** Ship official Domain Packs configured for Google Workspace and Google Cloud MCP servers/CLIs using dedicated agent OAuth clients and IAM service accounts (honoring VPC Service Controls and regional data residency).
  * **Google Cloud Agent Gateway & A2A Interop:** Expose A2A/MCP endpoints and OpenTelemetry exporters so enterprises running Google Cloud Agent Gateway or Model Armor can pair gateway-level screening with AttestClaw's local tamper-evident audit ledger and pre-log DLP.
* **Go-To-Market & Promotion:**
  * Target regulated BYO-VPC buyers (healthcare, financial services, public sector) needing EU AI Act Art. 12 / HIPAA audit trails inside their own GCP projects.
  * Publish a reference architecture + Terraform/GKE quickstart demonstrating Gemini models + Google Workspace MCP + AttestClaw running end-to-end inside a locked-down VPC.

### 5.2 Runpod (Compute Creators & Rapid Developer Adoption)
* **Technical Packaging:**
  * Publish immutable, version-pinned `linux/amd64` Docker images (`v0.1.0`, never `:latest`) to Docker Hub / GHCR.
  * Launch a **Public Community Pod Template** with persistent network volume mounts (`/workspace/memory`, `/workspace/audit`, `/workspace/packs`) and Runpod secret placeholders (`{{ RUNPOD_SECRET_... }}`).
  * Publish a **Runpod Hub Serverless CPU** template for event-driven webhooks and cron compliance workflows that do not require GPU overhead.
* **Go-To-Market & Promotion:**
  * Enroll in the **Runpod Creator Program**, publish technical setup guides and short video demos showcasing a sub-5 MB compliance-logged Rust agent on Runpod, and qualify for **Verified Template** placement.

### 5.3 AWS Marketplace, MCP Registries & Developer Channels
* **AWS Marketplace (Container Product):**
  * List AttestClaw as a hardened Container product (with BYOL / commercial enterprise Domain Pack tiers), leveraging native **AWS S3 Object Lock (WORM)** checkpointing and **AWS KMS** signing support.
* **MCP Directories (Smithery, Glama, Awesome-MCP):**
  * List AttestClaw's **Compliance MCP Proxy/Gateway mode** so developers using Claude Code, OpenCode, or Cursor can wrap existing MCP servers with DLP redaction and hash-chained audit logs in one step.
* **macOS & Open-Source Developer Launch:**
  * Distribute signed/notarized Apple Silicon (`aarch64-apple-darwin`) binaries via Homebrew and GitHub Releases configured with macOS Seatbelt sandboxing and local Ollama/MLX models.
  * Host an interactive sandbox on **Hugging Face Spaces (Docker SDK)** allowing security engineers to test simulated prompt injections and run `attestclaw audit verify` live in the browser.
  * Execute coordinated technical launches on **Hacker News (`Show HN`)** and **LinkedIn** featuring benchmark comparisons between ephemeral runtime receipts and AttestClaw's RFC 8785 + Ed25519 checkpointed ledger.

---

## 6. Success Metrics & Readiness Gates

| Dimension | Target Metric |
| :--- | :--- |
| **Upstream Maintainability** | <150 lines modified in upstream `zeroclaw-*` crates; clean rebase against upstream `main` in <30 minutes |
| **Runtime Footprint** | <15 MB single static binary; <25 ms cold start; <1 ms median overhead per DLP + hash-chain audit write |
| **Audit Integrity** | 100% of allowed and denied tool/memory events canonicalized (RFC 8785), DLP-redacted pre-write, and verifiable offline via CLI |
| **Extensibility** | Zero core Rust changes required to onboard a new industry vertical via signed Domain Packs + MCP servers |
| **Ecosystem Reach** | Live artifacts across macOS (`brew`/GitHub), Runpod Hub, MCP registries, Google Cloud Marketplace, and AWS Marketplace |