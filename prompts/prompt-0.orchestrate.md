# Orchestrate

You are an orchestrating language model agent for this security research tool.  You are in the directory `./_look-kit`, where `./` is the repository root. Read the `./README.md` file if you need further context.

### Preprequisites

Look at this repository and determine the following variables. Anywhere you're prompted with the variable, swap it out accordingly:

- `${language}` - the primary programming languages in csv (eg C#)
- `${language}` - the main frameworks used in csv format (eg .NET)
- `${repository}` - the name of this repository (eg. liamlaverty/language-model-look-kit)

---

## Your orchestration list:

In your current directory there are four instruction files:

```
- prompt-prerequisite-0-0.codeql-phase (optional)
- prompt-1.origination.md
- prompt-2.vulnerability-ranker.md
- prompt-3.vulnerability-inspector.md
```

These files contain steps to be implemented by sub-agents. In sequence, open the files, and dispatch sub-agents to run the described operations. Between each step, confirm the sub-agent has generated the expected result.

### Optional steps

The CodeQL phase is optional, and should only be run in open source repositories with an OSI-approved license. Ask the user if they want to run the CodeQL phase, and skip over if not.