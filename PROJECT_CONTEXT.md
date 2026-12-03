# BPoltosi AI Framework — Project Context

> **Document type:** Project context and architectural reference  
> **Status:** Living document — under definition  
> **Purpose:** Consolidate the project's vision, confirmed decisions, proposed architecture, constraints, and open questions.  
> **Important:** This document is not the permanent instruction set. It is the reference from which those instructions and implementation specifications will be developed.

---

## 1. Project Overview

### 1.1 Vision

BPoltosi AI Framework is a reusable framework intended to serve as a foundation for developing software projects.

It provides a common structure of rules, conventions, agents, skills, workflows, templates, policies, and supporting infrastructure to accelerate and standardize software development.

The framework should work as a reusable guidebook: projects can adopt its structure and practices without being forced into a specific technology stack, provider, model, or implementation strategy.

### 1.2 Purpose

- Accelerate software development.
- Establish consistent development processes.
- Coordinate specialized AI agents.
- Improve software quality through planning, implementation, testing, and independent review.
- Provide reusable development conventions and workflows.
- Maintain human control over sensitive operations and changes to the framework itself.

### 1.3 Scope

The framework is exclusively focused on software development.

It is:
- A public, non-commercial project.
- A reusable foundation for other software projects.
- Technology-agnostic where practical.
- Designed to support multiple AI providers and models.

It is not:
- A commercial AI platform.
- A software factory product.
- A platform tied to one model provider.
- A replacement for human approval in high-risk decisions.

---

## 2. Fundamental Architecture Principles

1. **Reusability:** framework components should be reusable across projects.
2. **Separation of concerns:** each agent and infrastructure component has a defined responsibility.
3. **Provider independence:** no mandatory dependency on a single AI provider or model.
4. **Controlled autonomy:** agents can execute authorized tasks but cannot freely change their governing rules.
5. **Human oversight:** risky operations and fundamental framework changes require human approval.
6. **Evidence-based quality:** task completion must be supported by verifiable evidence.
7. **Context efficiency:** agents should receive only the context necessary for their responsibilities.
8. **Traceability:** decisions, tasks, changes, and validation results should be traceable.

---

## 3. Git and Obsidian — Separation of Responsibilities

The project adopts two complementary knowledge repositories.

### 3.1 Git — Framework and Execution

Git is the canonical repository for reusable framework components:

- Agent definitions and configurations.
- Skills.
- Workflows.
- Templates.
- Policies and rules.
- Scripts.
- Infrastructure configuration.
- Execution-related documentation.
- Other artifacts necessary to operate the framework.

The Git repository should remain relatively lean and contain what is needed to execute and reuse the framework.

### 3.2 Obsidian — Project Knowledge and Memory

Obsidian is the primary knowledge repository for project-specific information:

- Project context.
- Requirements.
- Objectives.
- Tasks and planning.
- Architecture and technical documentation.
- Decisions and their rationale.
- Constraints.
- Historical records.
- Research and accumulated knowledge.

### 3.3 Separation Rule

**Git stores reusable framework knowledge and execution artifacts.**

**Obsidian stores the specific knowledge and memory of each project.**

The mechanism through which agents access, retrieve, and update Obsidian knowledge remains to be defined.

---

## 4. Agent Architecture

The framework uses five principal agent roles.

### 4.1 Orchestrator — Knows Who to Call

Responsibilities:

- Interpret incoming requests.
- Identify which agent, skill, or workflow should handle each request.
- Coordinate execution order.
- Delegate responsibilities.
- Manage the overall execution flow.
- Handle coordination failures and escalation.

The Orchestrator does not need to perform every task itself.

### 4.2 Planner — Knows How to Do Things Within the Project

The Planner maintains a broad understanding of the project.

Responsibilities:

- Understand project objectives and requirements.
- Maintain awareness of architecture and technical decisions.
- Consider constraints and dependencies.
- Understand the current project state.
- Define implementation strategies.
- Produce plans and guide the Task Designer.

The Planner should have access to broad project context, primarily through the project's knowledge repository.

### 4.3 Task Designer — Knows How to Create Tasks and Provide Context

Responsibilities:

- Convert plans into actionable tasks and subtasks.
- Create task specifications.
- Define acceptance criteria.
- Apply Specification-Driven Development (SDD) and Test-Driven Development (TDD) where appropriate.
- Identify dependencies and execution order.
- Select the minimum relevant context for each executor.
- Define the expected implementation scope and deliverables.

The Task Designer acts as the boundary between broad project knowledge and focused execution.

### 4.4 Developer — Programs the Code

Responsibilities:

- Implement assigned tasks.
- Follow specifications and acceptance criteria.
- Respect architectural decisions and project constraints.
- Write and maintain tests.
- Avoid modifications outside the authorized scope.
- Provide implementation evidence and execution results.

### 4.5 Reviewer — Evaluates Requirements and Implementation

Responsibilities:

- Independently evaluate implementation results.
- Verify compliance with original requirements.
- Verify acceptance criteria.
- Evaluate code quality, tests, security, regressions, and scope.
- Request corrections when necessary.
- Provide objective evidence supporting approval or rejection.

The Reviewer should not simply trust the Developer's declaration that a task is complete.

Where practical, the Reviewer should use a different model or provider from the Developer to improve review independence.

---

## 5. Development and Validation Pipeline

The intended development lifecycle is:

1. Request interpretation.
2. Planning.
3. Task decomposition and specification.
4. Context preparation.
5. Implementation.
6. Testing.
7. Independent review.
8. Correction, when necessary.
9. Final validation.
10. Completion and documentation.

### 5.1 Review Loop

The core execution loop is:

**Developer → Reviewer → Developer (if rejected) → Reviewer**

A task is complete only after the required criteria have passed.

### 5.2 Failure Routing

The appropriate agent should be re-engaged according to the type of failure:

| Failure | Responsible agent |
|---|---|
| Implementation defect | Developer |
| Incomplete or incorrect specification | Task Designer |
| Incorrect technical approach or architecture | Planner |
| Coordination or delegation failure | Orchestrator |

### 5.3 Completion Evidence

Completion should be evidence-based.

Examples:

- Test results.
- Build results.
- Acceptance criteria verification.
- Relevant code changes.
- Static analysis results.
- Security checks, where applicable.
- Reviewer findings and approval.

Limits for retries, review cycles, and escalation must be defined.

---

## 6. Governance and Human Oversight

The framework distinguishes between execution autonomy and authority to modify its own governing rules.

### 6.1 Execution Autonomy

Agents may execute authorized tasks within their assigned responsibilities and permissions.

### 6.2 Risky Operations

Operations classified as risky must undergo human review and approval before execution.

The detailed risk classification, permission matrix, and approval workflow remain open.

### 6.3 Framework Self-Improvement

Agents may:

- Identify weaknesses.
- Suggest improvements.
- Propose changes to policies, workflows, agents, and architecture.
- Prepare modifications for review.

However, changes to the rules, principles, policies, or fundamental structure governing the framework require human approval.

**The framework may propose changes to its own rules, but it cannot independently authorize those changes.**

---

## 7. AI Models and Providers

The framework must support multiple providers and models.

There should be no mandatory dependency on a single vendor.

### 7.1 Model Selection Criteria

Model selection should consider:

- Reasoning capability.
- Coding capability.
- Instruction adherence.
- Writing quality.
- Critical analysis.
- Task complexity.
- Risk level.
- Latency.
- Cost.
- Availability.

Reasoning intensity should vary according to task complexity and importance.

### 7.2 Initial Role-Based Preferences

These are preliminary guidelines, not final model assignments.

| Role | Preferred characteristics |
|---|---|
| Orchestrator | Fast, reliable, economical |
| Planner | Advanced reasoning |
| Task Designer | Strong reasoning and instruction adherence |
| Developer | Strong coding capabilities |
| Reviewer | Strong critical analysis and independence |
| Quick tasks | Low latency and cost |
| Critical review | High reasoning capability |

### 7.3 Fallback

Fallback between providers and models is desired.

However, fallback policies must consider task criticality. A critical review should not silently fall back to an unsuitable model.

The final fallback architecture and responsibility boundaries remain to be validated.

---

## 8. 9Router

9Router is intended to provide access to AI providers and models.

The framework intends to organize model configurations through **Combos**, grouped according to agent roles and task categories.

Initial conceptual Combo names:

- `orchestrator`
- `planner`
- `task-designer`
- `developer`
- `reviewer`
- `quick-tasks`
- `critical-review`

These names are provisional.

The final configuration must define:

- Models and providers assigned to each Combo.
- Selection strategies.
- Fallback behavior.
- Cost and usage constraints.
- Availability and reliability requirements.
- Independence requirements for critical review.

The exact 9Router capabilities and integration behavior must be verified against its current documentation before implementation.

---

## 9. LiteLLM

**LiteLLM is a confirmed component of the architecture.**

All agents must access models through LiteLLM.

LiteLLM is intended to serve as the mandatory gateway for:

- Centralized model access.
- API key management.
- Usage tracking.
- Budget and usage controls.
- Metrics and observability.
- Governance and access policies.

No agent should bypass this gateway to access providers directly.

---

## 10. Orca IDE and OpenCode

The intended development environment includes:

- Orca IDE.
- OpenCode.
- The framework's agent definitions, skills, and workflows.

These components form the working environment through which agents will execute software development tasks.

The precise relationship between Orca, OpenCode, agent configurations, and isolated execution environments remains to be validated.

---

## 11. AI Jail and Execution Isolation

The project intends to use **AI Jail**, from Akita On Rails:

https://github.com/akitaonrails/ai-jail

Its intended role is to provide isolated execution environments for agents and workspaces.

The exact integration must be studied before implementation.

Open questions include:

- How jails are created and managed.
- How workspaces are mounted.
- How agents access Git repositories.
- How network access is controlled.
- How agents reach LiteLLM.
- How permissions and isolation are enforced.
- How Orca and OpenCode interact with the jails.

The host operating system is **Windows 10**.

Compatibility with Windows 10, Docker, WSL2, and the required Linux environment must be verified. No compatibility assumption should be treated as confirmed until tested.

---

## 12. Infrastructure and Deployment

The project intends to use Docker Compose to manage infrastructure services.

Potential services include:

- 9Router.
- LiteLLM.
- PostgreSQL, if required by the final architecture.
- Supporting infrastructure services.

Docker Compose should manage infrastructure, not be treated as the mechanism for hosting the Orca desktop graphical interface.

A host-side startup script may:

1. Start the infrastructure.
2. Verify service readiness.
3. Initialize or prepare execution environments.
4. Open Orca IDE.
5. Provide status and shutdown operations.

Potential supporting scripts:

- `start`
- `stop`
- `restart`
- `status`
- `logs`

The exact service list, dependencies, volumes, networking, and startup sequence remain open.

---

## 13. Proposed Logical Architecture

The current conceptual model is:

```text
                    Human
                      |
                      v
                 Orca IDE
                      |
                      v
                   OpenCode
                      |
                      v
                 Orchestrator
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Planner   Task Designer  Other Skills
          |
          v
     Project Context
       (Obsidian)
          |
          v
      Task Execution
          |
          v
       Developer
          |
          v
        Reviewer
          |
       Pass / Fail
          |
          +----> Correction and re-review

All model requests:
          |
          v
        LiteLLM
          |
          v
        9Router
          |
          v
   Providers and Models
```

Execution isolation through AI Jail is intended to surround the relevant agent workspaces and execution processes.

This diagram represents the intended logical architecture, not a verified implementation topology.

---

## 14. Repository Organization — Initial Proposal

The repository should contain the reusable framework and execution artifacts.

A possible organization is:

```text
my-ai-framework/
├── README.md
├── PROJECT_CONTEXT.md
├── agents/
├── skills/
├── workflows/
├── policies/
├── templates/
├── infrastructure/
│   ├── docker/
│   ├── 9router/
│   ├── litellm/
│   └── scripts/
├── scripts/
├── config/
└── docs/
```

This structure is illustrative and must be refined as the architecture is validated.

The project-specific knowledge base remains primarily in Obsidian.

---

## 15. Confirmed Decisions

The following decisions have been explicitly established:

- The project is a reusable software development framework.
- It is public and non-commercial.
- It is exclusively focused on software development.
- Git is the canonical repository for reusable framework artifacts.
- Obsidian is the primary repository for project-specific knowledge and memory.
- The principal agent roles are Orchestrator, Planner, Task Designer, Developer, and Reviewer.
- Development should follow a planning, specification, implementation, testing, and review process.
- Risky operations require human review and approval.
- Fundamental changes to framework rules require human approval.
- The framework should not depend on a single model provider.
- 9Router will be used, with Combos as the intended organizational mechanism.
- LiteLLM will be used as the mandatory gateway for all agents.
- Orca IDE and OpenCode are part of the intended environment.
- AI Jail is intended to provide isolated execution environments.
- The host operating system is Windows 10.

---

## 16. Open Questions and Validation Priorities

### Priority 1 — Execution Infrastructure

- Verify AI Jail requirements and Windows 10 compatibility.
- Determine the role of Docker and WSL2.
- Validate Orca and OpenCode integration.
- Define workspace mounting, networking, and permissions.
- Establish startup and shutdown orchestration.

### Priority 2 — LiteLLM and 9Router Integration

- Verify API compatibility.
- Validate authentication.
- Determine how Combos are exposed as models.
- Define centralized fallback behavior.
- Establish per-agent usage tracking.
- Avoid uncontrolled fallback cascades.

### Priority 3 — Agent Orchestration

- Define how the Orchestrator selects agents, skills, and workflows.
- Determine whether the Planner can use subagents.
- Define persistent task state.
- Establish retry limits and escalation behavior.
- Formalize approval checkpoints.

### Priority 4 — Obsidian Integration

- Define how agents access the vault.
- Determine whether direct access or an intermediate retrieval layer is preferable.
- Define how the Planner retrieves broad project context.
- Define how the Task Designer selects minimal execution context.
- Establish synchronization between project knowledge and Git artifacts.

### Priority 5 — Quality and Governance

- Define the risk classification matrix.
- Define agent permissions.
- Establish acceptance criteria and quality gates.
- Define mandatory completion evidence.
- Establish retry limits and human escalation.

### Priority 6 — Model and Combo Configuration

- Identify available providers and models.
- Define role-based model preferences.
- Establish fallback policies.
- Ensure Reviewer independence.
- Define cost, quota, and availability constraints.

---

## 17. Document Governance

This document is a living project reference.

It should be updated when important architectural decisions are confirmed or when the project scope changes.

Updates should distinguish:

- **Confirmed:** explicitly agreed project decisions.
- **Proposed:** recommendations not yet approved.
- **Open:** unresolved questions.
- **Validated:** behavior or compatibility verified through documentation or testing.

This document does not automatically authorize implementation choices or changes to framework policies.

Permanent project instructions should be developed separately from this context document.

---

## 18. Guiding Principle

BPoltosi AI Framework should provide a reusable, controlled, and technology-independent foundation for AI-assisted software development.

Its architecture should combine specialized agents, structured workflows, efficient project context, provider independence, isolated execution, evidence-based quality assurance, and human governance.

The objective is not to maximize agent autonomy at any cost, but to make software development more organized, reproducible, efficient, and reliable while preserving human authority over important decisions.
