# YDB AI Skills

AI coding agent skills for [YDB](https://ydb.tech) — for connecting applications, writing YQL, designing schemas, reviewing application SDK code, and finding official documentation. Skills auto-trigger based on context.

Skill bodies are intentionally concise. Supporting references and rules are grounded in YDB SDK source and official documentation.

## What's Inside

| Skill                | Scope                                                                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ydb-core**         | YDB overview and comparisons, local setup, connection/auth, SDK selection, CLI namespace operations, driver balancing, sessions and shared client policy. Baseline skill — auto-installed.     |
| **ydb-table**        | Application data access: SQL/YQL, query execution via SDK or `ydb sql`, schema design, transactions, optimization, SQL-dialect conversion and audits of data-access code/configuration.        |
| **ydb-search**       | Vector and full-text indexes, BM25, `HybridRank`, release compatibility for 25.1–26.3, recall tuning, index lifecycle, and search examples for Python, Go, Java, C++, and JavaScript SDKs. |
| **ydb-docs** | Finds and verifies official YDB documentation through `llms.txt`, with language/version selection and source citations; can support core/table tasks. |

Choose by the part of YDB involved, not by whether the request contains code.
Core also reviews driver/session usage; table reviews application data access,
including its supported SDK/ORM configuration rules. A request spanning both
can use both skills. Explicit documentation lookup is docs-primary; docs can
also support another skill. These skills help YDB users and application
developers. Questions unrelated to YDB are outside their scope.

## Installation

### Install with the Skills CLI

With Node.js 22.20 or later, run this from your project to install the table
skill and its baseline for Codex:

```bash
npx skills add ydb-platform/ydb-ai-skills --skill ydb-core --skill ydb-table --agent codex --yes
```

The [Skills CLI](https://github.com/vercel-labs/skills) installs both skills into
`.agents/skills/` in your project. Select both explicitly because the CLI
does not run our installer, which adds `ydb-core` automatically. Omit
`--skill`, `--agent`, and `--yes` to choose skills and agents interactively.

### Install from a GitHub clone

Run these commands from the project where you want to use the skills. Clone
the repository from GitHub, then run its installer without changing directories:

```bash
git clone https://github.com/ydb-platform/ydb-ai-skills.git
bash ydb-ai-skills/install.sh --agent=codex --skills=ydb-table --copy
```

This installs `ydb-table` and its baseline `ydb-core` into `.agents/skills/` in
your project. Replace `codex` with your agent's name. With `--copy`, the installed
skills do not depend on the clone. To keep the clone outside your project, pass
the path to its `install.sh` instead. Use `--project=PATH` to target a different
project.

```bash
# Detect configured agents and install all skills for them
bash ydb-ai-skills/install.sh --detect --copy

# Install for multiple agents
bash ydb-ai-skills/install.sh --agent=claude,cursor --copy

# Install only the standalone documentation lookup skill
bash ydb-ai-skills/install.sh --agent=claude --skills=ydb-docs --no-core --copy

# Install globally for a supported agent
bash ydb-ai-skills/install.sh --agent=claude --global --copy

# Preview an installation or list all options
bash ydb-ai-skills/install.sh --agent=claude --dry-run --copy
bash ydb-ai-skills/install.sh --help
```

### Supported Agents

| Agent          | Project dir         | Global dir                 |
| -------------- | ------------------- | -------------------------- |
| Claude Code    | `.claude/skills/`   | `~/.claude/skills/`        |
| Cursor         | `.cursor/skills/`   | —                          |
| Windsurf       | `.windsurf/skills/` | —                          |
| GitHub Copilot | `.github/skills/`   | `~/.copilot/skills/`       |
| Codex CLI      | `.agents/skills/`   | `~/.codex/skills/`         |
| Roo Code       | `.roo/skills/`      | —                          |
| Gemini CLI     | `.gemini/skills/`   | `~/.gemini/skills/`        |
| Amp            | `.agents/skills/`   | `~/.config/agents/skills/` |
| Kiro           | `.kiro/skills/`     | —                          |
| Trae           | `.trae/skills/`     | —                          |
| Generic        | `.agents/skills/`   | `~/.agents/skills/`        |

## Usage

Skills trigger automatically from the user's phrasing. Examples of queries that route to each skill:

```
> What is YDB and how do I connect to it from Go?
  → ydb-core

> Find the official Russian documentation for YDB 26.1 transactions
  → ydb-docs

> Write a YQL query to paginate users by created_at
  → ydb-table

> Create YDB vector and full-text indexes and combine their rankings with HybridRank
  → ydb-search

> Review this Java/Hibernate code that calls saveAll in a loop
  → ydb-table (audit mode)
```

For agents that don't auto-trigger skills, reference the skill name explicitly in the prompt.

## Repository Structure

```
skills/                          Surface-aligned skills (universal format)
  ydb-core/                      SKILL.md + references/ + rules/ + canonical eval JSON
  ydb-docs/                      SKILL.md + canonical eval JSON
  ydb-table/                     SKILL.md + references/ + rules/ + canonical eval JSON
  ydb-search/                    Search references + SDK examples + shared SQL assets + canonical eval JSON
promptfooconfig.yaml             Preloaded API compatibility matrix
promptfooconfig.codex.yaml       Local Codex solver and judge over canonical scenarios
promptfooconfig.agent.yaml       Claude Code runtime selection and outcome fixtures
tests/
  adapters/                     Read canonical evals into Promptfoo in memory
  runtime/                      Deterministic checks and routing metadata
  agent/                        Separate agent-runtime fixtures
agents/grader.md                 Reference grader prompt (from anthropics/skills)
docs/
  authoring.md                   How to write a skill — structure, conventions, review checklist
  testing.md                     How to run the compatibility matrix with promptfoo
  templates/                     Copy-paste skeletons for SKILL.md, references, rules
install.sh                       Universal installer
```

## Testing

Edit response-quality cases in `skills/<skill>/evals/scenarios.json` and
activation cases in the companion `activations.json`. These are the single
editable source for their prompts and criteria. The files travel with the
skill; the Promptfoo adapter reads them in memory without generating another
suite.

Start with checks that make no model calls:

```bash
npm install
npm run validate
npm run test:tools
npm run test:adapters
```

Run one quality case with the local Codex app-server and its existing login. The judge
uses the same Codex authentication route; no OpenRouter judge is added:

```bash
npm run eval:codex -- --filter-first-n 1

# Optional: actual official-documentation retrieval, with network access
npm run eval:codex:online

# Separate real-Claude runtime fixtures: activation and outcome checks
npm run eval:claude -- --filter-first-n 1
```

These commands create temporary solver and judge workspaces outside the repo,
copy the skill resources without evals or test answers, and clean up afterward.
They consume the selected account's model allowance. The preloaded multi-model
API matrix remains an explicit alternative with its own API credentials and
grading configuration.

There are 72 quality scenarios and 56 activation cases. The offline Codex and
HTTP matrix profiles run 71 quality scenarios and explicitly exclude the one
requiring live source retrieval; the opt-in online Codex profile runs that case.
CLI scenarios check proposed workflows and commands, without a database or CLI
execution. These runs do not certify a live YDB integration.

Compare results only with the model, judge, and runtime settings recorded.
Each case defines its own PASS conditions: a whole-rubric assessment or a set
of requirements that must all pass. Exact rule IDs are required only where
the case explicitly asks for them.

See [`docs/testing.md`](docs/testing.md) for runtime choices, focused runs,
static validation, current check wiring, and result interpretation, and [`docs/schemas.md`](docs/schemas.md)
for the JSON contract.

## Contributing

Read [`docs/authoring.md`](docs/authoring.md) before adding content. The short version: stay grounded in upstream YDB SDK source, don't invent rules from memory, one `RULE-<PREFIX>-<NN>` prefix per category claimed in the registry on first use, keep SKILL.md bodies short.

## License

Apache-2.0
