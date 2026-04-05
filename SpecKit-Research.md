---
marp: true
theme: default
paginate: true
size: 16:9
backgroundColor: #f5f3f0
color: #2c2c2c
style: |
  section {
    background: linear-gradient(135deg, #f5f3f0 0%, #ede7e0 100%);
    font-family: 'Segoe UI', Tahoma, sans-serif;
    padding: 30px 50px;
  }
  h1 { color: #8b6f47; font-size: 2.2em; margin-bottom: 10px; }
  h2 { color: #8b6f47; font-size: 1.6em; border-bottom: 2px solid #d4a574; padding-bottom: 5px; margin-bottom: 15px; }
  h3 { color: #6b5637; font-size: 1.1em; margin-bottom: 5px; }
  li { font-size: 0.85em; line-height: 1.4; margin: 4px 0; }
  table { font-size: 0.65em; margin: 10px 0; border-collapse: collapse; width: 100%; }
  th { background-color: #efe9dc; color: #8b6f47; padding: 8px; }
  td { border: 1px solid #d4a574; padding: 8px; }
  code { background: #efe9dc; padding: 1px 4px; border-radius: 4px; color: #6b5637; font-weight: 600; font-size: 0.85em; }
  .columns { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px; }
  .badge { background: #8b6f47; color: white; padding: 2px 8px; border-radius: 10px; font-size: 0.7em; vertical-align: middle; }
---

# 🎯 SpecKit Research Core
## Revolutionizing SDLC with AI-Native Specification

**Presenter**: Trang  
**Date**: April 5, 2026

---

## 🚀 What is SpecKit?

SpecKit is an **AI-Native Specification-Driven Development (SDD)** framework.

- **The Core Idea**: Treat the **Specification (Spec)** as the single source of truth and the "engine" of development.
- **The Mechanism**: Orchestrates a specialized multi-agent system to translate business intent into production-ready code.
- **The Goal**: 100% Traceability, Zero Ambiguity, and 5x Development Velocity.

---

## 🔄 Paradigm Shift: Traditional Agile vs. SpecKit

| Feature | Traditional Agile | SpecKit (AI-Native) |
| :--- | :--- | :--- |
| **Requirements** | Static User Stories (Jira) | **Executable Specs** (Markdown) |
| **Communication** | Constant meetings/Hand-offs | **The Clarify Loop** (Agent-led) |
| **Coding** | Manual, prone to interpretation | **Automated** based on Plan/Tasks |
| **Quality** | Post-implementation Testing | **Pre-implementation Verification** |
| **Focus** | "How" to implement | **"What"** is the intent |

---

## 🏗️ The Power of 9: Specialized Agents

SpecKit orchestrates 9 agents to handle the entire lifecycle with precision:

- 🛡️ **Governance**: `constitution.agent` & `checklist.agent`
- 📝 **Discovery**: `specify.agent`, **`clarify.agent`**, `analyze.agent`
- 🗺️ **Orchestration**: `plan.agent`, `tasks.agent`, `taskstoissues.agent`
- ⚙️ **Execution**: `implement.agent`

> **Key Discovery**: `Agents` define **The Actor** (Role); `Prompts` define **The Script** (Logic).

---

## 🔄 SpecKit Lifecycle: The Rigid Flow

`1. CONSTITUTION` (Rules) $\rightarrow$ `2. SPECIFY` (Drafting) $\leftrightarrow$ `3. CLARIFY` (**BA Loop**)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ↓
`[ QUALITY GATE: 100% CLARITY ]`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ↓
`4. PLAN` (Architecture) $\rightarrow$ `5. TASKS` (WBS) $\rightarrow$ `6. IMPLEMENT` (Code)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ↓
`7. CHECKLIST` (Validation) $\rightarrow$ `8. ANALYZE` (Optimization)

---

## 📁 Folder Structure: The "Project Brain"

<div class="columns">
<div>

### **Infrastructure & Logic**
- **`.github/`**:
  - `agents/`: Role & Permission config.
  - `prompts/`: Core Instructions.
- **`.specify/`**:
  - `memory/`: Constitution (Project DNA).
  - `templates/`: Global Standards.
  - `scripts/`: Automation Engines.

</div>
<div>

### **Artifacts & Delivery**
- **`specs/`**:
  - `NNN-feature/`: `spec.md`, `plan.md`, `tasks.md`.
- **`barista/`**:
  - `app/`, `components/`: Source Code.
  - `lib/`, `cypress/`: Logic & E2E Tests.

</div>
</div>

---

## 🎭 Role Transformation: The New Synergy

| Role | From (Traditional) | To (SpecKit Era) |
| :--- | :--- | :--- |
| **BA / PO** | Writing user stories | **Logic Architect** |
| **Developer** | Manual implementation | **AI Auditor & Pattern Designer** |
| **Architect** | High-level diagramming | **Constitution Master** |
| **Tester** | Finding bugs post-dev | **Requirement Validator** |
| **PM / SM** | Tracking manual tickets | **Workflow Orchestrator** |

---

## 🚀 Upskilling: BA / PO / PM <span class="badge">Intent Architects</span>

### **The Transformation**
- **New Skill**: **Structured Logic Specification.** Designing requirements in machine-readable formats (Markdown + Strict AC).
- **Mastering the Loop**: Proactively interacting with `clarify.agent` to eliminate 100% of ambiguity before planning.
- **Domain Focus**: Dedicating 80% of effort to business logic and UX strategy rather than repetitive manual documentation.
- **Logic Auditing**: Must learn to read `plan.md`. While BA/PO don't need to code, you must be able to verify that the technical architecture supports 100% of your business rules.

> **Action**: Master the structure of `spec.md` and `research.md`.

---

## 🚀 Upskilling: Developer / Architect <span class="badge">Pattern Masters</span>

### **The Transformation**
- **New Skill**: **AI Code Auditing.** Shifting from "writing code" to "reviewing architectural alignment" and guiding AI via `templates/`.
- **Infrastructure as Code**: Managing automation scripts and agent configurations to optimize the production pipeline.
- **Complex Problem Solving**: Focusing on critical edge cases and architectural integrity that AI cannot autonomously resolve.

> **Action**: Design the `constitution.md` and refine agent `prompts/`.

---

## 🚀 Upskilling: Tester / QA <span class="badge">Quality Guardians</span>

### **The Transformation**
- **New Skill**: **Shift-Left Validation.** Defining Acceptance Criteria (AC) within the Spec to allow AI to auto-generate test scenarios.
- **Automated Gatekeeping**: Leveraging `checklist.agent` to enforce quality standards across all artifacts (Spec/Plan/Code).
- **Holistic Quality**: Monitoring the structural consistency between Specifications and Implementation rather than just UI bugs.

> **Action**: Define quality benchmarks in `checklist-template.md`.

---

## 🚀 Upskilling: Scrum Master / Management <span class="badge">Orchestrators</span>

### **The Transformation**
- **New Skill**: **Agentic Workflow Management.** Visualizing artifact flow between directories to identify bottlenecks.
- **Data-Driven Leadership**: Using `analyze.agent` to evaluate project health (Spec complexity, implementation velocity).
- **Process Optimization**: Ensuring the entire team respects "Quality Gates" and the "Project Constitution."

> **Action**: Orchestrate `taskstoissues.agent` for seamless GitHub/Jira sync.
---

## 🚀 Upskilling: DevOps Engineer <span class="badge">AI Pipeline Engineering</span>

### **The Transformation**
- **New Skill**: **Bash & Scripting Automation.** Maintaining the `.specify/scripts/bash/` folder. You ensure the "glue" between agents and the local environment is seamless.
- **Integration Management:**: Configuring `.specify/integrations/` for CI/CD, LLM providers (API keys/models), and IDE settings.
- **Environment Standardization:**: Ensuring every developer has the same "Brain" (Agent configs) in their local environment.

> **Action**: Master the automation within `.specify/scripts/bash/` and `.specify/integrations/.`
---

## 🎯 Final Takeaways

1. **Spec is King**: Everything begins and ends with the Specification.
2. **Architecture-First**: No implementation is allowed without a validated Plan.
3. **Roles Evolution**: We don't code less; we **think more strategically**.
4. **Traceability**: Project folders map 1:1 with human intent and AI execution.

---

# 🎓 Q&A
**SpecKit: Building with Confidence and Absolute Precision.**