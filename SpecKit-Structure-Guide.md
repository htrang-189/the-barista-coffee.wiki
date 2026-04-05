<head></head><header style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; margin: -20px -20px 40px; padding: 40px 20px; box-sizing: border-box; background: linear-gradient(135deg, rgb(102, 126, 234) 0%, rgb(118, 75, 162) 100%) rgb(248, 249, 250); color: white; border-radius: 0px 0px 8px 8px; text-align: center; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif;"><h1 style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box; font-size: 1.8em;">📚 Complete SpecKit Framework Structure &amp; Purpose Guide</h1><div class="subtitle" style="margin: 0px; padding: 0px; box-sizing: border-box; font-size: 1.1em; opacity: 0.95;">AI-Native Specification-Driven Development</div><div class="meta" style="margin: 15px 0px 0px; padding: 0px; box-sizing: border-box; font-size: 0.95em; opacity: 0.9;"><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Last Updated:</strong><span class="Apple-converted-space"> </span>April 5, 2026</p><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Framework:</strong><span class="Apple-converted-space"> </span>SpecKit - AI-Native Specification-Driven Development</p></div></header><div class="container" style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; margin: 0px auto; padding: 20px; box-sizing: border-box; max-width: 1200px; caret-color: rgb(51, 51, 51); color: rgb(51, 51, 51); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; background-color: rgb(248, 249, 250);"><div class="toc" style="margin: 0px 0px 40px; padding: 30px; box-sizing: border-box; background: white; border: 1px solid rgb(224, 224, 224); border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.05) 0px 2px 4px;"><h2 style="margin: 0px 0px 20px; padding: 0px 0px 10px; box-sizing: border-box; color: rgb(102, 126, 234); font-size: 1.5em; border-bottom-width: 3px; border-bottom-style: solid; border-bottom-color: rgb(102, 126, 234);">📖 Table of Contents</h2><ul style="margin: 15px 0px 15px 30px; padding: 0px; box-sizing: border-box; list-style: none; column-width: auto; column-count: 1; gap: 30px;"><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#executive-summary" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Executive Summary</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#specify-directory" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">The .specify/ Directory (Project Brain)</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#structure-folder" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">.specify/ Folder Structure</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#specs-directory" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">specs/ Directory (Artifact Repository)</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#barista-directory" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">barista/ Directory (Implementation)</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#docs-directory" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">docs/ Directory (External Documentation)</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#root-files" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Root Level Files</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#dependency-chain" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Artifact Dependency Chain</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#folder-matrix" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Folder Purpose Matrix</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#access-control" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Access Control &amp; Governance</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#github-integration" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">GitHub Integration Guide</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#initialization" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Initialization Checklist</a></li><li style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box;"><a href="about:srcdoc#quick-start" style="margin: 0px; padding: 0px; box-sizing: border-box; color: rgb(102, 126, 234); text-decoration: none; transition: color 0.3s;">Quick Start: Navigating SpecKit</a></li></ul></div><section id="executive-summary" style="margin: 0px 0px 30px; padding: 20px; box-sizing: border-box; background: white; border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.08) 0px 2px 8px;"><h2 style="margin: 0px 0px 20px; padding: 0px 0px 10px; box-sizing: border-box; color: rgb(102, 126, 234); font-size: 1.5em; border-bottom-width: 3px; border-bottom-style: solid; border-bottom-color: rgb(102, 126, 234);"><span class="emoji" style="margin: 0px 8px 0px 0px; padding: 0px; box-sizing: border-box;">🎯</span>Executive Summary</h2><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;">SpecKit organizes a specification-driven development workflow through a hierarchical folder structure that serves as the<span class="Apple-converted-space"> </span><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">"project brain"</strong>. Every folder has a specific purpose aligned with the development lifecycle:</p><div class="structure-box" style="margin: 15px 0px; padding: 15px; box-sizing: border-box; background: rgb(245, 245, 245); border: 1px solid rgb(221, 221, 221); border-radius: 4px; font-family: Monaco, monospace; font-size: 0.9em; overflow-x: auto; white-space: pre-wrap; overflow-wrap: break-word;">PROJECT_ROOT/
├── .specify/               ← SPECKIT CORE (Project Brain)
├── specs/                  ← ARTIFACT REPOSITORY (Generated specs)
├── barista/                ← IMPLEMENTATION (Application code)
└── docs/                   ← EXTERNAL DOCUMENTATION</div></section><section id="specify-directory" style="margin: 0px 0px 30px; padding: 20px; box-sizing: border-box; background: white; border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.08) 0px 2px 8px;"><h2 style="margin: 0px 0px 20px; padding: 0px 0px 10px; box-sizing: border-box; color: rgb(102, 126, 234); font-size: 1.5em; border-bottom-width: 3px; border-bottom-style: solid; border-bottom-color: rgb(102, 126, 234);"><span class="emoji" style="margin: 0px 8px 0px 0px; padding: 0px; box-sizing: border-box;">📁</span>Part 1: .specify/ Directory (Project Brain)</h2><h3 style="margin: 25px 0px 15px; padding: 0px; box-sizing: border-box; color: rgb(118, 75, 162); font-size: 1.5em;">Location</h3><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><code class="highlight" style="margin: 0px; padding: 0px; box-sizing: border-box; font-family: Monaco, &quot;Courier New&quot;, monospace; font-size: 0.9em; color: rgb(214, 51, 132);">/.specify/</code></p><h3 style="margin: 25px 0px 15px; padding: 0px; box-sizing: border-box; color: rgb(118, 75, 162); font-size: 1.5em;">Purpose</h3><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;">Central governance, templates, scripts, and knowledge repository</p><div class="grid-2" style="margin: 20px 0px; padding: 0px; box-sizing: border-box; display: grid; grid-template-columns: 1fr; gap: 20px;"><div class="card" style="margin: 0px; padding: 20px; box-sizing: border-box; background: rgb(249, 249, 249); border: 1px solid rgb(224, 224, 224); border-radius: 8px;"><h4 style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box; color: rgb(85, 85, 85); font-size: 1.2em;">Owner</h4><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;">All team members (BA/PO, Dev, QA)</p></div><div class="card" style="margin: 0px; padding: 20px; box-sizing: border-box; background: rgb(249, 249, 249); border: 1px solid rgb(224, 224, 224); border-radius: 8px;"><h4 style="margin: 0px 0px 10px; padding: 0px; box-sizing: border-box; color: rgb(85, 85, 85); font-size: 1.2em;">Access</h4><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;">Version-controlled, team-shared</p></div></div></section><section id="structure-folder" style="margin: 0px 0px 30px; padding: 20px; box-sizing: border-box; background: white; border-radius: 8px; box-shadow: rgba(0, 0, 0, 0.08) 0px 2px 8px;"><h2 style="margin: 0px 0px 20px; padding: 0px 0px 10px; box-sizing: border-box; color: rgb(102, 126, 234); font-size: 1.5em; border-bottom-width: 3px; border-bottom-style: solid; border-bottom-color: rgb(102, 126, 234);"><span class="emoji" style="margin: 0px 8px 0px 0px; padding: 0px; box-sizing: border-box;">🧠</span>.specify/ Folder Structure</h2><h3 style="margin: 25px 0px 15px; padding: 0px; box-sizing: border-box; color: rgb(118, 75, 162); font-size: 1.5em;">1. memory/ Folder</h3><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Path:</strong><span class="Apple-converted-space"> </span><code style="margin: 0px; padding: 0px; box-sizing: border-box; font-family: Monaco, &quot;Courier New&quot;, monospace; font-size: 0.9em; color: rgb(214, 51, 132);">/.specify/memory/</code></p><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Purpose:</strong><span class="Apple-converted-space"> </span>Persistent project knowledge base</p>
File | Purpose | Owner | Update Frequency
-- | -- | -- | --
constitution.md | Project principles, values, tech constraints | Product Lead | Upon project changes

</section></div><footer style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; margin: 40px -20px 0px; padding: 30px 20px; box-sizing: border-box; background: rgb(51, 51, 51); color: white; text-align: center; border-radius: 8px 8px 0px 0px; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif;"><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Document Version:</strong><span class="Apple-converted-space"> </span>1.0</p><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Last Updated:</strong><span class="Apple-converted-space"> </span>April 5, 2026</p><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Framework:</strong><span class="Apple-converted-space"> </span>SpecKit v1.0</p><p style="margin: 0px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8;"><strong style="margin: 0px; padding: 0px; box-sizing: border-box;">Maintainer:</strong><span class="Apple-converted-space"> </span>Solution Architecture Team</p><p style="margin: 20px 0px 15px; padding: 0px; box-sizing: border-box; line-height: 1.8; opacity: 0.8;">Generated from SPECKIT_STRUCTURE_GUIDE.md</p></footer>📚 Complete SpecKit Framework Structure & Purpose Guide
AI-Native Specification-Driven Development
Last Updated: April 5, 2026

Framework: SpecKit - AI-Native Specification-Driven Development

📖 Table of Contents

[Executive Summary](about:srcdoc#executive-summary)
[The .specify/ Directory (Project Brain)](about:srcdoc#specify-directory)
[.specify/ Folder Structure](about:srcdoc#structure-folder)
[specs/ Directory (Artifact Repository)](about:srcdoc#specs-directory)
[barista/ Directory (Implementation)](about:srcdoc#barista-directory)
[docs/ Directory (External Documentation)](about:srcdoc#docs-directory)
[Root Level Files](about:srcdoc#root-files)
[Artifact Dependency Chain](about:srcdoc#dependency-chain)
[Folder Purpose Matrix](about:srcdoc#folder-matrix)
[Access Control & Governance](about:srcdoc#access-control)
[GitHub Integration Guide](about:srcdoc#github-integration)
[Initialization Checklist](about:srcdoc#initialization)
[Quick Start: Navigating SpecKit](about:srcdoc#quick-start)
🎯Executive Summary

SpecKit organizes a specification-driven development workflow through a hierarchical folder structure that serves as the "project brain". Every folder has a specific purpose aligned with the development lifecycle:

PROJECT_ROOT/
├── .specify/               ← SPECKIT CORE (Project Brain)
├── specs/                  ← ARTIFACT REPOSITORY (Generated specs)
├── barista/                ← IMPLEMENTATION (Application code)
└── docs/                   ← EXTERNAL DOCUMENTATION
📁Part 1: .specify/ Directory (Project Brain)

Location

/.specify/

Purpose

Central governance, templates, scripts, and knowledge repository

Owner

All team members (BA/PO, Dev, QA)

Access

Version-controlled, team-shared

🧠.specify/ Folder Structure

1. memory/ Folder

Path: /.specify/memory/

Purpose: Persistent project knowledge base

File	Purpose	Owner	Update Frequency
constitution.md	Project principles, values, tech constraints	Product Lead	Upon project changes
Contents of constitution.md

📋 Project Values: Core principles guiding decisions
🔧 Technical Constraints: Tech stack rules, performance requirements
🎯 Architecture Patterns: Approved design patterns, anti-patterns
⚖️ Governance Rules: Code review standards, testing requirements
🛡️ Security Policies: Data protection, compliance requirements
Example

# Project Constitution

## Values
- Clarity before speed
- User-centric design
- Security by default

## Technical Constraints
- Framework: Next.js 16+
- Database: PostgreSQL
- API: REST + GraphQL

## Governance
- All specs require 100% clarity gate
- Test coverage: minimum 80%
- Code review: 2+ approvals required
2. templates/ Folder

Path: /.specify/templates/

Purpose: Standardized markdown templates for consistent artifact generation

Template	Purpose	Used By	Format
spec-template.md	User story structure, acceptance criteria format	SPECIFY agent	Markdown
plan-template.md	Architecture, tech stack, project structure	PLAN agent	Markdown
tasks-template.md	Task orchestration, phase organization	TASKS agent	Markdown
3. scripts/bash/ Folder

Path: /.specify/scripts/bash/

Purpose: Automation and orchestration scripts for agent coordination

Script	Purpose	Function
check-prerequisites.sh	Pre-flight validation	Validates dependencies, checks project readiness
setup-plan.sh	Initialize planning phase	Creates directory structure, validates spec
create-new-feature.sh	Feature scaffold generator	Generates new feature folder structure
4. integrations/ Folder

Path: /.specify/integrations/

Purpose: External tool connectors and configuration

Integration	Purpose	Configuration
GitHub	PR templates, branch rules, automation	.github/ config
CI/CD	Build pipeline, deployment hooks	workflows/, build triggers
IDE	VSCode settings, editor configuration	.vscode/settings.json
📊Part 2: specs/ Directory (Artifact Repository)

Location & Purpose

Location: /specs/

Purpose: Centralized repository for all generated specifications

Generated By: SPECIFY, PLAN, TASKS agents

Structure

specs/
├── 001-main-menu-page/
│   ├── spec.md
│   ├── research.md
│   ├── plan.md
│   ├── data-model.md
│   ├── quickstart.md
│   ├── contracts/
│   │   ├── api-contracts.md
│   │   ├── data-contracts.md
│   │   └── test-requirements.md
│   └── tasks.md
├── 002-checkout-page/
└── 003-order-tracking/
Feature Folder Naming Convention

Format: NNN-feature-name/
Example: 001-main-menu-page, 002-checkout-page
Rationale: Sequential numbering + kebab-case for consistency
Key Files in Each Feature Folder

File	Phase	Purpose	Owner
spec.md	SPECIFY	User stories, acceptance criteria	BA/PO
plan.md	PLAN	Architecture, design decisions	Solution Architect
tasks.md	TASKS	Implementation tasks, dependencies	Project Manager
🚀Part 3: barista/ Directory (Implementation)

Location & Purpose

Location: /barista/

Purpose: Actual application source code and infrastructure

Generated By: IMPLEMENT agent (based on tasks.md)

Structure

barista/
├── app/                      ← Next.js App Router
│   ├── api/                  → REST API routes
│   ├── checkout/page.tsx     → Checkout page
│   ├── menu/page.tsx         → Menu listing page
│   └── page.tsx              → Homepage
├── components/               ← React Components
│   ├── checkout/
│   ├── menu/
│   └── common/
├── lib/                      ← Utilities & Libraries
│   ├── api/
│   └── checkout-validation.ts
├── store/                    ← State Management (Zustand)
├── cypress/                  ← E2E Tests
├── next.config.ts
├── package.json
└── netlify.toml
Key Subfolders

app/ (Next.js App Router)

Houses all pages and API routes. Organized by feature/page.

components/ (React Components)

Organized by feature. common/ contains reusable components.

lib/ (Utilities)

API client initialization, validation logic, helper functions.

store/ (State Management)

Zustand store for cart state and application state.

📖Part 4: docs/ Directory (External Documentation)

Location & Purpose

Location: /docs/ (root level or barista/)

Purpose: User-facing and team documentation

Owner: Technical Writer / Developer

Contents

Document	Purpose	Audience
DOCUMENTATION.md	Complete API reference, setup guide	Developers, Consumers
LAUNCH_CHECKLIST.md	Pre-launch validation checklist	QA, DevOps
DEPLOYMENT_GUIDE.md	Deployment instructions	DevOps Engineers
🔗Part 5: Root Level Files (Project Configuration)

PROJECT_ROOT/
├── .specify/                ← Core governance
├── .github/                 ← GitHub configuration
├── .gitignore
├── .env.local
├── .env.production
├── plan.md
├── tasks.md
├── SpecKit_Research_Core.md
├── SPECKIT_STRUCTURE_GUIDE.md
├── README.md
├── package.json
└── tsconfig.json
🎯Part 6: Artifact Dependency Chain

How SpecKit Structures Flow Through Folders


LIFECYCLE FLOW
═════════════════════════════════════════════════════════════════

1️⃣ SPECIFY PHASE
   Input:  User description (BA/PO conversation)
   Output: /specs/001-feature/spec.md + research.md
   Validation Gate: Constitution compliance

2️⃣ PLAN PHASE
   Input:  /specs/001-feature/spec.md (validated)
   Output: /specs/001-feature/plan.md + data-model.md + contracts/
   Validation Gate: Architecture review

3️⃣ TASKS PHASE
   Input:  /specs/001-feature/plan.md (approved)
   Output: /specs/001-feature/tasks.md (ordered + dependencies)
   Task Properties: [P] markers for parallel execution

4️⃣ IMPLEMENT PHASE
   Input:  /specs/001-feature/tasks.md (complete)
   Output: Code generated in /barista/ folder
   Code Locations:
   - Source Code: app/, components/, lib/ subdirectories
   - Tests: cypress/ directory
   - Docs: DOCUMENTATION.md at root
   - Config: netlify.toml, next.config.ts

═════════════════════════════════════════════════════════════════
            
Traceability Matrix: Spec → Code Mapping


/specs/001-feature/spec.md (User Story)
    ↓
/specs/001-feature/plan.md (Architecture Decision → Why)
    ↓
/specs/001-feature/contracts/api-contracts.md (API Design)
    ↓
/specs/001-feature/tasks.md (Task: "Implement GET /api/users")
    ↓
/barista/app/api/users/route.ts (Actual Implementation)
    ↓
/barista/cypress/e2e/user-api.cy.ts (Test from Acceptance Criteria)
            
📊Part 7: Folder Purpose Matrix

Complete Reference Table

Folder	Purpose	Lifecycle Phase	Owner
.specify/memory/	Constitutional governance	All phases	Product Lead
.specify/templates/	Template standards	Setup	Tech Lead
.specify/scripts/bash/	Automation orchestration	All phases	DevOps
specs/[NNN]/	Specification artifacts	Specify-Plan-Tasks	BA/PO, Arch, Dev
barista/app/	Pages and API routes	Implement	Backend Dev
barista/cypress/	End-to-end tests	Test & Validate	QA Engineer
🔐Part 8: Access Control & Governance

Folder Access by Role

Folder	BA/PO	Developer	QA/Tester	DevOps	Solution Architect
.specify/memory/	✅ Review	🔒 Read	✅ Review	✅ Read	✅ Admin
.specify/	✅ Collaborate	✅ Collaborate	✅ Read	✅ Admin	✅ Admin
specs/	✅ Create	✅ Review	✅ Review	🔒 Read	✅ Admin
barista/	🔒 View	✅ Write	🔒 View	🔒 View	✅ Review
Legend: ✅ Full Access | 🔒 Restricted | ✅ Admin = Full admin rights

🚀Part 9: GitHub Integration Guide

How SpecKit Folders Map to GitHub


GitHub Repository: the-barista-coffee
├── .github/
│   ├── workflows/        ← CI/CD automation
│   ├── ISSUE_TEMPLATE/   ← Issue templates
│   └── prompts/          ← Agent prompts
├── .specify/             ← Protected: Review required on changes
├── specs/                ← Main branch only, PR required
└── barista/              ← Feature branches, PR reviews
            
GitHub Branch Strategy


main (master branch)
├─ Protected: All changes via PR
├─ .specify/ changes: Admin review only
├─ specs/ changes: Automatic (agent-generated)
└─ barista/ changes: Code review required

feature/NNN-feature-name (feature branches)
├─ Created per feature
├─ One-to-one mapping with /specs/NNN-feature-name/
└─ Merged via PR to main after approval
            
📋Part 10: Initialization Checklist

Setting Up SpecKit Folder Structure

# 1. Initialize .specify/ directory
$ mkdir -p .specify/{memory,templates,scripts/bash,integrations}

# 2. Create constitution.md (foundational)
$ cp .specify/templates/constitution-template.md .specify/memory/constitution.md

# 3. Create specs/ directory
$ mkdir -p specs

# 4. Create barista/ application directory (if new project)
$ mkdir -p barista/{app,components,lib,store,cypress/e2e}

# 5. Create docs/ for documentation
$ mkdir -p docs

# 6. Version control all folders
$ git add .specify/ specs/ barista/ docs/
$ git commit -m "chore: initialize SpecKit folder structure"
🎓Quick Start: Navigating SpecKit

❓ "Where do I find the project rules?"

Answer: /.specify/memory/constitution.md

❓ "Where should I document my feature spec?"

Answer: /specs/[###-feature-name]/spec.md

❓ "Where is the API implementation?"

Answer: /barista/app/api/[endpoint]/route.ts

❓ "Where are the E2E tests?"

Answer: /barista/cypress/e2e/

❓ "Where is the deployment config?"

Answer: /barista/netlify.toml or .specify/integrations/

❓ "Where are the architecture decisions documented?"

Answer: /specs/[###-feature-name]/plan.md

✅Summary: SpecKit Folder Purpose at a Glance

Folder	What	Why	When
.specify/memory/	Constitution & governance	Source of truth for project rules	Once at start
.specify/templates/	Standard formats	Consistency across all artifacts	Per project setup
.specify/scripts/	Automation	Orchestrate agent execution	Per agent invocation
specs/[NNN]/	Feature specifications	Complete feature documentation	Per feature lifecycle
barista/	Application code	Actual implementation	Per development sprint
docs/	User-facing docs	Maintain documentation	Post-implementation
Document Version: 1.0

Last Updated: April 5, 2026

Framework: SpecKit v1.0

Maintainer: Solution Architecture Team

Generated from SPECKIT_STRUCTURE_GUIDE.md