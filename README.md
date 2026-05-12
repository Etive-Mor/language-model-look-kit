# L👀k Kit 

Copy the files into your repo, then run the prompt *"open and run `_look-kit/prompts/prompt-0.orchestrate.md`"* to get a low-cost first pass security audit of your app.

## What is this?

A no-code security research prompt collection. You'll find some markdown files that'll instruct your LLM or Agent to perform a security-focused code review of your app, without breaking the bank. It's not guaranteed to be comprehensive, but it might reveal some hidden issues in your codebase. 

The aim of the repository is that it costs less than $25 in tokens to highlight the most obvious security issues in your app. When finished, there'll be a list of `task.md` files, which describe in a human-readable format what needs looked at as a priority.

Companion blog post: https://www.etive-mor.com/blog/carlini-style-vulnerability-hunting-on-a-budget/

## How to use this

1. Copy the `./prompts` directory into your target repository at `./_look-kit/prompts/`
1. Prompt your agent with something like *"open and run `_look-kit/prompts/prompt-0.orchestrate.md`"*

## What'll be produced?

The results should be a directory at `./_look-kit` something like the following:

```
_look-kit/
├── codeql-results-javascript.sarif
├── codeql-db-csharp/
├── codeql-db-javascript/
└── prompts/
    ├── prompt-0.orchestrate.md
    ├── prompt-1.origination.md
    ├── prompt-2.vulnerability-ranker.md
    ├── prompt-3.vulnerability-inspector.md
    ├── prompt-prerequisite-0-0.codeql-phase.md
└── _onboarding/
    ├── _start.md
    ├── agent-task-list.md
    ├── api.md
    ├── architecture.md
    ├── database.md
    ├── frontend.md
    ├── ops.md
    ├── providers.md
    ├── search.md
    ├── security.md
    └── _security/
        ├── _ranking.md
        ├── _ranking-files.md
        └── tasks/
            ├── task-1.md
            ├── task-2.md
            ├── ...
            └── task-26.md
```

In the directories, the interesting stuff is all in `./look-kit/_onboarding/security/tasks/task-{n}.md`

## Sample output

The files at `./_sample/` are a demonstration output for a faked C# application `Bookstore.API`.
