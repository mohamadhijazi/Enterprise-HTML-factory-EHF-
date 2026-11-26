Enterprise HTML Factory (EHF)
> Unifying business interactions with vibe coding — enabling innovation in a security-first intranet architecture.
> 
Enterprise HTML Factory (EHF) is a multi-tenant, self-hosted enterprise intranet platform that empowers business users and developers to rapidly generate, govern, and deploy interactive, zero-dependency HTML/CSS/JS micro-applications ("vibe coding") backed by a hardened .NET Core application tier, database-per-workspace isolation, automated DLP & browser verification, and an enterprise semantic knowledge graph.
1. Core Vision & Capabilities
 * Chat & Optional Voice-Driven Vibe Coding: Users build functional intranet micro-apps, forms, dashboards, and workflows through interactive chat and optional voice commands, automatically grounded in built-in security standards, data taxonomies, and enterprise APIs.
 * Global & Local Skills Alignment: Teams can define local (workspace/user-level) skills to tailor code generation to domain conventions, provided they inherit from and strictly align with global platform skills (security baselines, CSP rules, zero-dependency front-end rules, and DLP/RLAM guardrails).
 * Granular Administrative Control: Administrators control Microsoft Presidio DLP per-workspace and per-AI-connector, cap prompt history retention/size, manage workspace domains, VIPs, and SSL/TLS certificates, govern user access (RBAC & RLAM), and explicitly authorize cross-workspace database access.
 * True Workspace Isolation with Controlled Bridges: Each workspace runs in its own dedicated MySQL database (content, configuration, and files) with its own Virtual IP (VIP) and domain—while allowing admins to enable tightly scoped, audited cross-workspace DB queries when business processes require them.
 * Unified Business Interaction Hub: Bridges chat/voice vibe coding, Model Context Protocol (MCP) servers/clients, bidirectional SMTP email workflows, enterprise search, and automated Office document generation (PPTX, XLSX, DOCX, PDF).
2. System Architecture & Building Blocks
                        ┌───────────────────────────────────────────────┐
                        │      Enterprise Ingress & Load Balancers      │
                        │  (VIP, Custom Domains & Per-Workspace SSL/TLS)│
                        └───────────────────────┬───────────────────────┘
                                                │
                        ┌───────────────────────▼───────────────────────┐
                        │         Front-End Web Tier (Load Balanced)    │
                        │   Zero-Dependency HTML/CSS/JS App Runtime     │
                        │      • Chat & Optional Voice Command UI       │
                        └───────────────────────┬───────────────────────┘
                                                │
        ┌───────────────────────────────────────┼───────────────────────────────────────┐
        │                                       │                                       │
┌───────▼────────┐                    ┌─────────▼─────────┐                   ┌─────────▼─────────┐
│  Identity/SSO  │                    │ .NET Core App Tier│                   │   MCP Hub & AI    │
│ • Microsoft    │◄──────────────────►│  (Load Balanced)  │◄─────────────────►│ • MCP Server/Cli  │
│   Entra/AzureAD│                    │ • OData v4 API    │                   │ • OpenAI / Claude │
│ • Google       │                    │ • GraphQL Gateway │                   │ • Gemini / Local  │
│ • Oracle IAM   │                    │ • SMTP In/Out     │                   │ • Global+Local    │
└────────────────┘                    │ • Doc Gen Engine  │                   │   Skills Engine   │
                                      │ • Cross-DB Policy │                   │ • Prompt/Thinking │
                                      └─────────┬─────────┘                   └─────────┬─────────┘
                                                │                                       │
        ┌───────────────────┬───────────────────┼───────────────────┬───────────────────┤
        │                   │                   │                   │                   │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  OpenBao /     │  │   Presidio     │  │   Playwright   │  │   OpenSearch   │  │  CronJob /     │
│  Open Vaults   │  │  DLP Engine    │  │  QA & Visual   │  │ • Full-Text    │  │  Scheduler     │
│ • Secrets/KMS  │  │ • Global / WS  │  │   Verifier     │  │ • Knowledge    │  │ • History Trim │
│ • Per-WS TLS   │  │ • Per-AI-Conn  │  │ • DOM/API DLP  │  │   Graph/Vector │  │ • Cert/Audit   │
└────────────────┘  └────────────────┘  └────────────────┘  └────────────────┘  └────────────────┘
                                                │
                                      ┌─────────▼─────────┐
                                      │  MySQL Clustered  │
                                      │  (DB-per-Tenant)  │
                                      │ • Workspace DB 1  │
                                      │ • Workspace DB N  │
                                      │ • Global Control  │
                                      └───────────────────┘

Core Technology Stack
| Layer | Technology / Component | Role in Platform |
|---|---|---|
| Application Core | .NET Core (ASP.NET Core) | High-throughput, load-balanced API services, workspace/VIP/SSL routing, RBAC/RLAM enforcement, cross-DB policy checks, and orchestration. |
| API Gateways | OData v4 & GraphQL | Standardized enterprise querying ($filter, $select, $expand) for tabular data alongside flexible graph traversal for UI components. |
| Data Persistence | MySQL (Clustered) | High-availability database cluster implementing a single dedicated database per workspace (content, configuration, and files) plus a global control-plane DB. |
| Search & Semantics | OpenSearch | Enterprise full-text search, vector embeddings, Data Attribute Taxonomy, Knowledge Graph, and Semantic Layer indexing. |
| Secrets & Crypto | OpenBao (Open Vaults) | Dynamic database credential rotation, per-workspace encryption keys, AI provider keys, and automated SSL/TLS certificate issuance/renewal. |
| DLP & Privacy | Microsoft Presidio | Configurable per-workspace and per-AI-connector PII/secret detection, redaction, and policy enforcement across prompts, DOM outputs, APIs, emails, and files. |
| Automated QA | Playwright | Headless browser verification of generated HTML apps (functional E2E checks, CSP/sandbox rules, network payload DLP scanning). |
| Background Jobs | CronJob Scheduler | Scheduled execution for prompt-history compaction/pruning, search indexing, email polling, SSL certificate rotation, and audit retention. |
| Containerization | Docker & Orchestration | Immutable service packaging, isolated sandbox runners, and horizontal scaling across stateless front-end and app nodes. |
3. Administrative Capabilities & Governance Controls
The Global Admin Control Plane (and scoped Workspace Admin views) provides granular operational control without sacrificing workspace isolation:
3.1 Granular Presidio DLP Configuration (Global, Workspace & AI Connector Level)
 * Three-Scope Policy Hierarchy: Administrators can toggle and tune Microsoft Presidio at three levels:
   * Global Default: Baseline entity detection, confidence thresholds, and redaction/block actions across the intranet.
   * Per-Workspace Override: Enable, tighten, or apply custom recognizers/taxonomies for specific workspaces (e.g., stricter rules on HR or Finance workspaces vs. non-sensitive sandbox workspaces).
   * Per-AI-Connector Policy: Enforce Presidio per AI provider/endpoint—for example, requiring strict redaction before sending prompts to external cloud APIs (OpenAI, Claude, Gemini) while allowing relaxed or audit-only mode on an approved on-premises local SLM connector.
 * Action Modes: Configure per-scope behavior (Block, Redact/Anonymize, Mask, or Audit-Only Alert) with full Presidio entity logs.
3.2 Controlling Prompt History Size & Retention
 * Session & Workspace Limits: Administrators define maximum prompt/message history size per chat session (by token count, character budget, or turn count), maximum stored conversation history per user/workspace, and retention TTLs.
 * Context Compaction & Pruning: When history exceeds configured limits, the platform automatically trims older turns, archives or summarizes context according to workspace policy, and runs scheduled CronJob cleanup to keep MySQL prompt stores lean and prevent unbounded token costs.
3.3 Controlling Workspace Domains, VIPs & SSL/TLS
 * Domain & VIP Binding: Assign or update custom intranet hostnames and dedicated Virtual IPs (VIPs) per workspace, generating load-balancer routing rules automatically.
 * SSL / TLS Certificate Management: Manage per-workspace and wildcard TLS certificates via OpenBao / internal PKI—supporting automated issuance, renewal alerts, cipher/TLS version enforcement (e.g., TLS 1.2/1.3), and immediate certificate rotation.
3.4 Controlling & Managing User Access (RBAC & RLAM)
 * Identity & Membership Lifecycle: Provision, suspend, or revoke users and groups synced from Microsoft Entra ID (Azure AD), Google, or Oracle IAM, or managed locally per workspace.
 * Role & Row-Level Access Control: Assign roles (Global Admin, Workspace Admin, App Builder, Reviewer, End User) and configure Row-Level Access Management (RLAM) rules (such as department, region, cost-center, or data-classification predicates) so users only see permitted rows in OData, GraphQL, search, and generated apps.
3.5 Controlled Cross-Workspace Database Access
 * Default Isolation: By default, each workspace's .NET Core runtime connects strictly to its own dedicated MySQL database—zero cross-tenant SQL access is allowed.
 * Explicit Admin Enablement: Administrators can explicitly enable and configure cross-workspace database access between approved source and target workspaces:
   * Defined as an explicit Allow-List Policy (Source Workspace → Target Workspace) with read-only or scoped write permissions, approved object/view lists, and RLAM enforcement.
   * Executes through governed .NET Core / semantic/API mediation using OpenBao-brokered credentials and full audit logging—preserving single-DB-per-workspace isolation while supporting cross-functional business apps.
4. User Experience: Chat & Optional Voice Vibe Coding + Skills Alignment
4.1 Building Apps via Chat & Optional Voice Commands
 * Conversational App Creation: Users describe the intranet app, dashboard, form, or workflow they need in chat, iterate on layout or logic in natural language, and preview/test live without leaving the browser.
 * Optional Voice Commands: Users can optionally speak prompts or refinement commands (e.g., "Add a filter by department and export the filtered table to Excel") via browser speech recognition / push-to-talk, with visible text transcription confirmation before execution so users always review and control what is sent.
4.2 Built-In Secure Building Blocks & Standards
Every generated HTML application automatically builds on vetted platform standards rather than ad-hoc external scripts:
 * Zero-Dependency Front-End Standard: Self-contained HTML5, CSS3, and vanilla ES6+ JavaScript aligned with intranet design tokens and strict Content Security Policy (CSP) headers.
 * Governed Data & Service Bindings: Pre-wired patterns for OData v4, GraphQL, the Semantic Layer / Knowledge Graph, MCP tools, SMTP actions, and PPTX / XLSX / DOCX / PDF document generation—respecting the active user's RBAC and RLAM permissions.
4.3 Local Skills Aligned with Global Skills
 * Global Skills (Platform-Enforced Baseline): Mandatory rules maintained by platform/security teams (e.g., input sanitization, CSP compliance, zero unapproved external CDNs, RLAM query patterns, Presidio data-tagging conventions, and small-LLM structural output rules).
 * Local Skills (Workspace / User Custom Skills): Builders can create and share local skills tailored to specific workflows (e.g., "Regional Expense Report Layout", "Service Desk Triage Form", "Executive KPI Deck Export").
 * Mandatory Alignment Validation: Local skills cannot override or weaken global skills. Every local skill is validated against global guardrails (and automatically composes with global skill constraints during prompt assembly) so both frontier models and small LLMs (SLMs) generate compliant code.
5. Semantic Layer, Knowledge Graph & Enterprise Communications
5.1 Data Attribute Taxonomy & Semantic Layer
 * Data Attribute Taxonomy: Centralized classification registry (e.g., Public, Internal, Confidential, PII, Financial) attached to workspace entities, columns, and files.
 * Knowledge Graph & Semantic Layer (OpenSearch): Maps relationships across users, departments, business processes, generated apps, and documents—allowing business users and AI models to query business concepts rather than raw database schemas.
5.2 Bidirectional SMTP Engine
 * Outbound SMTP: Templated transactional notifications, approval digests, scheduled reports, and document attachments routed through enterprise mail relays.
 * Inbound SMTP Parsing: Dedicated workspace inbox listeners that parse incoming emails and attachments, run Presidio DLP scanning (when enabled for the workspace), extract structured metadata, and trigger workspace workflows or create records automatically.
5.3 Reusable Enterprise Services & Document Generation
Built-in, stateless microservices callable from any generated HTML application via REST/GraphQL or MCP:
 * Office & PDF Generation Engine: Programmatic creation of branded PowerPoint (.pptx) decks, Excel (.xlsx) workbooks with formulas/formatting, Word (.docx) reports, and PDF artifacts populated directly from workspace data and Semantic Layer queries.
 * Reusable Platform Utilities: Approval state machines, audit trail loggers, barcode/QR generators, and file conversion pipelines.
6. High Availability & Scaling Topology
 * Front-End Tier: Stateless static/edge nodes behind an L7 Load Balancer (NGINX / HAProxy / Envoy) with VIP/domain routing, per-workspace SSL/TLS termination, and HTTP/2.
 * Application Tier: Horizontally scaled .NET Core container replicas enforcing RBAC/RLAM and cross-workspace DB policies, pulling secrets dynamically from OpenBao.
 * Data & Search Tier:
   * MySQL InnoDB Cluster / Group Replication with read/write splitting and automated failover, isolating each tenant into its own logical database.
   * OpenSearch Multi-Node Cluster with dedicated master, data, and ingest nodes.
   * OpenBao HA Cluster with auto-unseal, per-workspace TLS/secret isolation, and dynamic credentials.
7. Repository Structure
enterprise-html-factory/
├── deploy/
│   ├── docker-compose.yml            # Local/staging full-stack topology
│   ├── loadbalancer/                 # VIP, custom domain & per-workspace SSL configs
│   └── openbao/                      # Vault policies, AppRole, TLS & dynamic DB templates
├── src/
│   ├── EHF.ControlPlane.Api/         # Global admin, VIP/SSL, Presidio/history/cross-DB policies & IAM
│   ├── EHF.Workspace.Runtime/        # .NET Core OData v4, GraphQL, RLAM, cross-DB broker & file store
│   ├── EHF.AI.Orchestrator/          # OpenAI/Claude/Gemini/SLM router, prompt history & thinking mgr
│   ├── EHF.Skills.Catalogue/         # Global skills, local skill validator & SLM code-gen templates
│   ├── EHF.MCP.Gateway/              # MCP Server & Client host with SSO token propagation
│   ├── EHF.Semantic.Engine/          # Taxonomy, Knowledge Graph & OpenSearch sync
│   ├── EHF.Comms.SmtpWorker/         # Outbound mailer & inbound email/attachment parser
│   ├── EHF.DocGen.Service/           # Reusable PPTX, XLSX, DOCX, and PDF generator
│   └── EHF.Scheduler.CronJobs/       # History pruning, SSL renewal, indexing & compliance jobs
├── security-qa/
│   ├── presidio-config/              # Custom recognizers, per-scope policies & anonymizer rules
│   └── playwright-verifier/          # Automated E2E, CSP & DOM/API DLP verification suite
└── web/
    ├── admin-portal/                 # Global & workspace administration UI
    └── html-factory-studio/          # Chat & voice vibe coding studio, skill builder & preview

8. Quick Start (Local Docker Deployment)
Prerequisites
 * Docker Engine 24+ & Docker Compose v2+
 * .NET 8/9 SDK (for local backend development)
 * Node.js 20+ & Python 3.11+ (for Playwright & Presidio local runners)
1. Clone & Bootstrap Environment
git clone https://internal.git.corp/platform/enterprise-html-factory.git
cd enterprise-html-factory
cp deploy/.env.example deploy/.env

2. Start Core Infrastructure & Services
docker compose -f deploy/docker-compose.yml up -d

This initializes:
 * OpenBao (Secrets, per-workspace TLS/certs & dynamic MySQL credentials)
 * MySQL Cluster (Control-plane DB + sample ws_default tenant DB)
 * OpenSearch (Semantic index & knowledge graph store)
 * Microsoft Presidio (analyzer and anonymizer containers)
 * Playwright Verification Worker
 * .NET Core API, MCP Gateway, DocGen, SMTP Worker & Front-End Load Balancer
3. Configure SSO, Policies & Workspaces
 * Navigate to the Global Admin Portal ([https://admin.ehf.intranet.local](https://admin.ehf.intranet.local)).
 * Register OIDC/SAML metadata for Microsoft Entra ID, Google, or Oracle IAM, assign user/group access, and define RLAM rules.
 * Add AI provider credentials in OpenBao (secret/ehf/ai-providers) for OpenAI, Claude, Gemini, or your internal SLM endpoint, then configure Presidio per workspace/connector and set prompt history limits.
 * Create a workspace, assign its Virtual IP / Domain and SSL/TLS certificate, configure any approved cross-workspace DB access rules, and open HTML Factory Studio to build via chat or voice.
9. Governance & App Promotion Lifecycle
 * Vibe Code via Chat or Voice: User prompts the AI Studio using chat or optional voice input; Global + Aligned Local Skills constrain the model (including small LLMs) to generate compliant, zero-dependency HTML/JS wired to workspace OData/GraphQL/MCP/DocGen APIs.
 * Policy & DLP Inspection: Prompts, responses, and generated artifacts are evaluated against Presidio rules (configured globally, per workspace, and per AI connector) and static security/CSP checks.
 * Playwright Sandbox Verification: Headless Playwright executes functional flows, validates UI/ARIA rendering, enforces CSP boundaries, and checks DOM/network traffic for sensitive data leakage.
 * Approval & Publish: After passing automated checks (and optional Workspace Admin sign-off), the app is stored in the workspace's dedicated MySQL database and served on its configured VIP, domain, and SSL endpoint.
