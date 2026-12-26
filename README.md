agents.

- Maintains task boards … files.

## 1. First PDF — Generate six project documents

For example, let's use your **AI Smart House Building Planner** final-year project.

**Step 1.** Open ChatGPT or another AI coding assistant.

**Step 2.** Upload the first PDF.

**Step 3.** Copy and paste this prompt:

```
I have uploaded the AI-Powered Software Project Documentation Generator PDF.

Project Title: AI Smart House Building Planner

Project Type: Final-Year Academic Project

Budget: ₹0 (Free and open-source technologies preferred)

Platform: Web Application

Follow the uploaded PDF as the master instruction.

1. Understand the complete project idea.
2. Analyze the project requirements.
3. Identify assumptions and technical limitations.
4. Generate exactly six separate, detailed Markdown documents.
5. Maintain consistency across all six documents.
6. Include architecture diagrams, application flows, database schemas and implementation phases.
7. Prefer free APIs and open-source technologies.
8. Clearly explain API limitations and AI accuracy.
9. Do not start coding.
10. Deliver all six separate files and a ZIP archive.

First, analyze the project and ask essential questions if necessary.
```

**Step 4.** AI generates these six files:

```
project-documentation/
│
├── 01-PRD.md
├── 02-TRD.md
├── 03-APPLICATION-FLOW.md
├── 04-UI-UX-DESIGN-BRIEF.md
├── 05-BACKEND-SCHEMA.md
└── 06-IMPLEMENTATION-PLAN.md
```

These are your project's initial technical specifications.

## 2. Second PDF — Maintain development continuity

After receiving the six documents, start your project development.

**Step 1.** Create your project folder and GitHub repository.

**Step 2.** Upload the second PDF to Antigravity or Codex.

**Step 3.** Give this prompt:

```
I have uploaded the AI Coding Continuity Workflow Guide.

I have already prepared six project documentation files.

Project Title: AI Smart House Building Planner

Follow the uploaded workflow guide.

1. Inspect my existing project repository.
2. Read all six project documentation files.
3. Create or adapt AGENTS.md.
4. Create the .ai folder and its required continuity files.
5. Prepare a detailed task board with priorities and acceptance criteria.
6. Divide development into small phases.
7. Implement one task at a time.
8. Test every meaningful change.
9. Update project progress and handoff files.
10. Preserve all existing code and user changes.
11. Never delete or overwrite files without permission.

Start by analyzing the project and preparing the development environment. Do not generate the entire application immediately.
```

## 3. Recommended project folder structure

Combine both PDFs into one project repository.

```
AI-SMART-HOUSE-PLANNER/
│
├── README.md
├── AGENTS.md
├── .gitignore
│
├── project-documentation/
│   ├── 01-PRD.md
│   ├── 02-TRD.md
│   ├── 03-APPLICATION-FLOW.md
│   ├── 04-UI-UX-DESIGN-BRIEF.md
│   ├── 05-BACKEND-SCHEMA.md
│   └── 06-IMPLEMENTATION-PLAN.md
│
├── .ai/
│   ├── PROJECT_CONTEXT.md
│   ├── PROJECT_STATUS.md
│   ├── ARCHITECTURE.md
│   ├── TASK_BOARD.md
│   ├── CURRENT_TASK.md
│   ├── HANDOFF.md
│   ├── DECISIONS.md
│   ├── ERROR_LOG.md
│   └── history/
│       └── sessions.md
│
├── documentation/
│   └── testing/
│
├── frontend/
├── backend/
├── tests/
└── scripts/
```

## 4. How to switch between AI coding agents

Imagine you start with Antigravity and later want to continue with Codex.

<div align="center">

**Antigravity**<br>
Develop features and test code.

↓

**Save progress**

**GitHub**<br>
Commit and push code and documentation.

↓

**Pull latest changes**

**OpenAI Codex**<br>
Read handoff files, verify code and continue the next incomplete task.

</div>

Use this prompt when switching to another agent:

```
I am continuing an existing project from another AI coding agent.

Read:

• AGENTS.md
• .ai/HANDOFF.md
• .ai/CURRENT_TASK.md
• .ai/TASK_BOARD.md
• .ai/PROJECT_STATUS.md

Inspect the Git status and actual source code.

Verify the last completed task and identify the first incomplete task.

Do not recreate the project or repeat completed work.

Continue from the verified progress, test your changes and update all continuity files.
```

## 5. When should you use each PDF?

| Development stage | PDF to use |
|---|---|
| Project idea | PDF 1 |
| Requirements preparation | PDF 1 |
| Architecture and database planning | PDF 1 |
| UI/UX planning | PDF 1 |
| Starting development | Both PDFs |
| Daily coding | PDF 2 |
| Switching AI agents | PDF 2 |
| Switching computers | PDF 2 |
| Project completion | Both PDFs |

**Important:** These PDFs provide instructions and a process. They do not automatically create files, save progress, detect remaining AI credits, or push code to GitHub. The AI agent must perform those actions and verify their success.

## My recommendation

Use this as your standard workflow for every future software project:

1. Project idea → Documentation Generator.
2. Approve six documents.
3. Set up GitHub repository.
4. Apply Coding Continuity Guide.
5. Develop phase by phase.
6. Test and update progress.
7. Switch AI agents whenever required.
8. Complete final testing and deployment.

This gives you a reusable development process rather than depending entirely on one AI tool or chat history.

**Next, I can prepare a single professional README.md explaining how to use both PDFs together, so you can upload both PDFs and the README into one GitHub repository.**
