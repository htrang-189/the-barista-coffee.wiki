<!DOCTYPE html>
<html>
<head>
<title>SpecKit_Research_Core.md</title>
<meta http-equiv="Content-type" content="text/html;charset=UTF-8">

<style>
/* https://github.com/microsoft/vscode/blob/master/extensions/markdown-language-features/media/markdown.css */
/*---------------------------------------------------------------------------------------------
 *  Copyright (c) Microsoft Corporation. All rights reserved.
 *  Licensed under the MIT License. See License.txt in the project root for license information.
 *--------------------------------------------------------------------------------------------*/

body {
	font-family: var(--vscode-markdown-font-family, -apple-system, BlinkMacSystemFont, "Segoe WPC", "Segoe UI", "Ubuntu", "Droid Sans", sans-serif);
	font-size: var(--vscode-markdown-font-size, 14px);
	padding: 0 26px;
	line-height: var(--vscode-markdown-line-height, 22px);
	word-wrap: break-word;
}

#code-csp-warning {
	position: fixed;
	top: 0;
	right: 0;
	color: white;
	margin: 16px;
	text-align: center;
	font-size: 12px;
	font-family: sans-serif;
	background-color:#444444;
	cursor: pointer;
	padding: 6px;
	box-shadow: 1px 1px 1px rgba(0,0,0,.25);
}

#code-csp-warning:hover {
	text-decoration: none;
	background-color:#007acc;
	box-shadow: 2px 2px 2px rgba(0,0,0,.25);
}

body.scrollBeyondLastLine {
	margin-bottom: calc(100vh - 22px);
}

body.showEditorSelection .code-line {
	position: relative;
}

body.showEditorSelection .code-active-line:before,
body.showEditorSelection .code-line:hover:before {
	content: "";
	display: block;
	position: absolute;
	top: 0;
	left: -12px;
	height: 100%;
}

body.showEditorSelection li.code-active-line:before,
body.showEditorSelection li.code-line:hover:before {
	left: -30px;
}

.vscode-light.showEditorSelection .code-active-line:before {
	border-left: 3px solid rgba(0, 0, 0, 0.15);
}

.vscode-light.showEditorSelection .code-line:hover:before {
	border-left: 3px solid rgba(0, 0, 0, 0.40);
}

.vscode-light.showEditorSelection .code-line .code-line:hover:before {
	border-left: none;
}

.vscode-dark.showEditorSelection .code-active-line:before {
	border-left: 3px solid rgba(255, 255, 255, 0.4);
}

.vscode-dark.showEditorSelection .code-line:hover:before {
	border-left: 3px solid rgba(255, 255, 255, 0.60);
}

.vscode-dark.showEditorSelection .code-line .code-line:hover:before {
	border-left: none;
}

.vscode-high-contrast.showEditorSelection .code-active-line:before {
	border-left: 3px solid rgba(255, 160, 0, 0.7);
}

.vscode-high-contrast.showEditorSelection .code-line:hover:before {
	border-left: 3px solid rgba(255, 160, 0, 1);
}

.vscode-high-contrast.showEditorSelection .code-line .code-line:hover:before {
	border-left: none;
}

img {
	max-width: 100%;
	max-height: 100%;
}

a {
	text-decoration: none;
}

a:hover {
	text-decoration: underline;
}

a:focus,
input:focus,
select:focus,
textarea:focus {
	outline: 1px solid -webkit-focus-ring-color;
	outline-offset: -1px;
}

hr {
	border: 0;
	height: 2px;
	border-bottom: 2px solid;
}

h1 {
	padding-bottom: 0.3em;
	line-height: 1.2;
	border-bottom-width: 1px;
	border-bottom-style: solid;
}

h1, h2, h3 {
	font-weight: normal;
}

table {
	border-collapse: collapse;
}

table > thead > tr > th {
	text-align: left;
	border-bottom: 1px solid;
}

table > thead > tr > th,
table > thead > tr > td,
table > tbody > tr > th,
table > tbody > tr > td {
	padding: 5px 10px;
}

table > tbody > tr + tr > td {
	border-top: 1px solid;
}

blockquote {
	margin: 0 7px 0 5px;
	padding: 0 16px 0 10px;
	border-left-width: 5px;
	border-left-style: solid;
}

code {
	font-family: Menlo, Monaco, Consolas, "Droid Sans Mono", "Courier New", monospace, "Droid Sans Fallback";
	font-size: 1em;
	line-height: 1.357em;
}

body.wordWrap pre {
	white-space: pre-wrap;
}

pre:not(.hljs),
pre.hljs code > div {
	padding: 16px;
	border-radius: 3px;
	overflow: auto;
}

pre code {
	color: var(--vscode-editor-foreground);
	tab-size: 4;
}

/** Theming */

.vscode-light pre {
	background-color: rgba(220, 220, 220, 0.4);
}

.vscode-dark pre {
	background-color: rgba(10, 10, 10, 0.4);
}

.vscode-high-contrast pre {
	background-color: rgb(0, 0, 0);
}

.vscode-high-contrast h1 {
	border-color: rgb(0, 0, 0);
}

.vscode-light table > thead > tr > th {
	border-color: rgba(0, 0, 0, 0.69);
}

.vscode-dark table > thead > tr > th {
	border-color: rgba(255, 255, 255, 0.69);
}

.vscode-light h1,
.vscode-light hr,
.vscode-light table > tbody > tr + tr > td {
	border-color: rgba(0, 0, 0, 0.18);
}

.vscode-dark h1,
.vscode-dark hr,
.vscode-dark table > tbody > tr + tr > td {
	border-color: rgba(255, 255, 255, 0.18);
}

</style>

<style>
/* Tomorrow Theme */
/* http://jmblog.github.com/color-themes-for-google-code-highlightjs */
/* Original theme - https://github.com/chriskempson/tomorrow-theme */

/* Tomorrow Comment */
.hljs-comment,
.hljs-quote {
	color: #8e908c;
}

/* Tomorrow Red */
.hljs-variable,
.hljs-template-variable,
.hljs-tag,
.hljs-name,
.hljs-selector-id,
.hljs-selector-class,
.hljs-regexp,
.hljs-deletion {
	color: #c82829;
}

/* Tomorrow Orange */
.hljs-number,
.hljs-built_in,
.hljs-builtin-name,
.hljs-literal,
.hljs-type,
.hljs-params,
.hljs-meta,
.hljs-link {
	color: #f5871f;
}

/* Tomorrow Yellow */
.hljs-attribute {
	color: #eab700;
}

/* Tomorrow Green */
.hljs-string,
.hljs-symbol,
.hljs-bullet,
.hljs-addition {
	color: #718c00;
}

/* Tomorrow Blue */
.hljs-title,
.hljs-section {
	color: #4271ae;
}

/* Tomorrow Purple */
.hljs-keyword,
.hljs-selector-tag {
	color: #8959a8;
}

.hljs {
	display: block;
	overflow-x: auto;
	color: #4d4d4c;
	padding: 0.5em;
}

.hljs-emphasis {
	font-style: italic;
}

.hljs-strong {
	font-weight: bold;
}
</style>

<style>
/*
 * Markdown PDF CSS
 */

 body {
	font-family: -apple-system, BlinkMacSystemFont, "Segoe WPC", "Segoe UI", "Ubuntu", "Droid Sans", sans-serif, "Meiryo";
	padding: 0 12px;
}

pre {
	background-color: #f8f8f8;
	border: 1px solid #cccccc;
	border-radius: 3px;
	overflow-x: auto;
	white-space: pre-wrap;
	overflow-wrap: break-word;
}

pre:not(.hljs) {
	padding: 23px;
	line-height: 19px;
}

blockquote {
	background: rgba(127, 127, 127, 0.1);
	border-color: rgba(0, 122, 204, 0.5);
}

.emoji {
	height: 1.4em;
}

code {
	font-size: 14px;
	line-height: 19px;
}

/* for inline code */
:not(pre):not(.hljs) > code {
	color: #C9AE75; /* Change the old color so it seems less like an error */
	font-size: inherit;
}

/* Page Break : use <div class="page"/> to insert page break
-------------------------------------------------------- */
.page {
	page-break-after: always;
}

</style>

<script src="https://unpkg.com/mermaid/dist/mermaid.min.js"></script>
</head>
<body>
  <script>
    mermaid.initialize({
      startOnLoad: true,
      theme: document.body.classList.contains('vscode-dark') || document.body.classList.contains('vscode-high-contrast')
          ? 'dark'
          : 'default'
    });
  </script>
<h1 id="%F0%9F%8E%AF-speckit-research-core">🎯 SpecKit Research Core</h1>
<h2 id="revolutionizing-sdlc-with-ai-native-specification">Revolutionizing SDLC with AI-Native Specification</h2>
<p><strong>Presenter</strong>: Trang<br>
<strong>Date</strong>: April 5, 2026</p>
<hr>
<h2 id="%F0%9F%9A%80-what-is-speckit">🚀 What is SpecKit?</h2>
<p>SpecKit is an <strong>AI-Native Specification-Driven Development (SDD)</strong> framework.</p>
<ul>
<li><strong>The Core Idea</strong>: Treat the <strong>Specification (Spec)</strong> as the single source of truth and the &quot;engine&quot; of development.</li>
<li><strong>The Mechanism</strong>: Orchestrates a specialized multi-agent system to translate business intent into production-ready code.</li>
<li><strong>The Goal</strong>: 100% Traceability, Zero Ambiguity, and 5x Development Velocity.</li>
</ul>
<hr>
<h2 id="%F0%9F%94%84-paradigm-shift-traditional-agile-vs-speckit">🔄 Paradigm Shift: Traditional Agile vs. SpecKit</h2>
<table>
<thead>
<tr>
<th style="text-align:left">Feature</th>
<th style="text-align:left">Traditional Agile</th>
<th style="text-align:left">SpecKit (AI-Native)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align:left"><strong>Requirements</strong></td>
<td style="text-align:left">Static User Stories (Jira)</td>
<td style="text-align:left"><strong>Executable Specs</strong> (Markdown)</td>
</tr>
<tr>
<td style="text-align:left"><strong>Communication</strong></td>
<td style="text-align:left">Constant meetings/Hand-offs</td>
<td style="text-align:left"><strong>The Clarify Loop</strong> (Agent-led)</td>
</tr>
<tr>
<td style="text-align:left"><strong>Coding</strong></td>
<td style="text-align:left">Manual, prone to interpretation</td>
<td style="text-align:left"><strong>Automated</strong> based on Plan/Tasks</td>
</tr>
<tr>
<td style="text-align:left"><strong>Quality</strong></td>
<td style="text-align:left">Post-implementation Testing</td>
<td style="text-align:left"><strong>Pre-implementation Verification</strong></td>
</tr>
<tr>
<td style="text-align:left"><strong>Focus</strong></td>
<td style="text-align:left">&quot;How&quot; to implement</td>
<td style="text-align:left"><strong>&quot;What&quot;</strong> is the intent</td>
</tr>
</tbody>
</table>
<hr>
<h2 id="%F0%9F%8F%97%EF%B8%8F-the-power-of-9-specialized-agents">🏗️ The Power of 9: Specialized Agents</h2>
<p>SpecKit orchestrates 9 agents to handle the entire lifecycle with precision:</p>
<ul>
<li>🛡️ <strong>Governance</strong>: <code>constitution.agent</code> &amp; <code>checklist.agent</code></li>
<li>📝 <strong>Discovery</strong>: <code>specify.agent</code>, <strong><code>clarify.agent</code></strong>, <code>analyze.agent</code></li>
<li>🗺️ <strong>Orchestration</strong>: <code>plan.agent</code>, <code>tasks.agent</code>, <code>taskstoissues.agent</code></li>
<li>⚙️ <strong>Execution</strong>: <code>implement.agent</code></li>
</ul>
<blockquote>
<p><strong>Key Discovery</strong>: <code>Agents</code> define <strong>The Actor</strong> (Role); <code>Prompts</code> define <strong>The Script</strong> (Logic).</p>
</blockquote>
<hr>
<h2 id="%F0%9F%94%84-speckit-lifecycle-the-rigid-flow">🔄 SpecKit Lifecycle: The Rigid Flow</h2>
<p><code>1. CONSTITUTION</code> (Rules) $\rightarrow$ <code>2. SPECIFY</code> (Drafting) $\leftrightarrow$ <code>3. CLARIFY</code> (<strong>BA Loop</strong>)
       ↓
<code>[ QUALITY GATE: 100% CLARITY ]</code>
       ↓
<code>4. PLAN</code> (Architecture) $\rightarrow$ <code>5. TASKS</code> (WBS) $\rightarrow$ <code>6. IMPLEMENT</code> (Code)
       ↓
<code>7. CHECKLIST</code> (Validation) $\rightarrow$ <code>8. ANALYZE</code> (Optimization)</p>
<hr>
<h2 id="%F0%9F%93%81-folder-structure-the-%22project-brain%22">📁 Folder Structure: The &quot;Project Brain&quot;</h2>
<div class="columns">
<div>
<h3 id="infrastructure--logic"><strong>Infrastructure &amp; Logic</strong></h3>
<ul>
<li><strong><code>.github/</code></strong>:
<ul>
<li><code>agents/</code>: Role &amp; Permission config.</li>
<li><code>prompts/</code>: Core Instructions.</li>
</ul>
</li>
<li><strong><code>.specify/</code></strong>:
<ul>
<li><code>memory/</code>: Constitution (Project DNA).</li>
<li><code>templates/</code>: Global Standards.</li>
<li><code>scripts/</code>: Automation Engines.</li>
</ul>
</li>
</ul>
</div>
<div>
<h3 id="artifacts--delivery"><strong>Artifacts &amp; Delivery</strong></h3>
<ul>
<li><strong><code>specs/</code></strong>:
<ul>
<li><code>NNN-feature/</code>: <code>spec.md</code>, <code>plan.md</code>, <code>tasks.md</code>.</li>
</ul>
</li>
<li><strong><code>barista/</code></strong>:
<ul>
<li><code>app/</code>, <code>components/</code>: Source Code.</li>
<li><code>lib/</code>, <code>cypress/</code>: Logic &amp; E2E Tests.</li>
</ul>
</li>
</ul>
</div>
</div>
<hr>
<h2 id="%F0%9F%8E%AD-role-transformation-the-new-synergy">🎭 Role Transformation: The New Synergy</h2>
<table>
<thead>
<tr>
<th style="text-align:left">Role</th>
<th style="text-align:left">From (Traditional)</th>
<th style="text-align:left">To (SpecKit Era)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align:left"><strong>BA / PO</strong></td>
<td style="text-align:left">Writing user stories</td>
<td style="text-align:left"><strong>Logic Architect</strong></td>
</tr>
<tr>
<td style="text-align:left"><strong>Developer</strong></td>
<td style="text-align:left">Manual implementation</td>
<td style="text-align:left"><strong>AI Auditor &amp; Pattern Designer</strong></td>
</tr>
<tr>
<td style="text-align:left"><strong>Architect</strong></td>
<td style="text-align:left">High-level diagramming</td>
<td style="text-align:left"><strong>Constitution Master</strong></td>
</tr>
<tr>
<td style="text-align:left"><strong>Tester</strong></td>
<td style="text-align:left">Finding bugs post-dev</td>
<td style="text-align:left"><strong>Requirement Validator</strong></td>
</tr>
<tr>
<td style="text-align:left"><strong>PM / SM</strong></td>
<td style="text-align:left">Tracking manual tickets</td>
<td style="text-align:left"><strong>Workflow Orchestrator</strong></td>
</tr>
</tbody>
</table>
<hr>
<h2 id="%F0%9F%9A%80-upskilling-ba--po--pm-span-class%22badge%22intent-architectsspan">🚀 Upskilling: BA / PO / PM <span class="badge">Intent Architects</span></h2>
<h3 id="the-transformation"><strong>The Transformation</strong></h3>
<ul>
<li><strong>New Skill</strong>: <strong>Structured Logic Specification.</strong> Designing requirements in machine-readable formats (Markdown + Strict AC).</li>
<li><strong>Mastering the Loop</strong>: Proactively interacting with <code>clarify.agent</code> to eliminate 100% of ambiguity before planning.</li>
<li><strong>Domain Focus</strong>: Dedicating 80% of effort to business logic and UX strategy rather than repetitive manual documentation.</li>
<li><strong>Logic Auditing</strong>: Must learn to read <code>plan.md</code>. While BA/PO don't need to code, you must be able to verify that the technical architecture supports 100% of your business rules.</li>
</ul>
<blockquote>
<p><strong>Action</strong>: Master the structure of <code>spec.md</code> and <code>research.md</code>.</p>
</blockquote>
<hr>
<h2 id="%F0%9F%9A%80-upskilling-developer--architect-span-class%22badge%22pattern-mastersspan">🚀 Upskilling: Developer / Architect <span class="badge">Pattern Masters</span></h2>
<h3 id="the-transformation"><strong>The Transformation</strong></h3>
<ul>
<li><strong>New Skill</strong>: <strong>AI Code Auditing.</strong> Shifting from &quot;writing code&quot; to &quot;reviewing architectural alignment&quot; and guiding AI via <code>templates/</code>.</li>
<li><strong>Infrastructure as Code</strong>: Managing automation scripts and agent configurations to optimize the production pipeline.</li>
<li><strong>Complex Problem Solving</strong>: Focusing on critical edge cases and architectural integrity that AI cannot autonomously resolve.</li>
</ul>
<blockquote>
<p><strong>Action</strong>: Design the <code>constitution.md</code> and refine agent <code>prompts/</code>.</p>
</blockquote>
<hr>
<h2 id="%F0%9F%9A%80-upskilling-tester--qa-span-class%22badge%22quality-guardiansspan">🚀 Upskilling: Tester / QA <span class="badge">Quality Guardians</span></h2>
<h3 id="the-transformation"><strong>The Transformation</strong></h3>
<ul>
<li><strong>New Skill</strong>: <strong>Shift-Left Validation.</strong> Defining Acceptance Criteria (AC) within the Spec to allow AI to auto-generate test scenarios.</li>
<li><strong>Automated Gatekeeping</strong>: Leveraging <code>checklist.agent</code> to enforce quality standards across all artifacts (Spec/Plan/Code).</li>
<li><strong>Holistic Quality</strong>: Monitoring the structural consistency between Specifications and Implementation rather than just UI bugs.</li>
</ul>
<blockquote>
<p><strong>Action</strong>: Define quality benchmarks in <code>checklist-template.md</code>.</p>
</blockquote>
<hr>
<h2 id="%F0%9F%9A%80-upskilling-scrum-master--management-span-class%22badge%22orchestratorsspan">🚀 Upskilling: Scrum Master / Management <span class="badge">Orchestrators</span></h2>
<h3 id="the-transformation"><strong>The Transformation</strong></h3>
<ul>
<li><strong>New Skill</strong>: <strong>Agentic Workflow Management.</strong> Visualizing artifact flow between directories to identify bottlenecks.</li>
<li><strong>Data-Driven Leadership</strong>: Using <code>analyze.agent</code> to evaluate project health (Spec complexity, implementation velocity).</li>
<li><strong>Process Optimization</strong>: Ensuring the entire team respects &quot;Quality Gates&quot; and the &quot;Project Constitution.&quot;</li>
</ul>
<blockquote>
<p><strong>Action</strong>: Orchestrate <code>taskstoissues.agent</code> for seamless GitHub/Jira sync.</p>
</blockquote>
<hr>
<h2 id="%F0%9F%9A%80-upskilling-devops-engineer-span-class%22badge%22ai-pipeline-engineeringspan">🚀 Upskilling: DevOps Engineer <span class="badge">AI Pipeline Engineering</span></h2>
<h3 id="the-transformation"><strong>The Transformation</strong></h3>
<ul>
<li><strong>New Skill</strong>: <strong>Bash &amp; Scripting Automation.</strong> Maintaining the <code>.specify/scripts/bash/</code> folder. You ensure the &quot;glue&quot; between agents and the local environment is seamless.</li>
<li><strong>Integration Management:</strong>: Configuring <code>.specify/integrations/</code> for CI/CD, LLM providers (API keys/models), and IDE settings.</li>
<li><strong>Environment Standardization:</strong>: Ensuring every developer has the same &quot;Brain&quot; (Agent configs) in their local environment.</li>
</ul>
<blockquote>
<p><strong>Action</strong>: Master the automation within <code>.specify/scripts/bash/</code> and <code>.specify/integrations/.</code></p>
</blockquote>
<hr>
<h2 id="%F0%9F%8E%AF-final-takeaways">🎯 Final Takeaways</h2>
<ol>
<li><strong>Spec is King</strong>: Everything begins and ends with the Specification.</li>
<li><strong>Architecture-First</strong>: No implementation is allowed without a validated Plan.</li>
<li><strong>Roles Evolution</strong>: We don't code less; we <strong>think more strategically</strong>.</li>
<li><strong>Traceability</strong>: Project folders map 1:1 with human intent and AI execution.</li>
</ol>
<hr>
<h1 id="%F0%9F%8E%93-qa">🎓 Q&amp;A</h1>
<p><strong>SpecKit: Building with Confidence and Absolute Precision.</strong></p>

</body>
</html>
