# Claude Certified Architect Foundations: Quick Revision Guide

This guide covers the five CCAR-F domains (**Claude Certified Architect – Foundations**) as M1 to M5. It uses the exam's own terms, because the questions use them too. The style follows ASD-STE100 (Simplified Technical English) most of the way. For full explanations and diagrams, see the [Full Exam Guide](Full-Exam-Guide.md).

> [!IMPORTANT]
> These are personal study notes. They are not made, checked or endorsed by Anthropic. Claude and Anthropic are trademarks of Anthropic, PBC. No exam questions are included.

**How to use this guide**

1. On the night before the exam, read the [Last-15-minutes cheat sheet](#last-15-minutes-cheat-sheet). Then read the [Common traps](#common-traps).
2. For each module, read **Core frameworks** and **Decision rules**.
3. Read the ⚠️ **Watch Out** lines carefully. Each one is a wrong answer that looks right.

> **The one idea:** a prompt guides, code guarantees. When a rule must hold every time, move it into code: a gate, a hook, a schema or a validator. When the problem is judgment or format, improve the prompt.

**The six scenarios.** The exam shows 4 of these 6. Each one tests 2 or 3 domains.

| Scenario | Modules |
|---|---|
| 1. Customer support resolution agent | M1, M2, M5 |
| 2. Code generation with Claude Code | M3, M5 |
| 3. Multi-agent research system | M1, M2, M5 |
| 4. Developer productivity tools | M1, M2, M3 |
| 5. Claude Code for continuous integration | M3, M4 |
| 6. Structured data extraction | M4, M5 |

Some exam names differ from the current docs. See the [appendix](#appendix-exam-words-and-current-docs-words).

---

## Contents

- [M1. Agentic Architecture and Orchestration](#m1-agentic-architecture-and-orchestration)
- [M2. Tool Design and MCP Integration](#m2-tool-design-and-mcp-integration)
- [M3. Claude Code Configuration and Workflows](#m3-claude-code-configuration-and-workflows)
- [M4. Prompt Engineering and Structured Output](#m4-prompt-engineering-and-structured-output)
- [M5. Context Management and Reliability](#m5-context-management-and-reliability)
- [Last-15-minutes cheat sheet](#last-15-minutes-cheat-sheet)
- [Common traps](#common-traps)
- [The four AI Fluency competencies (4D)](#the-four-ai-fluency-competencies-4d)
- [Appendix: Exam words and current docs words](#appendix-exam-words-and-current-docs-words)

---

## M1. Agentic Architecture and Orchestration

**Objectives:**
- Write a loop that continues on `tool_use` and stops on `end_turn`.
- Design a hub-and-spoke coordinator that splits, routes and checks work.
- Pass complete, structured context to subagents, and run them in parallel.
- Enforce critical order with gates and hooks, not prompts.
- Pick a fixed chain or a dynamic plan, and pick resume, fork or a fresh start.

### Core frameworks

**The agentic loop**

| Step | What your code does |
|---|---|
| 1 | Send the full history and the tool list. The API has no memory. |
| 2 | Read `stop_reason`. |
| 3 | `tool_use`: run every tool. Send all `tool_result` blocks in one user message, each with its `tool_use_id`. Loop. |
| 4 | `end_turn`: use the answer. Stop. |

On failure, still send a `tool_result`, with `is_error: true` and an explanation.

Other stop reasons exist, such as `max_tokens`. For the exam, only `tool_use` and `end_turn` control the loop.

**Model-driven decisions:** in an agent, Claude picks the next tool from the results so far. In a pre-set decision tree, your code fixes the order.

**Coordinator and subagents (hub and spoke)**
- Every message between subagents passes through the coordinator. No direct links.
- The coordinator decomposes, delegates, aggregates and refines. It picks only the subagents a request needs.
- Give each subagent a distinct subtopic or source type, so work is not duplicated.
- Refinement loop: find gaps in the draft, send targeted follow-up work, run synthesis again.
- Use several agents for broad work that splits into independent parts. They use many more tokens. They fit poorly when every part needs the same context, or when the parts depend closely on each other.

**Subagent setup**

| Item | Rule |
|---|---|
| Spawning | Task tool; the coordinator's `allowedTools` lists `"Task"` |
| AgentDefinition | description, prompt (system prompt), tools, optional model |
| Context | Its own system prompt, its tools, the project CLAUDE.md, and the prompt the coordinator writes. No coordinator history, no earlier tool results, no shared memory. |
| Parallel | Several Task calls in one coordinator response |
| Handoff data | Structured: claim, excerpt, source, page, date |
| Instructions | Goals and quality criteria, not step-by-step scripts |

**Enforcement**

| Control | Strength | Use for |
|---|---|---|
| Prompt instruction | Probabilistic | Style, tone, judgment |
| Prerequisite gate (code) | Deterministic | Order of critical steps, such as identity before refund |
| `PreToolUse` hook | Deterministic | Block or rewrite calls, such as refunds above a limit |
| `PostToolUse` hook | Deterministic | Normalize results: timestamps, dates, status codes |
| `Stop` hook | Deterministic | Check that the work is really done before Claude finishes |

**Decomposition**
- **Prompt chaining** for known steps. Example: one pass per file, then a cross-file integration pass.
- **Dynamic decomposition** for open-ended work. Map the structure, rank high-impact areas, plan, and adapt as you learn.
- Common patterns: prompt chaining (known steps), routing (clear input categories), parallelization (independent parts), orchestrator and workers (subtasks unknown in advance), evaluator and optimizer (clear criteria, feedback helps).

**Sessions**

| Situation | Choice |
|---|---|
| Old context mostly valid | `--resume <session-name>`, then name the changed files |
| Compare two approaches from one baseline | `fork_session` |
| Old tool results mostly stale | New session with a structured summary |

| Goal | Claude Code | Agent SDK |
|---|---|---|
| Continue a named session | `claude --resume <session-name>` | `resume=<session_id>` |
| Continue the most recent session | `claude --continue` | `continue_conversation=True` |
| Copy a session into a new branch | `--fork-session` with resume | `fork_session=True` with resume |

A fork copies only the conversation, not the files on disk.

### Decision rules
- Loop control reads `stop_reason` only. A turn cap is a safety net, not the stop rule.
- Money, identity or legal risk: enforce in code.
- Whole subtopics missing from a report: fix the coordinator's decomposition.
- A subagent lacks information: put it in its prompt.
- Escalation to a human: send a structured summary (customer ID, problem, root cause, actions taken, amount, recommended action). The human cannot see the chat.
- Multi-issue request: split it into items, investigate each (in parallel where they are independent), reply once.

### ⚠️ Watch Outs
- **Text as a stop signal:** one response can hold both a sentence and a tool request. Stopping on text ends the loop early.
- **"MANDATORY" in the prompt:** a capital-letter instruction still fails sometimes. A gate never does.
- **A logging hook:** a `PostToolUse` hook that only logs a large refund acts after the money moved. Block it in `PreToolUse`.
- **Sequential "parallel" work:** one Task call per turn runs subagents one after another.
- **Missing "Task":** without it in `allowedTools`, the coordinator does all the work itself.
- **Stale resume:** resuming after many code changes reasons about code that no longer exists.
- **A hook for style:** a polite tone needs only a prompt instruction.

---

## M2. Tool Design and MCP Integration

**Objectives:**
- Write tool descriptions that remove overlap between similar tools.
- Return structured errors with category and retry information.
- Scope tools per agent, and set `tool_choice`.
- Configure MCP servers at project or user scope, with secrets in variables.
- Pick the right built-in tool.

### Core frameworks

**Tool description checklist**
- Purpose: what the tool does.
- Inputs: formats and example values.
- Boundary: when to use it, and which similar tool to use instead.
- Edge cases: bad input and limits.
- Output: the fields it returns.

**Fixes for misrouting, smallest first**
1. Expand the descriptions.
2. Rename tools to remove overlap (`analyze_content` → `extract_web_results`).
3. Split a generic tool into specific tools with clear contracts.
4. Check the system prompt for keyword-sensitive lines that pull toward one tool.

**Structured errors**

| Category | Retry? | Agent action |
|---|---|---|
| Transient (timeout, outage) | Yes | Retry |
| Validation (bad input) | After a fix | Correct input or ask the user |
| Business (policy) | No | Explain to the customer |
| Permission | No | Explain or escalate |

Fields: `isError`, `errorCategory`, `isRetryable`, readable message. A valid empty result is **not** an error.

**Tool distribution**
- 4 or 5 tools per agent beats 18.
- Tools outside an agent's role get misused.
- Replace general tools with constrained ones (`fetch_url` → `load_document`).
- Give one narrow cross-role tool for a frequent need (`verify_fact`). Complex cases go through the coordinator.

**tool_choice**

| Value | Meaning |
|---|---|
| `"auto"` | May call a tool or answer in text. The default when the request has tools. |
| `"any"` | Must call a tool, picks which |
| `{"type": "tool", "name": "X"}` | Must call X |
| `"none"` | Cannot call tools |

**MCP scopes**

| Scope | File | Who |
|---|---|---|
| Project | `.mcp.json` | Team, through version control. Secrets as `${VAR}`. |
| User | `~/.claude.json` | Only you, all projects |
| Local (default) | `~/.claude.json`, under this project | Only you, this project only |

All configured servers' tools load at connection time and are available together. **Resources** expose catalogs (issues, docs index, schemas) and cut exploratory calls.

**Built-in tools**

| Tool | Job |
|---|---|
| Grep | Search file contents |
| Glob | Find files by name or path pattern |
| Read / Write | Whole-file read and write |
| Edit | Change one spot with unique anchor text |
| Bash | Run commands |

### Decision rules
- Wrong tool and thin descriptions: improve descriptions first.
- Agent must call a tool: `"any"`. One tool must run first: force it by name, then continue in later turns.
- Agent misuses a tool: take it away.
- Team server: `.mcp.json`. Personal or experimental server: `~/.claude.json`.
- Standard system such as Jira: use a community server. Custom servers for team-specific workflows.
- Edit fails on non-unique text: Read, then Write.
- Explore code: Grep for entry points, then Read to follow imports.
- Re-exported function: find all its names, then Grep for each name.

### ⚠️ Watch Outs
- **Router first:** a keyword router or classifier is over-engineering when descriptions are the root cause.
- **Merging tools as a first step:** valid design, but more effort than a first fix needs.
- **Empty on timeout:** the agent concludes "no data exists."
- **Retrying business errors:** they fail the same way every time.
- **"Don't search" in the prompt:** the agent still has the tool. Remove the tool.
- **Pasted tokens:** a token in `.mcp.json` ends up in version control.
- **Grep over MCP:** if the agent ignores a better MCP tool, its description is too weak.

---

## M3. Claude Code Configuration and Workflows

**Objectives:**
- Put each instruction at the right CLAUDE.md level, and keep it modular.
- Create team and personal commands and skills with the right frontmatter.
- Use path-scoped rules for conventions that span folders.
- Pick plan mode or direct execution.
- Improve output with examples, tests and the interview pattern.
- Run Claude Code in CI with structured output.

### Core frameworks

**CLAUDE.md levels**

| Level | Location | Shared? |
|---|---|---|
| User | `~/.claude/CLAUDE.md` | No. Only that user. |
| Project | `CLAUDE.md` or `.claude/CLAUDE.md` | Yes, through version control |
| Directory | `sub/folder/CLAUDE.md` | Loads for work in that folder |

- All loaded files add together. No file replaces another, so keep them in agreement.
- `@import` pulls in other files. Each package can import only the standards it needs. Imported files still load in full, so imports do not make the context smaller.
- `.claude/rules/` splits rules into topic files, such as `testing.md` or `security.md`. A rule file without `paths` loads in every session.
- `/memory` shows which memory files are loaded.

**Commands and skills**

| Scope | Location |
|---|---|
| Project | `.claude/commands/`, `.claude/skills/<name>/SKILL.md` |
| Personal | `~/.claude/commands/`, `~/.claude/skills/<name>/SKILL.md` |

| Frontmatter | Effect |
|---|---|
| `context: fork` | Runs in an isolated subagent context. Only the result returns. |
| `allowed-tools` | Limits the tools the skill can use |
| `argument-hint` | Hints at the parameter to type |

In the skill body, `$ARGUMENTS` is replaced with the text typed after the command.

Skills load on demand. CLAUDE.md loads every session.

**Path-specific rules**

```markdown
---
paths: ["**/*.test.tsx"]
---
```

Claude loads the rule only for matching files. Better than directory CLAUDE.md files when files of one type are spread across many folders.

**Plan mode or direct execution**

| Plan mode | Direct execution |
|---|---|
| Architecture changes, 45+ files, several valid approaches | One clear fix, one function, a known stack trace |

- The Explore subagent keeps verbose discovery out of the main context.
- Plan first, then execute the plan directly.

**Iterative refinement**
- 2 or 3 input and output examples when prose gives inconsistent results.
- Tests first, then share failures.
- Interview pattern for unfamiliar domains.
- Specific test cases (exact input and expected output) for one edge case that keeps failing.
- Interacting issues in one message. Independent issues one at a time.

**CI/CD**

| Flag | Purpose |
|---|---|
| `-p` / `--print` | Non-interactive run. Prevents hangs. |
| `--output-format json` | Machine-readable output |
| `--json-schema` | Output follows your schema |

- CLAUDE.md gives CI the project context.
- Review with an independent instance, not the generating session.
- On re-runs, include earlier findings and report only new or open issues.
- For test generation, include existing tests.

### Decision rules
- Teammate missing an instruction: it is in a user-level file. Move it to the project.
- Team command: commit it in `.claude/commands/` or `.claude/skills/`.
- Verbose skill output: `context: fork`.
- File-type conventions across folders: path-scoped rule.
- Known large or architectural task: start in plan mode.
- CI hang: `-p`.

### ⚠️ Watch Outs
- **Commands in CLAUDE.md or `.claude/config.json`:** neither defines commands.
- **Editing the shared skill for yourself:** make a personal copy with a different name.
- **Directory CLAUDE.md in every test folder:** a path rule does this once.
- **"Start directly, switch to plan mode later":** wrong when the task is known to be large.
- **Invented flags:** `CLAUDE_HEADLESS=true` and `--batch` do not exist.
- **Self-review in CI:** the generating session is a weak reviewer of its own code.

---

## M4. Prompt Engineering and Structured Output

**Objectives:**
- Cut false positives with explicit criteria.
- Use targeted few-shot examples for format and judgment.
- Get schema-valid output with tool use and good schema design.
- Build validation and retry loops, and know their limits.
- Pick the Batches API or the synchronous API.
- Design independent, multi-pass reviews.

### Core frameworks

**Explicit criteria**
- Say what to report and what to skip.
- Define each severity with a code example.
- "Be conservative" and "high confidence only" do not improve precision.
- One noisy category destroys trust in all of them. Switch it off while you fix it.

**Few-shot examples**
- 2 to 4 targeted examples for ambiguous cases, each with the reasoning.
- Show the exact output format.
- Show acceptable code next to real issues.
- Show varied document layouts to cut empty extractions.

**Structured output**

| Element | Rule |
|---|---|
| Method | Tool use with a JSON schema. Removes syntax errors. |
| Limit | Does not catch semantic errors (sums, wrong fields) |
| `tool_choice: "any"` | Several schemas, unknown document type |
| Forced tool | One extraction must run first |
| Absent values | Nullable or optional fields |
| Growing categories | Enum with `"other"` + detail, and `"unclear"` |
| Mixed source formats | Format rules (dates, currency) in the prompt as well as the schema |
| `tool_choice: "auto"` | Claude may answer in text, so structured output is not guaranteed |

**Validation and retry**
- Retry with: original document + failed output + specific errors.
- Retry fixes format and structure. It cannot add missing information.
- Self-check fields: `calculated_total`, `stated_total`, `conflict_detected`.
- `detected_pattern` on findings shows which patterns cause dismissals.

**Message Batches API**

| Fact | Value |
|---|---|
| Cost | 50% cheaper |
| Time | Up to 24 hours, no latency SLA |
| Tools | No multi-turn tool calling in one request |
| Matching | `custom_id` |
| SLA math | Worst case = submission interval + 24 hours |

Before a large batch, test the prompt on a small sample. Fewer requests then fail.

**Reviews**
- Self-review in the same session is weak. Use an independent instance.
- Large reviews: per-file passes plus an integration pass.
- Confidence per finding routes low-confidence items to humans.

### Decision rules
- False positives: explicit criteria, not confidence thresholds.
- Inconsistent output after detailed instructions: targeted examples.
- Guaranteed structure: tool use with a schema.
- Fabricated values: nullable fields.
- Wrong totals in valid JSON: validate in code.
- Nobody waiting: batch. Someone waiting: synchronous.

### ⚠️ Watch Outs
- **"Only report 90%-confident findings":** does not raise precision.
- **Majority vote over runs:** drops real bugs that appear only sometimes.
- **All fields required:** the model invents values.
- **Regex over free text:** fragile. Use tool use.
- **Retrying absent data:** wastes calls.
- **Batch for pre-merge checks:** no latency guarantee.
- **Full batch resubmission:** resend only failed `custom_id`s.
- **Bigger model for shallow reviews:** split the passes instead.
- **Extended thinking for self-review:** the same session still keeps its own reasoning.

---

## M5. Context Management and Reliability

**Objectives:**
- Keep exact facts through long interactions, and trim noise.
- Escalate on the right triggers, and resolve ambiguity by asking.
- Propagate structured errors between agents.
- Keep long codebase exploration on track.
- Design human review with calibrated confidence and sampling.
- Preserve provenance and handle conflicting sources.

### Core frameworks

**Long interactions**

| Risk | Fix |
|---|---|
| Summaries blur amounts and dates | Case facts block, outside the summary, in every prompt |
| Lost in the middle | Key findings first, explicit section headers |
| Tool output bloat (40 fields, 5 needed) | Trim before it enters the context |
| Lost coherence | Send the full history with each request |
| Next agent has little context space | Ask subagents for structured findings with dates and sources, not long reasoning |

**Escalation**

| Trigger | Action |
|---|---|
| Explicit request for a human | Escalate at once |
| Policy gap or exception | Escalate |
| No progress possible | Escalate |
| Frustrated, but issue in scope | Acknowledge, offer the fix. Escalate if they ask again. |
| Several matching customers | Ask for another identifier |

Not triggers: sentiment scores, self-reported confidence.

**Error propagation**
- Structured context: failure type, query tried, partial results, alternatives.
- Access failure is not an empty result.
- Retry transient errors locally. Propagate only what cannot be fixed.
- Anti-patterns: silent empty success, and stopping the whole workflow.
- Report coverage gaps in the synthesis.

**Large codebase exploration**
- Signs of drift: inconsistent answers, "typical patterns" in place of specific classes.
- Scratchpad files for findings.
- Subagents for specific questions.
- Phase summaries passed into the next phase.
- `/compact` when discovery output fills the context.
- Crash recovery: state exports plus a manifest the coordinator reloads.

**Human review**
- Aggregate accuracy hides weak segments.
- Measure by document type and field.
- Stratified random sampling of high-confidence output.
- Field-level confidence, calibrated on a labeled validation set.
- Low confidence and contradictory sources go to humans first.

**Provenance**
- Claim-source mappings (URL or document, excerpt) that synthesis keeps.
- Conflicts: both values, sources, dates. The coordinator reconciles.
- Dates prevent false contradictions.
- Separate established and contested findings.
- Tables for financial data, prose for news, lists for technical findings.

### Decision rules
- Facts must survive: case facts block.
- Explicit human request: escalate without investigating.
- Ambiguous identity: ask, do not guess.
- Subagent failure: local retry, then structured error up.
- Long session drift: scratchpad, delegate, compact.
- Cutting human review: segment accuracy and calibration first.
- Conflicting sources: keep both with attribution.

### ⚠️ Watch Outs
- **Sentiment-based escalation:** frustration does not equal complexity.
- **Confidence-based escalation:** the model is often confidently wrong on hard cases.
- **Classifier first:** train nothing until explicit criteria are tried.
- **Heuristic matching:** "most recent account" can refund the wrong person.
- **Generic errors:** "search unavailable" hides what the coordinator needs.
- **97% overall:** can hide a 70% segment.
- **Averaging conflicts:** destroys provenance.

---

## Last-15-minutes cheat sheet

**Loop and agents**
- `tool_use` → loop. `end_turn` → stop. Never stop on text. A cap is only a safety net.
- Hub and spoke. Subagents inherit nothing. `"Task"` in `allowedTools`.
- Parallel = several Task calls in one response.
- Money or identity → gate or hook. Never prompt only.
- `PreToolUse` blocks. `PostToolUse` normalizes.
- Known steps → chain. Unknown → dynamic plan.
- Valid context → resume. Compare → fork. Stale → fresh with summary.

**Tools and MCP**
- Wrong tool → better descriptions first.
- Errors → category, retryable, message. Empty ≠ failed.
- 4 or 5 tools per agent. Remove misused tools.
- `any` → some tool. Named → this tool first.
- `.mcp.json` + `${VAR}` → team. `~/.claude.json` → personal.
- Grep → contents. Glob → names. Edit fails → Read + Write.

**Claude Code**
- User CLAUDE.md is never shared. `/memory` to check.
- `@import` and `.claude/rules/` for modular config.
- `context: fork`, `allowed-tools`, `argument-hint`.
- `paths:` globs for file types across folders.
- Big → plan mode. Small → direct. Explore subagent for noisy discovery.
- CI → `-p`, `--output-format json`, `--json-schema`. Fresh reviewer.

**Output**
- Explicit report and skip lists beat confidence thresholds.
- 2 to 4 targeted examples, with reasoning.
- Tool use + schema → no syntax errors. Semantics need code.
- Nullable when absent. Enum + `other` + `unclear`.
- Retry = document + output + errors. Not for absent data.
- Batch: 50%, 24 h, no SLA, `custom_id`, no tool loops.
- Per-file passes + integration pass.

**Reliability**
- Case facts outside summaries. Trim tool output. Key facts first.
- Escalate: human asked, policy gap, stuck. Not sentiment or confidence.
- Several matches → ask for an identifier.
- Errors up with partial results. Coverage gaps in the report.
- Scratchpad, subagents, `/compact`, manifests.
- Segment accuracy, stratified sampling, calibrated thresholds.
- Conflicts: keep both, with sources and dates.

---

## Common traps

| The trap | Why it is wrong | The right answer |
|---|---|---|
| A stronger prompt for a critical rule | Prompts are probabilistic | A gate or a hook |
| A router to fix tool selection | Over-engineered first step | Better tool descriptions |
| A classifier for escalation | Needs data and infrastructure | Explicit criteria with examples |
| Sentiment or confidence triggers | Do not measure complexity | Human request, policy gap, no progress |
| Self-review in the same session | Keeps its own reasoning | An independent instance |
| A bigger context window | Attention still spreads thin | Smaller, focused passes |
| Batch for a blocking check | No latency guarantee | The synchronous API |
| Required fields for optional data | The model invents values | Nullable fields |
| Retry for missing data | The data is not there | Route for the missing source |
| An empty result on failure | Looks like "no data" | A structured error |
| Stopping on one failure | Wastes the rest of the work | Continue with partial results, mark gaps |
| Averaging conflicting numbers | Loses provenance | Both values, sources and dates |
| A token in `.mcp.json` | Leaks the secret | `${VAR}` expansion |
| Team rules in a user file | Not shared | The project CLAUDE.md |

---

## The four AI Fluency competencies (4D)

The AI Fluency framework gives names to four habits. The exam does not test the framework by name, but its questions reward the same habits.

| Competency | Meaning | Where it shows on this exam |
|---|---|---|
| **Delegation** | Deciding what the AI does, what humans do, and what code does | Hooks and gates for rules, escalation to humans, scoped tools |
| **Description** | Saying clearly what you want: output, process and behavior | Tool descriptions, explicit criteria, few-shot examples, schemas |
| **Discernment** | Judging the output and how it was produced | Validation, independent review, calibrated confidence |
| **Diligence** | Taking responsibility for what you use and share | Human review, provenance, coverage gaps reported honestly |

---

## Appendix: Exam words and current docs words

Answer the exam in the exam's words. Use the current words when you write code.

| Topic | Exam answer | Current docs |
|---|---|---|
| Subagent launch | The **Task** tool. `"Task"` in `allowedTools`. | Called the **Agent** tool |
| Forcing a tool call | `tool_choice: "any"` or a named tool | Some newer models reject both. Use `"auto"` with strict tool use, or JSON outputs. |
| Custom slash commands | Files in `.claude/commands/` | Supported. Skills in `.claude/skills/` now cover commands too. |
| Number of few-shot examples | 2 to 4 targeted examples | The prompting guide suggests 3 to 5 |
| Checking loaded memory files | `/memory` | `/memory` still works. `/context` also shows what fills the context. |
