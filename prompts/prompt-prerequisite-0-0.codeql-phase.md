Run CodeQL static analysis across this repository. The machine may not have CodeQL installed — follow the installation steps below before running any analysis.

This is a `${language}` repo targeting `${framework}`. All language families must be analysed.

---

## Phase 0 - check if CodeQL is installed

## Phase 1 — Install CodeQL CLI

Instructions are below, see [the docs here](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/setting-up-the-codeql-cli) as a reference

1. Download the latest CodeQL CLI bundle from the official GitHub release:
   https://github.com/github/codeql-action/releases/latest

   Choose the bundle matching the OS:
   - macOS: `codeql-bundle-osx64.tar.gz`
   - Linux: `codeql-bundle-linux64.tar.gz`
   - Windows: `codeql-bundle-win64.zip`

2. Extract the bundle to a stable directory, e.g. `~/codeql-home/`:

   ```bash
   mkdir -p ~/codeql-home
   tar -xzf codeql-bundle-osx64.tar.gz -C ~/codeql-home
   ```

3. Add the CodeQL binary to `PATH`:

   ```bash
   export PATH="$HOME/codeql-home/codeql:$PATH"
   ```

   Verify installation:

   ```bash
   codeql version
   ```

4. Download the standard query packs per `${language}`

---

## Phase 2 — Create CodeQL Databases

CodeQL requires a compiled database for each `${language}` in the repository. For compiled languages (e.g. C#, Java) it traces the build; for interpreted/extracted languages (e.g. JavaScript, TypeScript, Python) no build command is needed.

For each language identified in `${language}`, create a database:

**Compiled languages** (e.g. C#):

```bash
codeql database create _look-kit/codeql-db-<language> \
  --language=<codeql-language-identifier> \
  --command="<build command for this language>" \
  --source-root=. \
  --overwrite
```

**Extracted languages** (e.g. JavaScript/TypeScript):

```bash
codeql database create _look-kit/codeql-db-<language> \
  --language=<codeql-language-identifier> \
  --source-root=. \
  --overwrite
```

Substitute `<language>` with a short label (e.g. `csharp`, `js`) and `<codeql-language-identifier>` with the CodeQL identifier (e.g. `csharp`, `javascript`). For the build command, use whatever command compiles the primary solution or project for that language.

---

## Phase 3 — Run the Analysis

For each database created in Phase 2, run the corresponding security-and-quality query suite:

```bash
codeql database analyze _look-kit/codeql-db-<language> \
  codeql/<codeql-language-identifier>-queries:codeql-suites/<codeql-language-identifier>-security-and-quality.qls \
  --format=sarif-latest \
  --output=_look-kit/codeql-results-<language>.sarif \
  --threads=0
```

`--threads=0` uses all available CPU cores.

---

## Phase 4 — Review Results

SARIF output should be reviewed locally only — do not upload results to any remote service.

### Option A — VS Code (recommended for this workspace)

Install the **SARIF Viewer** extension (Microsoft):

```
ext install MS-SarifVSCode.sarif-viewer
```

Then open the generated `.sarif` files from `_look-kit/` directly in VS Code. Results are annotated inline in the source files.

### Option B — Command-line summary

```bash
codeql bqrs decode --format=csv \
  _look-kit/codeql-db-<language>/results/<path-to-results>.bqrs \
  > _look-kit/codeql-results-<language>.csv
```

The BQRS path is printed to stdout during the `codeql database analyze` run — copy it from there.

---

## Phase 5 — Write Up Findings

For each CodeQL alert of severity `error` or `warning`:

Create a task file at `./_look-kit/_onboarding/_security/codeql-results/task-{n}.md` following the format below:

- What the vulnerability is (use the CodeQL rule name and description as a starting point)
- Suggested blast radius
- Call chain that invokes the vulnerable code
- Strategy to validate (without modifying code or writing exploit code)
- Outcome that proves / disproves the vulnerability
- Minimal proposed fix
