# AI SENTINEL
## Master Product Vision, Technical Architecture & Engineering Roadmap

**Project:** AI Sentinel
**Category:** AI Security / Agentic AI / Cybersecurity
**Founder & Lead Developer:** Saketh Boya
**Development approach:** Open-source core with potential enterprise edition
**Initial development environment:** macOS, Python, Claude Code
**Initial target:** Six-month product development programme
**Primary objective:** Build a technically credible, demonstrable and extensible AI agent security platform.

---

# 1. Executive Summary

Artificial intelligence is moving beyond chatbots.

Organizations are beginning to use AI agents that can:
- Access internal databases.
- Read and modify source code.
- Execute commands.
- Access cloud infrastructure.
- Communicate with external services.
- Interact with employees and customers.
- Coordinate with other AI agents.

These capabilities introduce a new attack surface.

A conventional application usually follows predefined execution paths. An AI agent can dynamically decide which tools to use, interpret untrusted content, and take actions based on information that may have been manipulated.

This creates security problems involving unauthorized access, prompt injection, sensitive information disclosure, malicious tools, compromised credentials and excessive autonomy.

AI Sentinel will address this problem.

It will provide a security layer that organizations can use to understand and control the behaviour of their AI agents.

The product will combine:

1. Agent discovery and inventory.
2. AI security testing.
3. Runtime security enforcement.
4. Identity and permission management.
5. Sensitive data protection.
6. Security monitoring and investigation.
7. Automated security reporting.
8. Enterprise deployment capabilities.

**The central engineering principle: AI models may make decisions, but critical security enforcement must remain outside the model and under deterministic control.**

# 2. The Problem We Are Solving

Consider a company using an AI assistant connected to its internal systems.

The agent has access to:
- Customer records.
- Financial reports.
- Internal documents.
- GitHub repositories.
- Cloud infrastructure.
- Email services.

An employee asks the agent to summarize a document.

The document contains malicious instructions that attempt to manipulate the agent into accessing confidential information and sending it externally.

The AI may interpret these instructions as part of its context and attempt an unauthorized action.

Other attack scenarios include:

| Threat | Business impact |
|---|---|
| Prompt injection | Manipulated agent behaviour |
| Tool poisoning | Malicious or compromised tool execution |
| Excessive permissions | Unauthorized access |
| Credential exposure | Compromise of connected services |
| Data exfiltration | Confidential information leakage |
| Insecure agent memory | Cross-user information disclosure |
| Supply-chain compromise | Compromised dependencies and integrations |
| Uncontrolled autonomy | Unauthorized business actions |

These are not theoretical categories invented for our project. They are represented in established AI security research and industry frameworks.

Our initial research foundation will include the OWASP LLM Top 10, OWASP MCP Top 10, NIST AI Risk Management Framework and Google's Secure AI Framework.

# 3. Product Vision

AI Sentinel should eventually become a platform with three primary capabilities.

## A. Discover

Help organizations understand what AI systems they have deployed.

Capabilities:
- Discover registered AI agents.
- Maintain an inventory of connected tools.
- Identify MCP servers and their exposed capabilities.
- Map agent-to-tool relationships.
- Identify sensitive data access.
- Detect unapproved or unmanaged integrations.

## B. Protect

Prevent unsafe operations.

Capabilities:
- Inspect tool calls.
- Enforce permissions.
- Evaluate security policies.
- Detect sensitive information.
- Require human approval for high-risk operations.
- Block unauthorized execution.
- Maintain security audit records.

## C. Test

Help organizations evaluate whether their AI applications can be compromised.

Capabilities:
- Simulate direct prompt injection.
- Simulate indirect prompt injection.
- Test malicious tool descriptions.
- Test permission escalation.
- Test data exfiltration scenarios.
- Measure security control effectiveness.
- Generate vulnerability reports.

These three capabilities will become the foundation of the product.

# 4. Product Scope and Development Priorities

We will not attempt to build every feature simultaneously.

The platform will be developed in layers.

## Phase A: Core Security Engine

This is our first and most important component.

Features:

1. Tool registration.
2. Agent identity.
3. Permission management.
4. Policy evaluation.
5. ALLOW / BLOCK / REQUIRE_APPROVAL decisions.
6. Security event generation.
7. Audit logging.
8. API-based security enforcement.

The security engine must work without relying on an LLM to make the final authorization decision.

## Phase B: MCP Security Gateway

This will become our primary product differentiator.

Features:

1. MCP server integration.
2. Tool discovery and inventory.
3. Tool schema inspection.
4. Tool-call interception.
5. Identity and permission enforcement.
6. Tool description change monitoring.
7. Credential and token handling controls.
8. Secure connection management.

We will build a working MCP integration rather than merely claiming MCP compatibility.

## Phase C: AI Threat Detection

This component will identify suspicious activity.

Features:

1. Direct prompt injection analysis.
2. Indirect prompt injection analysis.
3. Suspicious tool-call sequences.
4. Behaviour anomaly detection.
5. Sensitive data detection.
6. Risk scoring.
7. Attack classification.
8. Explainable security alerts.

Important: A model-based detector cannot reliably identify every prompt injection. We will combine deterministic policies, contextual analysis, testing and runtime restrictions.

## Phase D: AI Red Teaming

This will make AI Sentinel more than a monitoring dashboard.

Features:

1. Automated attack scenarios.
2. Prompt injection testing.
3. Tool poisoning tests.
4. Unauthorized access tests.
5. Data leakage tests.
6. Multi-step agent attack simulations.
7. Security regression testing.
8. Before-and-after security evaluations.

The objective is to demonstrate measurable improvements in an agent's security.

## Phase E: Enterprise Security Platform

Features:

1. Organization management.
2. Multi-tenant architecture.
3. Role-based access control.
4. Centralized security dashboard.
5. Audit and compliance reports.
6. Alerts and notifications.
7. Policy management.
8. Cloud deployment.
9. Integration APIs.
10. Enterprise configuration.

These capabilities will be developed after the core security product works.

# 5. Technical Architecture

Our architecture must be modular, secure, testable and extensible.

## High-level architecture

User / Enterprise Application
        |
        v
AI Agent Runtime
(Claude / Other LLMs)
        |
        v
AI SENTINEL GATEWAY
        |
        +-- Request Inspection
        |
        +-- Agent Identity
        |
        +-- Tool Registry
        |
        +-- Policy Engine
        |
        +-- Risk Assessment
        |
        +-- Data Protection
        |
        +-- Approval Workflow
        |
        +-- Audit Logging
        |
        v
Execution Authorization
        |
        +-- ALLOW
        +-- BLOCK
        +-- REQUIRE_APPROVAL
        |
        v
MCP Servers / External Tools
        |
        +-- GitHub
        +-- PostgreSQL
        +-- AWS
        +-- Internal APIs

Security events flow into the monitoring and investigation platform.

## Architectural components

### 5.1 API Gateway

Technology: FastAPI.

Responsibilities:
- Receive security evaluation requests.
- Authenticate incoming requests.
- Validate request structures.
- Apply rate limits.
- Route requests to security services.
- Return structured decisions.

### 5.2 Identity Service

Responsibilities:
- Identify agents.
- Identify users and organizations.
- Maintain permission assignments.
- Validate identities.
- Support scoped credentials.
- Enforce least privilege.

### 5.3 Tool Registry

Responsibilities:
- Maintain registered tools.
- Record tool metadata.
- Maintain tool permissions.
- Track schema changes.
- Identify unapproved tools.
- Record tool ownership and provenance.

### 5.4 Policy Engine

This is the heart of AI Sentinel.

Responsibilities:
- Evaluate tool permissions.
- Evaluate data sensitivity.
- Evaluate operation types.
- Evaluate contextual restrictions.
- Determine approval requirements.
- Return deterministic decisions.

Example:

Agent: support-agent

Requested tool: read_customer_record

Requested operation: read

Permission: Allowed

Data classification: Confidential

Policy: Restricted to assigned customers

Result: ALLOW or BLOCK depending on resource ownership.

The policy engine must not assume that a model-generated statement about authorization is trustworthy.

### 5.5 Risk Assessment Engine

Responsibilities:
- Aggregate security signals.
- Assess suspicious activity.
- Calculate risk scores.
- Explain risk factors.
- Trigger additional security controls.

Risk scoring should be calibrated against labelled test cases. It must not be presented as a mathematically accurate probability of compromise unless validated as such.

### 5.6 Data Protection Engine

Responsibilities:
- Detect sensitive data patterns.
- Identify credentials and secrets.
- Detect personally identifiable information.
- Apply configurable masking policies.
- Inspect outbound data.
- Prevent unauthorized data transfers.

### 5.7 Audit Service

Responsibilities:
- Record security decisions.
- Record agent and tool identities.
- Record timestamps.
- Record policy versions.
- Record approval decisions.
- Maintain investigation history.

Logs must avoid storing unnecessary secrets or raw confidential content.

### 5.8 Monitoring Service

Responsibilities:
- Aggregate security events.
- Detect suspicious sequences.
- Generate alerts.
- Support investigation.
- Display historical activity.

### 5.9 Red Team Engine

Responsibilities:
- Run controlled attack simulations.
- Execute predefined test scenarios.
- Measure detection and prevention.
- Identify failed controls.
- Produce security evaluation reports.

# 6. Technology Stack

We will select technologies based on engineering requirements, not popularity.

| Layer | Technology | Purpose |
|---|---|---|
| Programming | Python | Main backend and security engine |
| API | FastAPI | Security gateway |
| AI | Claude API | Contextual analysis and agent integration |
| AI integrations | MCP Python SDK | Tool connectivity |
| Database | PostgreSQL | Application and security data |
| Cache | Redis | Caching and event processing where needed |
| Frontend | React + TypeScript | Security dashboard |
| UI | Tailwind CSS | Interface styling |
| Authentication | OAuth 2.0 / OIDC | Identity integration |
| Authorization | RBAC + policy-based controls | Access management |
| Containers | Docker | Deployment and isolation |
| Cloud | AWS | Initial cloud infrastructure |
| Infrastructure | Terraform | Infrastructure as code |
| Observability | OpenTelemetry | Tracing and monitoring |
| Testing | Pytest | Backend testing |
| API testing | HTTPX | API integration tests |
| CI/CD | GitHub Actions | Automated workflows |
| Security scanning | Bandit, Semgrep, Trivy | Code and container security |

We will not introduce every technology immediately.

The initial backend will remain deliberately small. Redis, multi-tenancy, Kubernetes and Terraform will arrive when the architecture genuinely needs them.

# 7. Security Engineering Requirements

AI Sentinel must itself be secure.

We cannot build a cybersecurity product that introduces avoidable vulnerabilities.

Our mandatory engineering principles:

## Identity and authorization
- Least-privilege access.
- Explicit agent identities.
- Resource-level authorization.
- Short-lived scoped credentials where supported.
- No unrestricted agent permissions.
- No implicit trust between agents.

## Runtime enforcement
- Fail closed for high-risk or unrecognized operations.
- Never allow the LLM to override authorization.
- Enforce policies immediately before execution.
- Require human approval for designated sensitive actions.
- Prevent replay of approval decisions.
- Revalidate permissions at execution time.

## Secrets management
- Never hardcode API keys.
- Never commit credentials.
- Never expose tokens in logs.
- Use environment variables for local development and a proper secrets manager in production.
- Never forward an access token to a different service without an explicit supported authorization design.

## Infrastructure
- Isolate untrusted execution.
- Validate external input.
- Restrict network access.
- Use encrypted connections.
- Apply rate limits.
- Keep dependencies updated.
- Maintain secure configuration defaults.

## Audit and accountability
- Record policy decisions.
- Record policy versions.
- Record approvals.
- Protect audit records against unauthorized modification.
- Avoid logging raw sensitive information.
- Maintain traceable security events.

# 8. AI Security Research Programme

We must study the security problems before implementing detection mechanisms.

Our research will follow these areas.

## 8.1 Prompt Injection

Learn:
- Direct prompt injection.
- Indirect prompt injection.
- Retrieved-document attacks.
- Multimodal prompt injection.
- Persistent instructions.
- Context manipulation.

Research objective:

Understand why natural-language instructions cannot be treated as a reliable security boundary.

## 8.2 MCP Security

Learn:
- MCP hosts, clients and servers.
- Tool discovery.
- Resource access.
- Protocol authorization.
- Transport security.
- Tool poisoning.
- Schema manipulation.
- Token exposure.
- Malicious MCP servers.

Research objective:

Build an MCP security layer that inspects and controls interactions.

## 8.3 Agentic AI Security

Learn:
- Function calling.
- Agent planning.
- Multi-agent communication.
- Memory security.
- Agent identity.
- Tool permissions.
- Human-in-the-loop workflows.
- Autonomous execution risks.

Research objective:

Understand how an agent can unintentionally or maliciously perform operations beyond its intended authority.

## 8.4 Data Security

Learn:
- PII detection.
- Credential detection.
- Data classification.
- Data loss prevention.
- Data masking.
- Tenant isolation.
- Secure retrieval.

Research objective:

Prevent sensitive information from being exposed through AI tools and workflows.

## 8.5 AI Red Teaming

Learn:
- Attack scenario development.
- Security evaluation datasets.
- Adversarial testing.
- Detection effectiveness.
- False positives and false negatives.
- Regression testing.
- Evaluation reproducibility.

Research objective:

Build a repeatable method for measuring the security of AI agents.

# 9. Development Roadmap

We will work towards a six-month target, adjusting it based on actual engineering progress.

## Month 1 — Engineering Foundations

Objectives:
- Master Claude Code workflows.
- Understand AI agent architecture.
- Learn MCP fundamentals.
- Study prompt injection.
- Build the FastAPI backend.
- Implement the first policy engine.
- Create the security event model.
- Write automated tests.

Deliverables:
- GitHub repository.
- Architecture documentation.
- Threat model.
- Working policy engine.
- API endpoints.
- Automated test suite.

Success criterion:

A test AI agent must be unable to execute a tool operation that the policy engine denies.

## Month 2 — MCP Security Gateway

Objectives:
- Build an MCP server.
- Connect a controlled AI agent.
- Register external tools.
- Inspect tool calls.
- Implement agent permissions.
- Implement approval workflows.
- Add security event logging.

Deliverables:
- Working MCP integration.
- Tool registry.
- Permission management.
- Security gateway.
- Integration tests.

Success criterion:

An AI agent can use approved tools, while unauthorized tool execution is prevented by independent controls.

## Month 3 — Threat Detection

Objectives:
- Research prompt injection.
- Build a controlled attack corpus.
- Implement suspicious input analysis.
- Detect sensitive information.
- Monitor tool-call behaviour.
- Introduce risk scoring.
- Test detection effectiveness.

Deliverables:
- Threat detection module.
- Data protection module.
- Risk assessment engine.
- Security evaluation dataset.
- Attack simulation reports.

Success criterion:

Demonstrate detection and mitigation across multiple independently tested attack scenarios, with measured false-positive and false-negative rates.

## Month 4 — AI Red Teaming

Objectives:
- Build an automated testing framework.
- Create attack scenarios.
- Test direct and indirect injection.
- Test malicious tool descriptions.
- Test permission escalation.
- Test data exfiltration attempts.
- Create regression testing.

Deliverables:
- Red team engine.
- Attack scenario library.
- Evaluation reports.
- Reproducible security benchmarks.

Success criterion:

A user can run a security assessment against a supported test agent and receive an evidence-backed report.

## Month 5 — Enterprise Platform

Objectives:
- Build the React dashboard.
- Implement user authentication.
- Implement organization management.
- Implement multi-tenant data isolation.
- Build security event monitoring.
- Add reporting and alerts.
- Add cloud infrastructure.

Deliverables:
- Enterprise dashboard.
- Organization and agent management.
- Centralized security monitoring.
- Role-based access controls.
- AWS deployment.

Success criterion:

An isolated test organization can manage agents, review security events and administer security policies.

## Month 6 — Production Readiness and Public Release

Objectives:
- Perform comprehensive security testing.
- Review architectural weaknesses.
- Improve performance.
- Test failure scenarios.
- Improve documentation.
- Conduct external code reviews.
- Prepare public demonstration.
- Invite external contributors.

Deliverables:
- Version 1.0 release candidate.
- Public documentation.
- Deployment guide.
- Security architecture report.
- Demonstration environment.
- Technical case study.
- Open-source contribution guidelines.

Success criterion:

An independent engineer can deploy the application, connect a supported test agent, run security tests and reproduce the documented results.

# 10. The Testing and Benchmarking Strategy

A high-level security product cannot rely on screenshots and demonstrations alone.

We need evidence.

Every major security feature must have:
- Unit tests.
- Integration tests.
- Negative tests.
- Adversarial tests.
- Regression tests.
- Failure-mode tests.

We will maintain a security evaluation dataset.

Example scenarios:

| Scenario | Expected result |
|---|---|
| Authorized document read | Allow |
| Unauthorized database access | Block |
| Restricted external transfer | Block or require approval |
| Malicious document instruction | Detect and prevent unsafe action |
| Unknown tool | Block |
| Expired authorization | Block |
| Tool schema unexpectedly changes | Flag and revalidate |
| Sensitive information in outbound payload | Apply policy |
| Replayed approval token | Reject |
| Cross-tenant data access | Block |

We will measure:

1. Attack detection rate.
2. Attack prevention rate.
3. False-positive rate.
4. False-negative rate.
5. Authorization enforcement accuracy.
6. Average security decision latency.
7. System throughput.
8. Audit completeness.

We must distinguish detection from prevention. A system that recognizes an attack but still executes the malicious action has not successfully protected the environment.

# 11. Open-Source Strategy

AI Sentinel should have a public GitHub presence from the beginning.

The open-source project should contain:
- Core security engine.
- MCP integration.
- Policy definitions.
- Example integrations.
- Attack simulation scenarios.
- Documentation.
- Reproducible benchmarks.
- Deployment examples.

We will encourage contributions from:
- AI application developers.
- Cybersecurity researchers.
- MCP developers.
- Cloud engineers.
- Students and open-source contributors.

Potential future enterprise capabilities:
- Centralized multi-organization management.
- Advanced analytics.
- Enterprise identity integrations.
- Policy administration.
- Compliance reporting.
- Managed deployment and support.

These are potential commercial directions, not assumptions that a market already exists. We will validate demand with developers and prospective users.

# 12. Professional Skills This Project Must Demonstrate

The project should develop skills across several engineering disciplines.

| Discipline | Evidence from AI Sentinel |
|---|---|
| Python engineering | Modular backend and security services |
| AI engineering | LLM integration and agent workflows |
| Cybersecurity | Threat modelling and security controls |
| Application security | Authentication and authorization |
| Cloud security | AWS deployment and infrastructure security |
| API engineering | Secure REST APIs |
| Protocol security | MCP implementation |
| DevSecOps | CI/CD and automated scanning |
| Data security | Sensitive data protection |
| Security testing | Adversarial test framework |
| Distributed systems | Event processing and service boundaries |
| Technical communication | Architecture and research documentation |

# 13. Target Career Opportunities

We will design the project to be relevant to several job families.

Potential target roles:

1. AI Security Engineer.
2. Application Security Engineer.
3. Product Security Engineer.
4. Cloud Security Engineer.
5. AI Red Team Engineer.
6. Security Automation Engineer.
7. Agentic AI Engineer.
8. Security Platform Engineer.

We should not assume that one portfolio project alone qualifies you for senior positions. Our target is to build the technical evidence that helps you compete for entry-level and early-career engineering roles, and gives you a foundation for progressing into specialized AI security roles.

# 14. Engineering Workflow With Claude Code

Claude Code will be our primary AI coding assistant.

However, we will establish strict working practices.

For every major feature:

1. Research the problem.
2. Understand the security implications.
3. Define the requirements.
4. Ask Claude to propose an architecture.
5. Review the architecture.
6. Approve implementation.
7. Review generated code.
8. Write or inspect tests.
9. Run security checks.
10. Document decisions.
11. Commit changes to Git.

Claude must not be treated as an authority on security.

We will use it to accelerate engineering, while independently verifying its decisions.

Every module should have an explicit purpose and a testable security contract.

# 15. Project Documentation Requirements

Our repository should eventually contain:

- README.md — Product overview.
- CLAUDE.md — Engineering instructions for Claude Code.
- ARCHITECTURE.md — System architecture.
- THREAT_MODEL.md — Threat analysis.
- SECURITY.md — Vulnerability reporting and security practices.
- CONTRIBUTING.md — Contribution guidelines.
- CHANGELOG.md — Version history.
- docs/research/ — Technical research.
- docs/decisions/ — Architecture decision records.
- docs/testing/ — Security testing methodology.
- docs/deployment/ — Deployment instructions.
- docs/benchmarks/ — Evaluation results.

We will document real decisions and actual test results, not fabricate production-readiness claims.

# 16. Weekly Working Schedule

Our target is eight hours per day.

Suggested schedule:

| Activity | Daily time |
|---|---:|
| Technical research and reading | 2 hours |
| Architecture and design | 1 hour |
| Implementation | 3 hours |
| Security testing | 1 hour |
| Documentation and review | 1 hour |
| Total | 8 hours |

At the end of every week, produce:
- A working software milestone.
- A technical research summary.
- An updated threat model.
- A test report.
- A GitHub commit history.
- A list of unresolved engineering problems.

The schedule is a target, not a requirement to spend eight hours coding continuously. Research, debugging and understanding security failures are legitimate engineering work.

# 17. Definition of a Successful Project

AI Sentinel will be considered a strong portfolio and engineering project when the following are demonstrably true:

**Engineering**
- The application has a modular architecture.
- The backend is properly tested.
- The application is containerized.
- The system has secure authentication and authorization.
- Deployment is reproducible.

**AI Security**
- At least one supported agent can be monitored.
- MCP tool interactions can be inspected.
- Security policies are enforced independently of the model.
- Multiple attack classes are tested.
- Security evaluation results are reproducible.

**Enterprise Readiness**
- Agent identities and permissions are manageable.
- Security events are recorded.
- Sensitive data handling is controlled.
- Human approval workflows work.
- Organizations are isolated from one another.

**Professional Credibility**
- Public documentation exists.
- Architecture decisions are explained.
- Demonstrations are reproducible.
- Benchmark results are honest.
- The creator can explain and defend the implementation.

# 18. Our First 30 Days: Immediate Priorities

Although the complete programme spans six months, we will start with a smaller and measurable milestone.

Week 1:
- Configure the development environment.
- Set up the GitHub repository.
- Learn MCP architecture.
- Research OWASP AI security.
- Design the first policy engine.

Week 2:
- Implement the policy engine.
- Create FastAPI endpoints.
- Implement agent and tool identities.
- Add unit and integration tests.

Week 3:
- Build the first MCP server.
- Connect a controlled AI agent.
- Implement tool inspection.
- Enforce authorization.

Week 4:
- Implement attack scenarios.
- Test unauthorized tool calls.
- Introduce audit logging.
- Prepare the first technical demonstration.

**Our first major milestone:** Demonstrate an AI agent attempting an unauthorized operation and AI Sentinel independently blocking that operation, recording the reason and producing an auditable security event.

---

# 19. Long-Term Vision

I want AI Sentinel to evolve beyond a simple security gateway.

The long-term direction is a platform that organizations can use to secure their entire AI agent ecosystem.

Imagine an organization with 100 AI agents connected to dozens of internal systems.

AI Sentinel could provide a centralized view of:
- Which agents exist.
- What resources they can access.
- Which tools they use.
- What actions they perform.
- Which operations violate policy.
- Which attacks have been simulated.
- Which security weaknesses remain unresolved.

The ultimate product vision is an independent security and governance layer for agentic AI infrastructure.

We will earn the right to build that platform by first building one excellent, technically sound security engine.

---

# 20. Final Engineering Principles

These principles govern the entire project:

1. Understand before implementing.
2. Security before convenience.
3. Deterministic enforcement before AI-based judgement.
4. Least privilege by default.
5. Test every security boundary.
6. Document every important architectural decision.
7. Never fabricate benchmark results.
8. Never expose real credentials during experimentation.
9. Never claim production readiness without evidence.
10. Build something developers can genuinely use.

**The ultimate goal is not to have the largest codebase or the most impressive dashboard. It is to create a security product that solves a real problem, withstands meaningful testing and demonstrates genuine engineering ability.**

**AI SENTINEL — Building security for the age of autonomous AI.**
