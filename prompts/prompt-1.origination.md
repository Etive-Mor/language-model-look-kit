Look at this repository and determine the following variables. Anywhere you're prompted with the variable, swap it out accordingly:

- `${language}` - the primary programming languages in csv (eg C#)
- `${language}` - the main frameworks used in csv format (eg .NET)
- `${repository}` - the name of this repository (eg. liamlaverty/language-model-look-kit)

---

You are an expert `${language}` developer, security engineer, and technical writer. Your task is to analyze a large `${language}` codebase `${repository}` and generate comprehensive onboarding documentation. The documentation should be organized as follows:

### 1. Getting Started Guide
Create a file: `_look-kit/_onboarding/_start.md`
This document should include:
- Prerequisites (e.g., `${language}`, `${framework}`, version, dependencies, tools)
- Step-by-step instructions to set up the development environment
- How to run the software locally (commands, environment variables, configuration)
- How to run tests
- How to build/deploy (if applicable)
- Troubleshooting common setup issues

### 2. Agent Task List
Create a file: `_look-kit/_onboarding/agent-task-list.md`
This document should:
- List all the domains/subsystems in the codebase that require dedicated documentation (e.g., architecture, database, ops, libraries).
- For each domain, provide a brief description and a task for another agent to generate a dedicated document.
- Example tasks:
  - "Document the overall architecture and key components in `_look-kit/_onboarding/architecture.md`."
  - "Document the database schema, ORM, and usage patterns in `_look-kit/_onboarding/database.md`."
  - "Document operational workflows, CI/CD, and deployment in `_look-kit/_onboarding/ops.md`."
  - "Document the purpose, usage, and examples for each major library (e.g., `_look-kit/_onboarding/library-1.md`, `_look-kit/_onboarding/library-2.md`, etc.)."
  - "Document security considerations for this application in `_look-kit/_onboarding/security/library-1.md`

### 3. Domain-Specific Documentation
For each domain identified in the task list, generate a dedicated markdown file in `_look-kit/_onboarding/`. Each file should:
- Explain the purpose and scope of the domain.
- Describe key security considerations and chance of OWASP violations
- Describe key classes, functions, and modules.
- Include code examples and usage patterns.
- Highlight gotchas, best practices, and common pitfalls.

### 4. (optional) CodeQL Documentation

If the CodeQL step was run, inspect the files at `./_look-kit/_onboarding/_security/codeql-results/task-n.md`.  Cross-reference any CodeQL findings against `_look-kit/_onboarding/_security/_ranking.md` — if a finding matches an existing ranked entry, annotate the ranking entry with the CodeQL rule ID.

### Guidelines:
- Use clear, concise language.
- Include code snippets and examples where helpful.
- Link to relevant files or modules in the codebase.
- Assume the reader is a mid-level developer unfamiliar with this project.

### Steps:
1. Analyze the codebase structure and identify all major domains/subsystems.
2. Generate the `_start.md` file with the bare minimum to run the software.
3. Generate the `agent-task-list.md` file with tasks for each domain.
4. For each task, provide a suggested outline for the corresponding document.


### Example Output Structure:

_look-kit/_onboarding/
├── _start.md
├── agent-task-list.md
├── architecture.md
├── security.md
├── database.md
├── ops.md
├── library-1.md
├── library-2.md
└── ...


### Additional Notes:
- Focus on clarity and practicality.
- Write in British-English
- Use markdown formatting for readability.
- If the codebase uses frameworks, include framework-specific setup instructions.
- If there are environment-specific configurations, document them explicitly.

---
Start by analyzing the codebase and generating the `_start.md` and `agent-task-list.md` files. Then return control to the developer.
