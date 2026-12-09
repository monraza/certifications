# Claude Certified Architect Foundations: Full Exam Guide

A self-contained study guide for the CCAR-F exam (Claude Certified Architect – Foundations). It follows the five domains and 30 task statements of the official exam guide.

> [!IMPORTANT]
> These are personal study notes. They are not made, checked or endorsed by Anthropic. Claude and Anthropic are trademarks of Anthropic, PBC. No exam questions are included.

## Contents

- [How to Use This Guide](#how-to-use-this-guide)
- [Module 1. Agentic Architecture and Orchestration](#module-1-agentic-architecture-and-orchestration)
  - [1.1 The agentic loop](#11-the-agentic-loop)
  - [1.2 Coordinators and subagents](#12-coordinators-and-subagents)
  - [1.3 Spawning subagents and passing context](#13-spawning-subagents-and-passing-context)
  - [1.4 Enforcing workflow order and handing off](#14-enforcing-workflow-order-and-handing-off)
  - [1.5 Agent SDK hooks](#15-agent-sdk-hooks)
  - [1.6 Task decomposition strategies](#16-task-decomposition-strategies)
  - [1.7 Session state: resume, fork or start fresh](#17-session-state-resume-fork-or-start-fresh)
  - [1.8 The cumulative case: a customer support resolution agent](#18-the-cumulative-case-a-customer-support-resolution-agent)
- [Module 2. Tool Design and MCP Integration](#module-2-tool-design-and-mcp-integration)
  - [2.1 Tool descriptions and boundaries](#21-tool-descriptions-and-boundaries)
  - [2.2 Structured error responses for MCP tools](#22-structured-error-responses-for-mcp-tools)
  - [2.3 Tool distribution and tool_choice](#23-tool-distribution-and-tool_choice)
  - [2.4 MCP servers in Claude Code and agents](#24-mcp-servers-in-claude-code-and-agents)
  - [2.5 Built-in tools](#25-built-in-tools)
  - [2.6 The cumulative case: a developer productivity agent](#26-the-cumulative-case-a-developer-productivity-agent)
- [Module 3. Claude Code Configuration and Workflows](#module-3-claude-code-configuration-and-workflows)
  - [3.1 CLAUDE.md hierarchy and modular configuration](#31-claudemd-hierarchy-and-modular-configuration)
  - [3.2 Custom slash commands and skills](#32-custom-slash-commands-and-skills)
  - [3.3 Path-specific rules](#33-path-specific-rules)
  - [3.4 Plan mode or direct execution](#34-plan-mode-or-direct-execution)
  - [3.5 Iterative refinement techniques](#35-iterative-refinement-techniques)
  - [3.6 Running Claude Code in CI/CD](#36-running-claude-code-in-cicd)
  - [3.7 The cumulative case: a team setup and a CI review pipeline](#37-the-cumulative-case-a-team-setup-and-a-ci-review-pipeline)
- [Module 4. Prompt Engineering and Structured Output](#module-4-prompt-engineering-and-structured-output)
  - [4.1 Explicit criteria for precision](#41-explicit-criteria-for-precision)
  - [4.2 Few-shot prompting](#42-few-shot-prompting)
  - [4.3 Structured output with tool use and JSON schemas](#43-structured-output-with-tool-use-and-json-schemas)
  - [4.4 Validation, retry and feedback loops](#44-validation-retry-and-feedback-loops)
  - [4.5 Batch processing](#45-batch-processing)
  - [4.6 Multi-instance and multi-pass review](#46-multi-instance-and-multi-pass-review)
  - [4.7 The cumulative case: a structured data extraction system](#47-the-cumulative-case-a-structured-data-extraction-system)
- [Module 5. Context Management and Reliability](#module-5-context-management-and-reliability)
  - [5.1 Preserving critical information in long interactions](#51-preserving-critical-information-in-long-interactions)
  - [5.2 Escalation and ambiguity resolution](#52-escalation-and-ambiguity-resolution)
  - [5.3 Error propagation in multi-agent systems](#53-error-propagation-in-multi-agent-systems)
  - [5.4 Context in large codebase exploration](#54-context-in-large-codebase-exploration)
  - [5.5 Human review workflows and confidence calibration](#55-human-review-workflows-and-confidence-calibration)
  - [5.6 Provenance and uncertainty in multi-source synthesis](#56-provenance-and-uncertainty-in-multi-source-synthesis)
  - [5.7 The cumulative case: a multi-agent research system](#57-the-cumulative-case-a-multi-agent-research-system)
- [Cross-Module Decision Rules and Traps](#cross-module-decision-rules-and-traps)
- [Rapid Recall](#rapid-recall)
- [Glossary](#glossary)
- [Readiness Self-Check](#readiness-self-check)
  - [Scenario 1: Customer support resolution agent](#scenario-1-customer-support-resolution-agent)
  - [Scenario 2: Code generation with Claude Code](#scenario-2-code-generation-with-claude-code)
  - [Scenario 3: Multi-agent research system](#scenario-3-multi-agent-research-system)
  - [Scenario 4: Developer productivity tools](#scenario-4-developer-productivity-tools)
  - [Scenario 5: Claude Code for continuous integration](#scenario-5-claude-code-for-continuous-integration)
  - [Scenario 6: Structured data extraction](#scenario-6-structured-data-extraction)
- [Appendix: Exam Words and Current Docs Words](#appendix-exam-words-and-current-docs-words)

---

## How to Use This Guide

The CCAR-F exam tests practical judgment. Each question is set in a realistic scenario. You choose the design, setting or fix that works in production, for the correct reason. Many wrong options name a real feature, but use it for the wrong problem.

### Domains and scenarios

The exam has five domains. This guide has one module for each domain, numbered 1 to 5. The domains are separate topics, not steps in a fixed order.

1. **Agentic Architecture and Orchestration** · 27% of the questions<br>
   The agentic loop, coordinators and subagents, passing context to subagents, enforcing workflow order, hooks, task decomposition, and session state.
2. **Tool Design and MCP Integration** · 18% of the questions<br>
   Tool descriptions, tool errors, tool distribution and `tool_choice`, MCP server setup, and built-in tools.
3. **Claude Code Configuration and Workflows** · 20% of the questions<br>
   CLAUDE.md files, slash commands and skills, path-specific rules, plan mode, refinement techniques, and CI/CD.
4. **Prompt Engineering and Structured Output** · 20% of the questions<br>
   Explicit review criteria, few-shot examples, structured output with JSON schemas, validation and retry, batch processing, and multi-pass review.
5. **Context Management and Reliability** · 15% of the questions<br>
   Long conversations, escalation, error propagation, large codebase exploration, human review, and source tracking.

The exam shows 4 of the 6 scenarios below. Each scenario tests 2 or 3 domains at the same time. When you read a question, first decide which domain it tests.

| Scenario | What you build | Modules |
|---|---|---|
| 1. Customer support resolution agent | An Agent SDK agent with MCP tools such as `get_customer`, `lookup_order`, `process_refund` and `escalate_to_human` | 1, 2, 5 |
| 2. Code generation with Claude Code | A team setup for Claude Code: slash commands, CLAUDE.md, plan mode or direct execution | 3, 5 |
| 3. Multi-agent research system | A coordinator with search, analysis, synthesis and report subagents that writes cited reports | 1, 2, 5 |
| 4. Developer productivity tools | An Agent SDK agent that explores code with built-in tools and MCP servers | 1, 2, 3 |
| 5. Claude Code in CI/CD | Automated review, test generation and pull request feedback with few false positives | 3, 4 |
| 6. Structured data extraction | Extraction from unstructured documents, checked with JSON schemas | 4, 5 |

### The one idea behind most questions

**A prompt guides Claude. Code guarantees the result.** Many questions describe a rule that Claude follows "most of the time." Ask what one failure costs:

- **The failure costs money, breaks an identity check or breaks a policy.** Move the rule into code that your application runs: a gate, a hook, a schema or a validator.
- **The problem is judgment or format.** Improve the prompt: give clearer criteria, better tool descriptions or a few targeted examples.

When two answers both work, choose the one that fixes the root cause with the smallest change.

### How to study

1. Read Modules 1 to 5. Look at each diagram before you read its section. In the callout boxes, **Important** is a rule to learn, **Warning** lists wrong answers that look right, and **Note** marks facts that change.
2. Read the [cross-module decision rules](#cross-module-decision-rules-and-traps).
3. Do the [readiness self-check](#readiness-self-check). Choose your answer before you open it.
4. On the day before the exam, read the [rapid recall](#rapid-recall) lists and the [glossary](#glossary).

> [!NOTE]
> Tool names, CLI flags and API limits change over time. Learn the decision rule, not the exact flag. The [appendix](#appendix-exam-words-and-current-docs-words) lists the exam names that differ from the current docs. The exam does not test fine-tuning, billing, authentication, hosting MCP servers, embeddings, computer use, vision, streaming, rate limits, cloud setup, token counting or prompt caching details.

---

## Module 1. Agentic Architecture and Orchestration

**Objectives.** After this module, you can:

- Write an agentic loop that continues on `tool_use` and stops on `end_turn`.
- Design a coordinator that splits work across subagents and routes every result.
- Pass complete, structured context to each subagent.
- Choose code enforcement over prompt guidance when a rule must always hold.
- Use hooks to block policy violations and to clean tool results.
- Choose between a fixed chain and a dynamic plan.
- Choose between resuming, forking and starting a fresh session.

*Where this fits:* **how an agent is built and controlled.** This is the largest domain (27%). Scenarios 1, 3 and 4 use it.

### 1.1 The agentic loop

**The idea.** An agent is a program that lets Claude use tools many times, until a task is done. Your application controls this as a loop.

**The three parties.**

- **Your application:** the code that you write. It sends requests to the Claude API, runs the tools, and decides when the loop stops.
- **Claude:** the model, which your application reaches through the Claude API. Claude reads each request and writes a response. Claude cannot run a tool itself. It can only ask your application to run one.
- **The tools:** functions in your application, such as `lookup_order`. Your application runs a tool when Claude asks for it.

**One round of the loop.**

1. Your application sends a request to the Claude API. The request contains the full conversation so far and the list of tools that Claude can ask for. The API does not remember earlier requests, so your application sends the full conversation every time.
2. Claude sends back a response. The response contains content blocks:
   - A **text** block is a message for the user.
   - A **`tool_use`** block is a request from Claude to run one tool. It holds the tool name, the inputs and an ID.

   The response also has a field named [stop_reason](#g-stop-reason). It tells your application why Claude stopped writing.
3. Your application reads `stop_reason`:
   - **`"tool_use"`:** Claude waits for tool results. Your application runs each requested tool. Then it adds two messages to the conversation: Claude's response, and one new user message. That user message holds one `tool_result` block for each tool. Each `tool_result` block carries the same `tool_use_id` as the request that it answers. This ID tells Claude which result belongs to which request. The loop then goes back to step 1.
   - **`"end_turn"`:** Claude has finished. Your application gives the final answer to the user and stops the loop.

**When a tool fails.** Your application still sends a `tool_result` block for the failed tool. It sets `is_error: true` and writes what went wrong. Claude reads this and decides what to do next. Claude can retry, try another tool, or explain the problem to the user. If your application sends nothing, Claude has no way to know about the failure.

**Other stop reasons.** Other values exist. For example, `max_tokens` means that Claude's response reached the output limit that your application set. For the exam, only `tool_use` and `end_turn` control the loop.

<img alt="The agentic loop as a cycle: your application sends a request with the full conversation and the tool list; Claude responds with text, tool_use blocks or both, plus stop_reason; your application reads stop_reason; on tool_use it runs the tools, adds tool_result blocks matched by tool_use_id, and sends the next request; on end_turn it gives the answer to the user and the loop stops" src="diagrams/02-agentic-loop.svg" width="500">

**Who chooses the next step.** In an agent, Claude chooses the next tool. It bases the choice on all the results that it has seen so far. The exam calls this *model-driven decision-making*. The other option is a pre-set decision tree. There, your application code fixes the order of the tool calls, and Claude does not choose.

**Example.** A user asks a billing assistant about an invoice. Claude's response contains a text block, "Let me check that.", and a `tool_use` block for `get_invoice`. The text block does not mean that Claude is done. Your application reads `stop_reason`, which is `"tool_use"`. So your application runs `get_invoice`, adds the result, and sends the next request.

> [!IMPORTANT]
> **Your application loops again when `stop_reason` is `"tool_use"`. It stops when `stop_reason` is `"end_turn"`.** No other signal controls the loop.

> [!WARNING]
> Wrong ways to end the loop:
> - Your application searches Claude's text for words such as "done" or "complete." Claude can write these words and still ask for a tool.
> - Your application stops when the response contains any text. Claude often writes text and a `tool_use` block in the same response.
> - Your application uses a maximum number of rounds as the main stop rule. A cap on rounds or cost is correct only as a safety limit against a loop that never ends.

### 1.2 Coordinators and subagents

**The idea.** A larger system uses more than one Claude agent. One agent, the **coordinator**, receives the user's task. It splits the task into parts and gives each part to a **subagent**. A subagent is a separate Claude agent that does one part and sends its result back to the coordinator. The coordinator then checks the results and combines them into one answer.

**Hub and spoke.** All messages go through the coordinator. The coordinator sends work to each subagent, and each subagent sends its result back to the coordinator. Subagents never send messages to each other. Because of this, the coordinator is the one place where your application can log activity, handle errors and control which information goes where.

<img alt="Hub and spoke: a coordinator in the middle with arrows to and from four subagents (web search, document analysis, synthesis, report writer); a crossed red line shows that subagents never talk directly" src="diagrams/03-hub-and-spoke.svg" width="500">

**What the coordinator does.**

1. **It splits the task.** The coordinator decides which subagents this request needs. A short factual question may need only one subagent, not the full set.
2. **It divides the scope.** The coordinator gives each subagent a different subtopic or a different type of source. This stops two subagents from doing the same work.
3. **It combines the results.** The coordinator collects each subagent's result. It checks that the combined result covers the whole task.
4. **It fills gaps.** If the combined result has a gap, the coordinator sends new, narrow tasks to the subagents that can fill it. Then it combines the results again. It repeats this until the coverage is good enough.

**Isolated context.** A subagent cannot see the coordinator's conversation. It knows only the text that the coordinator gives it when it starts (see 1.3).

**When to use more than one agent.** A multi-agent design fits broad work that splits into independent parts, such as research on several subtopics. It uses many more tokens than one agent, so it costs more. It fits poorly in two cases: when every part needs the same context, or when each part depends closely on the other parts.

**Example.** A user asks for research on "the effect of four-day work weeks." The coordinator gives productivity studies to one search subagent. It gives employee health data to a second search subagent. It gives company case reports to a document subagent. When the coordinator combines the results, it sees that nothing covers public-sector employers. So it sends one new search task for that subtopic, then builds the report again.

> [!IMPORTANT]
> **The final report misses whole subtopics, but each subagent did its own task well? The coordinator split the task too narrowly.** Fix how the coordinator splits the task. Do not change the subagents.

> [!WARNING]
> Wrong answers:
> - Subagents send results directly to each other "to save time." This removes the one place that controls errors and information.
> - You blame the search subagent for a missing subtopic. The coordinator never gave that subtopic to any subagent.
> - The coordinator sends every request through every subagent. Simple requests then cost more and take longer.

### 1.3 Spawning subagents and passing context

**The idea.** A subagent knows only what the coordinator writes into its starting prompt. Nothing else passes to it automatically. So the coordinator must put every fact that the subagent needs into that prompt.

**How you define a subagent.** In the Agent SDK, you, the developer, define each type of subagent with an [AgentDefinition](#g-agentdefinition):

| Field | What it does |
|---|---|
| `description` | Tells the coordinator what this subagent is for. The coordinator reads it to decide when to use this subagent. |
| `prompt` | The system prompt of the subagent. It gives the subagent its role and its way of working. |
| `tools` | The only tools that the subagent can use. For example, give Read, Grep and Glob to a subagent that must not change files. |
| `model` | Optional. Runs this subagent on a different Claude model. |

**How the coordinator starts a subagent.** The coordinator calls the [Task tool](#g-task-tool). The input of this call is the prompt for the subagent. The Agent SDK then starts the subagent with that prompt. For the exam, the coordinator's `allowedTools` list must include `"Task"`. If it does not, the coordinator cannot start subagents, and it does all the work itself.

<img alt="Two columns. Inputs a subagent gets: its system prompt, the coordinator's prompt string, project CLAUDE.md and tool definitions (the parent's, or a subset). Not passed: the coordinator's history, earlier tool results, the coordinator's system prompt, or other subagents' findings unless passed" src="diagrams/04-context-passing.svg" width="500">

**How the coordinator passes context well.**

- **It passes the full findings.** For example, a synthesis subagent combines the research. It needs the actual search results and document notes in its prompt. A reference such as "use the earlier results" does not work, because the subagent cannot see them.
- **It keeps content and source data apart.** The coordinator puts each finding into structured fields: the claim, the quote, the source URL or document name, the page and the date. Each subagent then passes these fields on unchanged. As a result, the final report can still name the source of each claim.
- **It starts subagents in parallel when it can.** The coordinator writes several Task calls **in one response**. The Agent SDK then runs them at the same time. If the coordinator writes one Task call per response, the subagents run one after another, which takes longer.
- **It gives goals and quality criteria, not step-by-step scripts.** A subagent that knows what a good result looks like can adapt to what it finds. A fixed 20-step script cannot adapt.

**Forks.** A forked session starts with a copy of an existing conversation. You can use two forks to explore two different approaches from the same starting analysis (see 1.7).

**Example.** The coordinator starts the report subagent with this prompt: `{"goal": "Two-page brief for a city council", "findings": [{"claim": "...", "quote": "...", "source": "Transit Agency Annual Report", "page": 14, "date": "2025-06"}]}`. The report subagent can write the brief and cite each source, because every fact is in its prompt.

> [!IMPORTANT]
> **A subagent does not know a fact? The coordinator must write that fact into the subagent's prompt, as structured data.** Subagents share no memory with each other or with earlier runs.

> [!WARNING]
> Wrong answers:
> - You assume that the report subagent can see what the search subagent found. It cannot, unless the coordinator passes it.
> - The coordinator starts "parallel" subagents with one Task call per response. They then run one after another.
> - The coordinator's `allowedTools` list does not include `"Task"`. The coordinator then cannot start any subagent.
> - The coordinator gives a subagent a 20-step procedure in place of a goal and quality criteria.

> [!NOTE]
> Current Agent SDK docs call the Task tool the **Agent** tool. In code, you put `"Agent"` in `allowed_tools`. The exam guide uses the name "Task".

### 1.4 Enforcing workflow order and handing off

**The idea.** Some steps must always happen in a fixed order. For example, the agent must verify the customer's identity before it gives a refund. If you write this rule in the prompt, Claude follows it most of the time, but not every time. If your application enforces the rule in code, it holds every time.

**Two kinds of control.**

| Control | How it works | How often it fails |
|---|---|---|
| Prompt guidance | You write an instruction in the system prompt or in CLAUDE.md. Claude reads it as guidance. | Seldom, but sometimes |
| Programmatic enforcement | Your application checks the rule in code before it runs a tool. A prerequisite gate or a hook (1.5) does this. The code blocks the tool call, whatever Claude asked for. | Never, for the rule that the code checks |

**A prerequisite gate.** A prerequisite gate is ordinary code in your application, at the place where it runs tools. Here is how it works for a refund:

1. Claude asks your application to run `process_refund`.
2. Before your application runs the tool, the gate checks one thing: did `get_customer` return a verified customer ID earlier in this session?
3. If yes, your application runs `process_refund`.
4. If no, your application does not run the tool. It sends Claude an error that names the missing step. Claude then calls `get_customer` first.

So the only way that the refund can happen is in the correct order.

**Requests with more than one issue.** A customer can write about a billing error, a late delivery and an address change in one message. The agent first splits the message into three separate issues. It investigates each issue with the same customer data. Where two issues do not depend on each other, the agent can call their tools in parallel. Then it sends the customer one reply that covers all three issues.

**Structured handoff.** Sometimes the agent must pass a case to a human support agent. The human usually cannot see the conversation with Claude. So the agent sends a short, structured summary with these fields: the customer ID, the problem, the root cause that it found, the actions that it already took, the amount of money involved, and the action that it recommends.

**Example.** This gate is part of the application code for a subscription service. Claude asks for `change_plan` or `issue_credit`. The gate runs these tools only after a verified account ID exists:

```python
def run_tool(name, args, state):
    if name in {"change_plan", "issue_credit"} and not state.verified_account_id:
        return error("validation", retryable=False,
                     message="Verify the account with get_customer before changing it.")
    return TOOLS[name](**args)
```

> [!IMPORTANT]
> **Money, identity or legal risk is at stake? Your application must enforce the order in code.** A stronger prompt or more examples cannot make the rule hold every time.

> [!WARNING]
> Wrong answers:
> - You write "MANDATORY" in capital letters in the system prompt. Claude still follows it only most of the time.
> - You add few-shot examples that show the correct order. Examples also only guide Claude.
> - The handoff to a human says "see the chat above." The human cannot see the chat.

### 1.5 Agent SDK hooks

**The idea.** A [hook](#g-hook) is a function that you write and register with the Agent SDK. The SDK runs your hook at a fixed point in the loop. For example, it runs a hook just before a tool runs, or just after a tool returns its result. A hook can check or change data, and Claude cannot skip it.

<img alt="Hooks around a tool call: Claude asks for a tool, a PreToolUse hook checks the policy and can block, the tool runs only if allowed, a PostToolUse hook normalizes the result, and Claude reads a clean result" src="diagrams/05-hook-path.svg" width="500">

| Hook event | When the SDK runs it | Typical exam use |
|---|---|---|
| `PreToolUse` | After Claude asks for a tool, before the tool runs | Block a call that breaks a policy. Change the tool input. |
| `PostToolUse` | After the tool returns, before Claude reads the result | Convert data to one format. Shorten or replace the result. |
| `Stop` | When Claude is about to finish | Check that the work is really done. |

**How a hook blocks a call.** Claude asks for a tool. Your `PreToolUse` hook runs first and returns "deny," with a reason. The tool does not run. Claude receives the reason in place of a tool result. Claude can then choose another path, such as `escalate_to_human`.

**How a hook cleans data.** Different MCP tools can return the same kind of data in different formats. For example, one tool gives dates as Unix timestamps, another gives ISO 8601 text, and a third gives local text. Status can be a number in one tool and a word in another. A `PostToolUse` hook converts all of them to one format. Claude then reads only the clean format, so it makes fewer mistakes.

**Example.**

- Your `PreToolUse` hook on `process_refund` denies any amount above 500. It returns this reason to Claude: "Amount over the 500 limit. Hand this case to escalate_to_human."
- Your `PostToolUse` hook on all order tools converts `1767225600` and `"2026-01-01T00:00:00Z"` to `2026-01-01`.

> [!IMPORTANT]
> **A business rule must always hold? Put it in a `PreToolUse` hook.** Tools return data in mixed formats? Convert it in a `PostToolUse` hook.

> [!WARNING]
> Wrong answers:
> - A `PostToolUse` hook that records large refunds. It runs after the refund, so it is too late to stop it.
> - A long prompt section that explains every date format to Claude. Claude can still misread a format.
> - A hook for a style preference, such as a polite tone. A prompt instruction is enough for that.

### 1.6 Task decomposition strategies

**The idea.** Decomposition means splitting a large task into smaller steps. If you know all the steps before you start, run them as a fixed chain. If each finding decides the next step, the agent builds the plan as it works.

<img alt="Two columns. Prompt chaining when steps are known: one pass per file for local issues, a final pass for how files connect, fixed order, fits predictable multi-aspect reviews. Dynamic split when steps are unknown: map the structure, find high-impact areas, make a prioritized plan, change the plan as dependencies appear" src="diagrams/06-decomposition.svg" width="500">

**Common patterns.** In each pattern, your application or a coordinator agent decides how the work is split.

| Pattern | What happens | Use it when |
|---|---|---|
| Prompt chaining | Your application runs fixed steps. Each step uses the output of the step before it. | The task splits into known steps. |
| Routing | A first step sorts the input into a category. Your application then sends it to a specialist step for that category. | Inputs fall into clear categories. |
| Parallelization | Your application runs independent parts at the same time, then combines the results. | The parts do not depend on each other. |
| Orchestrator and workers | A coordinator agent decides the subtasks while it works. | You cannot know the subtasks in advance. |
| Evaluator and optimizer | One step writes a result. A second step judges it and gives feedback. The first step then improves the result. | Clear criteria exist, and feedback helps. |

**Large code reviews.** Claude can review 20 files in one pass. But in one long pass, Claude gives less attention to each file. Some files get a deep review, and others get almost none. A better design has two kinds of pass:

1. One pass for each file. Each pass finds local problems in that file only.
2. One separate integration pass. It checks how data moves between the files.

**Open-ended tasks.** "Add tests to this old service" has no fixed list of steps. The agent works in this order:

1. It maps the structure of the code.
2. It finds the areas with the most risk. An example is payment code that had bugs in the past and has few tests.
3. It writes a plan.
4. It changes the plan when it finds something new. An example is code that reads the system clock directly, which the agent must handle before it can test that code.

> [!IMPORTANT]
> **You know the steps? Chain them. You do not know the steps? Let the agent plan as it works, and change the plan when it learns more.**

> [!WARNING]
> Wrong answers:
> - One very large pass over all the files.
> - A fixed plan for an open-ended investigation.
> - A larger context window to fix uneven review. A larger window does not make Claude give equal attention to each file.

### 1.7 Session state: resume, fork or start fresh

**The idea.** A session is one saved conversation with Claude Code or with an Agent SDK agent. When you return to work, you have three options:

- **Resume:** continue the saved session.
- **Fork:** make a copy of the session and continue in the copy.
- **Start fresh:** open a new session, and give it a brief summary of the facts that still hold.

The correct choice depends on how much of the old conversation still matches the code.

| Goal | Claude Code command | Agent SDK option |
|---|---|---|
| Continue a named session | `claude --resume <session-name>` | `resume=<session_id>` |
| Continue the most recent session | `claude --continue` | `continue_conversation=True` |
| Copy a session into a new branch | `--fork-session` with resume | `fork_session=True` with resume |

<img alt="Decision ladder: if you want to compare two approaches from one baseline, fork; if the old context is largely valid, resume and list the changed files; otherwise start fresh with a structured summary" src="diagrams/07-sessions.svg" width="500">

**Resume.** When you resume, Claude gets back the whole earlier conversation, with all the old tool results. If someone changed the code since then, some of those results describe old code. Claude does not know this unless you tell it. So when you resume after changes, you name the changed files and ask Claude to check only those files again. Do not ask Claude to explore everything again.

**Fork.** A fork copies the conversation into a new, independent session. The original session does not change. Use a fork to compare two approaches from one shared analysis, such as two ways to refactor a module. A fork copies only the conversation. It does not copy the files on disk.

**Start fresh.** Sometimes most of the old tool results no longer match the code. Then a new session with a short, structured summary works better than a resume. Claude then works from correct facts only.

**Example.** You resume with `claude --resume payments-audit`. Then you write: "Since our last session, `ledger.py` and `fx_rates.py` changed. Look again at only these two files and update your findings."

> [!IMPORTANT]
> **The old context mostly matches the code? Resume, and name the changed files. Most of it is out of date? Start fresh with a summary. You want to compare two approaches? Fork.**

> [!WARNING]
> Wrong answers:
> - You resume and do not tell Claude what changed. Claude then trusts old results.
> - You ask Claude to explore the whole codebase again when only two files changed.
> - You resume a session whose tool results are mostly out of date.

### 1.8 The cumulative case: a customer support resolution agent

An online store builds its support agent with the Agent SDK. The agent has four MCP tools: `get_customer`, `lookup_order`, `process_refund` and `escalate_to_human`. The goal is that the agent fully solves 80% of cases in the first contact. A design that meets this goal has six parts:

1. **The loop.** Your application continues the loop on `tool_use` and stops on `end_turn`. A cap on the number of rounds exists only as a safety limit. (1.1)
2. **The order of steps.** A prerequisite gate in your application blocks `lookup_order` and `process_refund`. It allows them only after `get_customer` returns a verified customer ID. (1.4)
3. **The refund limit.** A `PreToolUse` hook denies refunds above the limit. Its reason tells Claude to use `escalate_to_human`. (1.5)
4. **Clean data.** A `PostToolUse` hook converts dates and status codes from the order system to one format. (1.5)
5. **Messages with many issues.** The agent splits the message into separate issues, checks each one, and sends one reply. (1.4)
6. **The handoff.** Each escalation carries a structured summary, because the human agent cannot see the chat. (1.4)

> [!WARNING]
> Each wrong design fails on one decision:
> - The identity check is only in the prompt. Claude follows it most of the time, not every time.
> - The refund limit is only in few-shot examples. Examples also only guide Claude.
> - A hook records the refund after it ran. It is too late to stop it.

---

## Module 2. Tool Design and MCP Integration

**Objectives.** After this module, you can:

- Write tool descriptions that keep Claude from mixing up similar tools.
- Return structured errors that tell the agent whether to retry.
- Give each agent only the tools its role needs, and set `tool_choice`.
- Configure MCP servers at the right scope, with secrets kept out of the repository.
- Pick the right built-in tool for each job: Read, Write, Edit, Bash, Grep or Glob.

*Where this fits:* **how an agent gets and uses tools.** Scenarios 1, 3 and 4 use it.

### 2.1 Tool descriptions and boundaries

**The idea.** Claude chooses a tool mostly by reading the tool's description. If the description is vague, Claude must guess which tool fits.

**How you define a tool.** You, the developer, define each tool with three parts:

- `name`: the name that Claude uses when it asks for the tool.
- `description`: text that tells Claude what the tool does and when to use it.
- `input_schema`: a JSON schema for the inputs that the tool accepts.

Your application sends these definitions to Claude in each request. Claude reads the descriptions to decide which tool to ask for. If two descriptions are almost the same, Claude mixes up the tools. An example is two tools named `analyze_content` and `analyze_document` with similar descriptions.

<img alt="Five parts of a good tool description: what it does (purpose), what it accepts (inputs with example values), when to use it and when not (boundary, naming the similar tool), edge cases (limits), and what it returns (output)" src="diagrams/08-tool-description.svg" width="500">

**How to fix wrong tool choices.** Start with the smallest fix:

1. **Write longer descriptions.** Add the input format, example requests, edge cases, and the cases where Claude must use a similar tool instead.
2. **Rename tools so that their names do not overlap.** For example, rename `analyze_content` to `extract_web_results`, and say in its description that it handles web pages only.
3. **Split a general tool into specific tools.** Each new tool has clear inputs and outputs. For example, split `analyze_document` into `extract_data_points`, `summarize_content` and `verify_claim_against_source`.
4. **Check the system prompt.** A system prompt line can push Claude to the wrong tool, whatever the descriptions say. An example is "always look up the customer first when the user mentions an account."

**Example.**

- Before: `get_shipment`: "Gets shipment info."
- After: "Returns the carrier, tracking number, current location and delivery estimate for one shipment. Input: a shipment ID such as `SHP-20931`. Use it for 'where is my parcel' questions. Do not use it for order contents or prices: use `lookup_order` for those. Returns a validation error for an unknown ID format."

With the second description, Claude knows when to use the tool, when not to, and what it gets back.

> [!IMPORTANT]
> **Claude chooses the wrong tool, and the tool descriptions are thin? Improve the descriptions first.** This fixes the real cause, and it costs the least.

> [!WARNING]
> Wrong first steps:
> - You add a routing step that chooses the tool from keywords.
> - You train a separate classifier.
> - You merge the two tools into one general tool.
> - You add 8 few-shot examples but leave the short descriptions as they are.

### 2.2 Structured error responses for MCP tools

**The idea.** When a tool fails, it must tell the agent three things: what type of failure happened, whether a retry can work, and what to tell the user. The agent uses this information to choose its next step.

**The isError flag.** An [MCP](#g-mcp) server runs the tool. When the tool fails, the server still returns a result, and it sets [isError](#g-iserror)`: true` in that result. The agent reads the flag and the message, then chooses what to do next. The Claude API uses the same idea: your application sets `is_error: true` on a `tool_result` block.

<img alt="Kinds of tool error: transient (retry yes), validation (retry after a fix), business (retry no), permission (retry no), and valid empty result (not an error)" src="diagrams/09-error-types.svg" width="500">

| Type of error | Example | Can a retry work? | What the agent does |
|---|---|---|---|
| Transient | Timeout, or the service is not available | Yes | Tries again, perhaps after a short wait |
| Validation | The order ID has the wrong format | Yes, after a fix | Corrects the input, or asks the user |
| Business | The return period has ended | No | Tells the customer about the policy |
| Permission | This account cannot use this action | No | Escalates to a human, or explains |

**Structured fields.** The tool returns these fields with each error:

- `errorCategory`: the type of error from the table.
- `isRetryable`: true or false.
- A clear message. For a business error, the message uses plain words that the agent can repeat to the customer.

A general message such as "Operation failed" gives none of this information. The agent then cannot choose a good next step.

**An empty result is not an error.** Two cases look similar but are different:

- The query ran and found no match. The tool returns a normal result with an empty list.
- The query could not run, for example because of a timeout. The tool returns an error.

If the tool returns an empty list after a timeout, the agent believes that "no orders exist." It then gives the customer wrong information.

**Local recovery.** A subagent retries transient errors itself. It reports to the coordinator only the errors that it cannot fix. With each report, it sends its partial results and the steps that it tried (see 5.3).

> [!IMPORTANT]
> **A good tool error tells the agent the type of error, whether a retry can work, and what the user should hear.**

> [!WARNING]
> Wrong answers:
> - The tool returns an empty result after a timeout.
> - The agent retries a business-rule error. The rule will give the same answer every time.
> - All failures return the same general error message.

### 2.3 Tool distribution and tool_choice

**The idea.** You give each agent only the tools that its role needs. Each extra tool is one more chance for Claude to pick the wrong one. Separately, the `tool_choice` setting in your request controls whether Claude must call a tool.

**Limit the tools of each agent.**

- Claude chooses more reliably from 4 or 5 tools than from 18.
- An agent that has tools outside its role often uses them when it should not. For example, a synthesis agent that has a search tool starts to search, when its job is to combine results.
- You limit each subagent to the tools of its role with the `tools` field of its AgentDefinition.
- You replace a general tool with a narrower one. For example, replace `fetch_url` with `load_document`, which accepts only document URLs.
- Sometimes one agent often needs a tool from another role. Then you give it one narrow tool for that need. For example, you give the synthesis agent a `verify_fact` tool. Complex checks still go back through the coordinator.

**The tool_choice options.** Your application sets `tool_choice` in the request to the Claude API:

<img alt="tool_choice options: auto (Claude may call a tool or answer in text), any (must call a tool and picks which), a named tool (must call tool X), none (cannot call tools)" src="diagrams/10-tool-choice.svg" width="500">

- `{"type": "auto"}`: Claude can call a tool, or it can answer in text. Claude makes the choice. This is the default when the request has tools.
- `{"type": "any"}`: Claude must call a tool, but Claude chooses which one.
- `{"type": "tool", "name": "extract_metadata"}`: Claude must call the tool `extract_metadata`.
- `{"type": "none"}`: Claude cannot call any tool.

**How to make one tool run first.** In the first request, your application names that tool in `tool_choice`. Claude must then call it. In the next requests, your application sets `tool_choice` back to `"auto"` or `"any"`, so Claude can choose the next tools.

> [!IMPORTANT]
> **You need a tool call, not text? Set `"any"`. One tool must run before all others? Name it in `tool_choice`. An agent uses a tool that it should not? Remove the tool, and give a narrow tool if the agent really needs one.**

> [!WARNING]
> Wrong answers:
> - The prompt tells Claude not to search the web, but the agent still has the search tool. Claude can still call it.
> - You give all tools to all agents "to keep them flexible."
> - You put the tools in a certain order in the tool list and expect Claude to call them in that order.

> [!NOTE]
> The current tool-use docs say that some newer models return an error for a forced tool choice (`"any"` or a named tool). Forced tool choice also does not work with manual extended thinking. On those models, use `"auto"` with strict tool use, or use JSON outputs. The exam guide uses `"any"` and forced selection.

### 2.4 MCP servers in Claude Code and agents

**The idea.** An [MCP](#g-mcp) server is a separate program that gives tools, resources and prompts to Claude Code or to an agent. You configure each server in a file. The file that you choose decides who can use the server.

<img alt="Where an MCP server is configured: project scope in .mcp.json in the repository (team, secrets as environment variables), user scope in ~/.claude.json (personal, all projects), local scope (personal, this project only)" src="diagrams/11-mcp-scopes.svg" width="500">

| Scope | File | Who can use the server |
|---|---|---|
| Project | `.mcp.json` in the repository | Every developer who has the repository |
| User | `~/.claude.json` | Only you, in every project on your machine |

The current docs also list a **local** scope. It is the default. With local scope, only you can use the server, and only in the current project.

**Secrets.** You must not put a token in `.mcp.json`, because everybody with the repository can read it. Instead, write a variable such as `${GITHUB_TOKEN}`. Claude Code replaces the variable with its value from each developer's machine. So the file goes into the repository, and each token stays on its own machine.

```json
{
  "mcpServers": {
    "tickets": {
      "type": "http",
      "url": "https://mcp.example.com/mcp",
      "headers": { "Authorization": "Bearer ${TICKETS_TOKEN}" }
    }
  }
}
```

**Facts that the exam tests.**

- When Claude Code connects, it gets the tools of **all** configured servers. All these tools are available at the same time.
- An MCP server can give **resources**. A resource is data that the agent can read, such as a list of issue summaries, a documentation index or a database schema. With a resource, the agent sees what exists without many exploratory tool calls.
- Sometimes the agent keeps using Grep when an MCP tool would work better. Then improve the MCP tool's description. Say what the tool can do and what it returns that Grep cannot.
- For a common system such as Jira, use an existing community MCP server. Build your own server only for workflows that are special to your team.

> [!IMPORTANT]
> **A server for the whole team goes in `.mcp.json`, with secrets as `${VAR}`. A personal or test server goes in `~/.claude.json`. The agent makes too many exploratory calls? Give it a resource.**

> [!WARNING]
> Wrong answers:
> - A real token in `.mcp.json`. Everybody with the repository can read it.
> - The team's server in one developer's `~/.claude.json`. Nobody else gets it.
> - A custom server for a system that already has a maintained server.

### 2.5 Built-in tools

**The idea.** Claude Code and the Agent SDK both include a standard set of tools. Claude asks for these tools in the same way as for your own tools. The exam asks you to match each tool to its job.

<img alt="Built-in tools by job: Grep searches inside files, Glob finds files by name pattern, Read loads a whole file, Edit changes one unique spot, Write creates or replaces a whole file, Bash runs a command" src="diagrams/12-builtin-tools.svg" width="500">

| Tool | Job | Example |
|---|---|---|
| Grep | Searches the **text inside** files for a pattern | Find every place that calls `calculateTax` |
| Glob | Finds files by their **name or path** | Find all files that match `**/*.spec.ts` |
| Read | Loads a whole file | Read the module that Grep found |
| Write | Creates a file, or replaces the whole file | Write a new config file |
| Edit | Changes one place in a file. It finds the place by text that occurs only once in the file. | Change the return value of one function |
| Bash | Runs a shell command | Run the test suite |

**When Edit fails.** Edit needs a piece of text that occurs only once in the file. If the text occurs twice, Edit cannot know which place to change, so it fails. Then Claude uses Read to load the whole file and Write to save the changed version.

**Explore step by step.** Claude does not read every file first, because that fills the context with unneeded text. Instead:

1. Claude uses Grep to find the entry points.
2. Claude uses Read on the files that Grep found.
3. Claude follows the imports in those files to the next files.

**Other names for the same function.** A file can export a function again under a different name. Claude first finds all the names, then uses Grep for each name.

**Example.** The question is "Who uses `parseDate`?" Grep finds 4 places. One place is `utils/index.ts`, which exports the function again as `toDate`. A second Grep for `toDate` finds 9 more places.

> [!IMPORTANT]
> **To search the text inside files, use Grep. To find files by name, use Glob. Edit cannot find a unique piece of text? Use Read, then Write.**

> [!WARNING]
> Wrong answers:
> - Glob to find the places that call a function. Glob matches file names only.
> - Reading the whole codebase before a narrow question.
> - Trying Edit again with the same text that occurs more than once.

### 2.6 The cumulative case: a developer productivity agent

A platform team builds an agent with the Agent SDK. The agent helps engineers explore an old codebase and do routine tasks. A design that works has six parts:

1. **Tools for each role.** The exploring subagent has only Read, Grep and Glob. The subagent that changes code has Read, Edit and Write. Only the test runner has Bash. (2.3, 2.5)
2. **Exploration.** The agent uses Grep to find entry points and Read to follow imports. Then it uses Grep again for any other exported names. (2.5)
3. **MCP configuration.** The team's ticket server is in `.mcp.json`, with `${TICKETS_TOKEN}` for the token. One engineer's test server is in that engineer's own `~/.claude.json`. (2.4)
4. **Discovery.** The ticket server gives a resource with summaries of the open tickets. So the agent does not need to list the tickets one by one. (2.4)
5. **Errors.** The tools return `errorCategory` and `isRetryable`. A search that finds nothing returns an empty result, not an error. (2.2)
6. **Descriptions.** The description of the MCP code-search tool says what it returns that Grep cannot. So the agent uses it. (2.1, 2.4)

> [!WARNING]
> Each wrong design fails on one decision:
> - Every subagent has every tool. The subagents then use tools outside their role.
> - A token is in `.mcp.json`. Everybody with the repository can read it.
> - The agent reads every file before it starts. The context fills up.

---

## Module 3. Claude Code Configuration and Workflows

**Objectives.** After this module, you can:

- Place each instruction at the right CLAUDE.md level, and keep large configurations modular.
- Create team and personal slash commands and skills, with the right frontmatter.
- Use path-scoped rules for conventions that span many folders.
- Choose plan mode or direct execution from the size and risk of a task.
- Improve results with examples, tests, the interview pattern and well-grouped feedback.
- Run Claude Code in a CI/CD pipeline with structured output.

*Where this fits:* **how developers set up and run Claude Code.** Scenarios 2, 4 and 5 use it.

### 3.1 CLAUDE.md hierarchy and modular configuration

**The idea.** CLAUDE.md is a file of instructions that stay in force. Claude Code reads it at the start of each session and follows it for the whole session. The place where you save the file decides which developers get the instructions.

<img alt="CLAUDE.md levels: user file in ~/.claude/CLAUDE.md is personal; project CLAUDE.md or .claude/CLAUDE.md is shared through version control; a directory CLAUDE.md loads when Claude works in that folder; .claude/rules files are topic files, and a paths glob makes a rule load only for matching files" src="diagrams/13-claude-md-levels.svg" width="500">

| Level | Location | Who gets the instructions |
|---|---|---|
| User | `~/.claude/CLAUDE.md` | Only the developer on that machine. The file is not in version control. |
| Project | `CLAUDE.md` or `.claude/CLAUDE.md` at the root of the repository | Every developer who has the repository |
| Directory | `some/folder/CLAUDE.md` | Claude Code adds it when it works on files in that folder. |

**How the files combine.** Claude Code adds all the loaded files together. No file replaces another. If two files give different instructions, Claude's behavior becomes hard to predict. So you keep the files in agreement.

**Keep a large configuration in parts.**

- **@import.** A CLAUDE.md file can include another file with a line such as `@path/to/file`. So each package can include only the standards files that it needs. Claude Code still loads each included file in full. So imports keep the content organized, but they do not make the context smaller.
- **`.claude/rules/`.** You can split a large CLAUDE.md into topic files, such as `testing.md`, `api-conventions.md` and `deployment.md`. A rule file without a `paths` setting loads in every session, as CLAUDE.md does. For rule files with `paths`, see 3.3.

**How to find a problem.** Run the `/memory` command in Claude Code. It shows which memory files Claude Code loaded. If a new teammate does not get an instruction, check where the instruction is. It is probably in another developer's user-level file.

**Example.** `packages/billing/CLAUDE.md` contains the line `@../../standards/money-handling.md`. `packages/web/CLAUDE.md` contains `@../../standards/accessibility.md`. So Claude Code gives each package only its own standards.

> [!IMPORTANT]
> **A colleague does not get an instruction? It is probably in a personal file. Move it to the project CLAUDE.md. Claude behaves differently from session to session? Run `/memory` to see what loaded.**

> [!WARNING]
> Wrong answers:
> - New developers copy a colleague's `~/.claude/CLAUDE.md`. Each copy then changes on its own.
> - One CLAUDE.md file of 900 lines.
> - A hook for a coding convention that only needs guidance.

### 3.2 Custom slash commands and skills

**The idea.** A slash command or a skill stores a workflow that developers use again and again, such as `/review`. A developer types the command when it is needed. The place where you save the file decides who can use it.

| Scope | Commands | Skills |
|---|---|---|
| Project (in version control, for the team) | `.claude/commands/` | `.claude/skills/<name>/SKILL.md` |
| Personal (only you) | `~/.claude/commands/` | `~/.claude/skills/<name>/SKILL.md` |

**Skill settings that the exam tests.** You write these settings in the frontmatter, the YAML block at the top of `SKILL.md`:

| Setting | What it does | Use it when |
|---|---|---|
| `context: fork` | Claude Code starts a separate subagent for the skill. The main session gets only the final result. | The skill makes a lot of output, such as a codebase analysis. Or it explores ideas that you do not want in the main session. |
| `allowed-tools` | Lists the only tools that the skill can use | The skill must not do destructive actions. For example, it can read and write files but cannot use Bash. |
| `argument-hint` | Shows the developer which input the skill expects | Developers often start the skill without the input that it needs. |

In the body of the skill, Claude Code replaces `$ARGUMENTS` with the text that the developer typed after the command.

**Skill or CLAUDE.md.** Claude Code loads a skill only when a developer or Claude starts it, for one task. Claude Code loads CLAUDE.md in every session, so it is for standards that always apply.

**Your own version of a team skill.** You copy the team skill to `~/.claude/skills/` and give it a **different name**. Then you change your copy. You do not change the shared skill, because that changes it for the whole team.

**Example.** This skill checks the dependencies of one package. It runs in a separate subagent and can only read files:

```markdown
---
name: dependency-risk
description: Lists risky third-party dependencies in one package.
context: fork
allowed-tools: Read, Grep, Glob
argument-hint: [package-path]
---
Check the dependencies of $ARGUMENTS. Return the five highest risks, one line each.
```

> [!IMPORTANT]
> **For the whole team, save the skill in the repository. The skill makes a lot of output? Use `context: fork`. The skill must not use risky tools? Limit them with `allowed-tools`. Developers forget the input? Add `argument-hint`.**

> [!WARNING]
> Wrong answers:
> - You define commands inside CLAUDE.md. CLAUDE.md does not create commands.
> - You add a commands list to `.claude/config.json`. This feature does not exist.
> - You make personal changes in the shared team skill.

> [!NOTE]
> In current Claude Code, custom commands and skills are one feature. A file in `.claude/commands/` and a skill in `.claude/skills/` both create a slash command.

### 3.3 Path-specific rules

**The idea.** A rule file can name the files that it is for. Claude Code then adds the rule to the context only when Claude works on one of those files.

**How it works.** A rule file in `.claude/rules/` can start with YAML frontmatter. The frontmatter has a `paths` list of glob patterns. A glob pattern matches file paths, for example `infra/**/*.tf` matches every `.tf` file under `infra/`. Claude Code loads the rule only when Claude reads or edits a file that matches. So rules for other kinds of files stay out of the context, and Claude Code uses fewer tokens.

```markdown
---
paths:
  - "infra/**/*.tf"
---
- Pin every provider version.
- Tag every resource with owner and cost-center.
```

**Rule file or directory CLAUDE.md.** A directory CLAUDE.md applies to one folder. A rule file with a glob applies to one **type** of file, in any folder. For example, a project has test files next to the source code in 40 folders. One rule file with `**/*.test.ts` covers all of them. You do not need 40 directory CLAUDE.md files.

> [!IMPORTANT]
> **One type of file in many folders? Write one rule file in `.claude/rules/`, with a `paths` glob.**

> [!WARNING]
> Wrong answers:
> - A CLAUDE.md in every test folder.
> - One section in the root CLAUDE.md, and you hope that Claude knows when it applies.
> - A skill. A developer must remember to start it, so it does not apply automatically.

<img alt="Four places to put an instruction: CLAUDE.md for standards that always apply, a path-scoped rule for one file type wherever it lives, a skill or slash command for on-demand workflows, and a hook for code that Claude cannot skip" src="diagrams/14-instruction-surfaces.svg" width="500">

### 3.4 Plan mode or direct execution

**The idea.** In plan mode, Claude explores the code and writes a plan, but it does not change any file. You read the plan and approve it. In direct execution, Claude makes the change at once.

<img alt="Decision ladder: many files or a design choice leads to plan mode, then execute the plan; one clear small change leads to direct execution; if unsure, explore first with the Explore subagent" src="diagrams/15-plan-or-direct.svg" width="500">

| Use plan mode for | Use direct execution for |
|---|---|
| Splitting one large application into services | Fixing a bug that a stack trace points to |
| Changing a library that 45 or more files use | Adding one date check to one function |
| Choosing between two integrations that need different infrastructure | Renaming a variable in one file |

**Why plan mode helps.** Claude explores without changing files, so the exploration is safe. You review the design before any change. If the design is wrong, you find out before Claude changes many files, so you avoid expensive rework. Use plan mode for large changes, for tasks with several good approaches, for architecture decisions and for changes to many files.

**The Explore subagent.** When Claude explores a large codebase, the search output fills the main session's context. The built-in Explore subagent does the search in its own separate context. It sends back only a summary. So the main session keeps its context free for the next steps.

**Use both modes in order.** First, plan mode designs the change. Then you approve the plan, and Claude applies it with direct execution.

> [!IMPORTANT]
> **The task is large or changes the architecture from the start? Begin in plan mode.** The task is small and clear? Use direct execution.

> [!WARNING]
> Wrong answers:
> - "Begin with direct edits, and change to plan mode later," when the task is large from the start.
> - Plan mode for a one-line fix.

### 3.5 Iterative refinement techniques

**The idea.** When Claude's output is not good, the problem is often the form of your request. A different form often works better: examples, tests, or questions from Claude to you.

| Technique | Use it when | What you do |
|---|---|---|
| Input and output examples | A description in words gives different results each time | Give Claude 2 or 3 real examples of an input and the output that you expect. |
| Test-driven iteration | The behavior must be exact | Write tests first, for normal cases, edge cases and performance. Give Claude the test failures until all tests pass. |
| Interview pattern | You do not know the domain well | Ask Claude to ask you questions before it builds. For example, Claude asks how the cache is cleared, or what happens on failure. |
| Specific test cases | One edge case keeps failing | Give Claude the exact input and the expected output, such as a null value in a migration. |

**One message or several.** Some problems affect each other: a fix for one changes another. Describe all of them in one detailed message, so Claude can fix them together. If the problems are independent, fix them one at a time.

**Example.** You give Claude these examples: "Normalize part codes. `x-0042-b` becomes `X-42-B`. `X_0900` becomes `X-900`. An empty value stays empty. Never invent a code."

> [!IMPORTANT]
> **Results are not consistent? Show examples. You do not know the domain? Let Claude interview you first. Bugs affect each other? Describe them in one message.**

> [!WARNING]
> Wrong answers:
> - You write the same description in words again, with small changes.
> - You fix three linked bugs one at a time. Each fix then breaks another one.

### 3.6 Running Claude Code in CI/CD

**The idea.** A CI/CD pipeline is an automated system that runs checks on each code change. Claude Code can run as one step in the pipeline, for example to review a pull request or to write tests. No person is there to type answers, so Claude Code must run without interaction.

<img alt="CI pipeline: a new commit on a pull request, claude -p runs in the pipeline with CLAUDE.md review criteria, earlier findings and existing tests are added to the prompt, output uses --output-format json with --json-schema, and a script posts inline comments for new or still-open issues" src="diagrams/16-ci-pipeline.svg" width="500">

**Flags that the exam tests.** The pipeline starts Claude Code with these flags:

| Flag | What it does |
|---|---|
| `-p` or `--print` | Claude Code runs the prompt once, prints the result and stops. Without this flag, Claude Code waits for input, and the pipeline job stops at that point. |
| `--output-format json` | Claude Code prints its result as JSON, so a script in the pipeline can read it. |
| `--json-schema '<schema>'` | With JSON output, Claude Code makes the result match your schema. A script can then post each finding as an inline comment on the pull request. |

**Context in CI.** Claude Code reads the project CLAUDE.md in the pipeline too. So you put the test standards, the rules for test data and the review criteria there.

**A separate reviewer.** The session that wrote the code still has its own reasoning in its context. So it tends to agree with its own decisions, and it is a weak reviewer of its own code. The pipeline uses a separate Claude Code instance for the review (see 4.6).

**Runs after new commits, and test generation.**

- A developer pushes new commits, and the pipeline runs the review again. The pipeline gives Claude the findings from the last run. It asks only for issues that are new or still not fixed. So the pull request does not get the same comment twice.
- When Claude writes tests, the pipeline gives it the existing test files. So Claude does not suggest tests that already exist.

**Example.**

```bash
claude -p "Check this diff for defects and security risks. Previous findings follow.
Report only new or unresolved issues. $(cat previous-findings.json)" \
  --output-format json --json-schema "$(cat findings-schema.json)"
```

> [!IMPORTANT]
> **In a pipeline, use `-p`. For findings that a script reads, use `--output-format json` with `--json-schema`. The reviewer is never the session that wrote the code.**

> [!WARNING]
> Wrong answers:
> - Invented settings such as `CLAUDE_HEADLESS=true` or `--batch`. They do not exist.
> - The session that wrote the code reviews its own code.
> - The pipeline runs a full review again without the earlier findings. The pull request gets duplicate comments.

### 3.7 The cumulative case: a team setup and a CI review pipeline

A product team of 12 developers starts to use Claude Code for daily work and for pull request reviews. A design that works has six parts:

1. **Shared standards** are in the project CLAUDE.md. A senior developer's personal preferences stay in that developer's user file. (3.1)
2. **Standards for each package** come in through `@import` lines in each package's CLAUDE.md. (3.1)
3. **Test conventions** are in `.claude/rules/testing.md`, with `paths: ["**/*.test.*"]`. (3.3)
4. **The `/review` command** is a project skill in the repository. A skill that maps the codebase uses `context: fork` and only read tools in `allowed-tools`. (3.2)
5. **Large migrations** start in plan mode. Small bug fixes use direct execution. (3.4)
6. **The CI pipeline** runs `claude -p` with `--output-format json` and `--json-schema`. It gives Claude the earlier findings, and a new Claude instance does the review. (3.6)

> [!WARNING]
> Each wrong design fails on one decision:
> - Team rules are in a user file. The other developers do not get them.
> - Commands are in CLAUDE.md. CLAUDE.md does not create commands.
> - The CI job runs without `-p`. Claude Code waits for input, and the job stops.

---

## Module 4. Prompt Engineering and Structured Output

**Objectives.** After this module, you can:

- Write explicit criteria that cut false positives.
- Use a few targeted examples to make output consistent.
- Get schema-valid output with tool use, `tool_choice` and well-designed schemas.
- Build a validation and retry loop, and know when a retry cannot help.
- Choose between the Message Batches API and the synchronous API.
- Design independent and multi-pass reviews.

*Where this fits:* **how you get correct, structured output from Claude.** Scenarios 5 and 6 use it.

### 4.1 Explicit criteria for precision

**The idea.** A false positive is a finding that is not a real problem. When a Claude reviewer reports many false positives, the prompt must list exactly which issues to report and which issues to skip. A general instruction such as "be careful" does not help.

**Specific instructions work. General instructions do not.**

- This works: "Flag a comment only when its claim is different from what the code does."
- This does not work: "Check that comments are accurate."
- General instructions such as "be conservative" or "report only high-confidence findings" do not reduce false positives.

**One noisy category harms all categories.** Suppose one category of finding gives many false positives. Developers then stop trusting **every** category, also the categories that are accurate.

**What you write in the reviewer's prompt.**

- A list of what to report, such as bugs and security problems. A list of what to skip, such as small style issues and patterns that the file uses everywhere.
- A definition for each severity level, with a real code example for each level.

**What you do with a noisy category.** Turn the category off for a time, so developers trust the other findings again. Improve the prompt for that category. Then turn it on again.

**Example.** A review prompt with report and skip lists, and an example for each severity:

```text
REPORT: wrong results, injection, access-control gaps, data loss
SKIP: naming, formatting, patterns used consistently in this file
HIGH:   query built from user input  -> db.run("DELETE FROM t WHERE id=" + id)
MEDIUM: unhandled promise           -> sendEmail(user); return ok
LOW:    value that may be undefined  -> order.customer.phone
```

> [!IMPORTANT]
> **Too many false positives? Write explicit lists of what to report and what to skip, with an example for each severity.** Confidence thresholds and "be careful" do not work.

> [!WARNING]
> Wrong answers:
> - "Report only findings with 90% confidence." Claude's stated confidence does not make the findings more accurate.
> - Run the review three times and keep only the findings that appear in most runs. This removes real bugs that Claude finds only in some runs.

### 4.2 Few-shot prompting

**The idea.** Few-shot prompting means that you put a few worked examples in the prompt. This is the most reliable way to make Claude's format and judgment consistent. It helps most with difficult cases.

**When to add examples.** You already wrote detailed instructions, but Claude's output still changes from run to run.

**What good examples do.**

- **They show unclear cases.** Use 2 to 4 targeted examples. Each example says *why* one action was correct and why a likely alternative was wrong.
- **They show the exact output format**, such as location, issue, severity and suggested fix.
- **They show the difference between acceptable code and real problems.** This reduces false positives.
- **They show different document layouts.** An example is a document with citations in the text, next to a document with a bibliography at the end. This also helps Claude find fields that are present, so it returns fewer empty or null values.
- **They teach the reason behind the choice.** So Claude can handle new cases too, not only cases that look like the examples.

**Example.** This example teaches a support agent when it can skip `get_customer`:

```xml
<example>
  <request>My order 5521 arrived broken</request>
  <action>lookup_order(5521)</action>
  <why>The order number identifies the account. get_customer is not needed first.</why>
</example>
```

> [!IMPORTANT]
> **Claude's format or judgment changes from run to run? Add 2 to 4 focused examples, each with its reason.**

> [!WARNING]
> Wrong answers:
> - Many copies of the easy case. They do not teach Claude the difficult cases.
> - Examples without the reason. Claude then copies details on the surface, not the judgment.

### 4.3 Structured output with tool use and JSON schemas

**The idea.** You need Claude to return data in a fixed structure. You define a tool whose `input_schema` is the structure that you want. Claude "calls" the tool, and the input that Claude writes for the tool is your data. Your application reads that input. It never runs the tool.

**Why tool use.** To get output that matches a schema every time, a tool with a JSON schema is the most reliable method. Claude writes the tool input as structured data, so JSON syntax errors do not occur.

**What a schema does not catch.** Output that matches the schema can still have wrong values. For example, the sum of the line items is not equal to the total. Or a value is in the wrong field. These are **semantic** errors, which means errors in meaning. Your application code must check for them (4.4).

**tool_choice for extraction.** Your application sets `tool_choice` in the request:

| Situation | Setting |
|---|---|
| You have several extraction schemas, and you do not know the document type | `"any"`: Claude must call an extraction tool, and Claude selects the tool. |
| One extraction must run before the next step | `{"type": "tool", "name": "extract_metadata"}` |
| Claude can answer in text | `"auto"`. Claude may not call the tool, so you do not always get structured output. |

**How to design the schema.**

- **Required or optional fields.** Sometimes the source document does not contain a value. Then make the field optional or nullable, such as `"type": ["string", "null"]`. If the field is required, Claude may invent a value to fill it.
- **Enums.** An enum is a fixed list of allowed values. If new categories can appear, add `"other"` and a free-text field for the detail. Add `"unclear"` for cases that Claude cannot decide.
- **Format rules.** Write the format rules, such as the date format and the currency, in the prompt as well as in the schema. This helps Claude convert source data that has mixed formats.

**Example.** A tool definition for receipts. Your application never runs this tool. It only reads the input that Claude writes:

```json
{
  "name": "extract_receipt",
  "input_schema": {
    "type": "object",
    "properties": {
      "merchant": {"type": "string"},
      "purchase_date": {"type": ["string", "null"], "description": "ISO date; null when the receipt shows none"},
      "category": {"type": "string", "enum": ["travel", "meals", "equipment", "other", "unclear"]},
      "category_detail": {"type": ["string", "null"]},
      "stated_total": {"type": "number"},
      "calculated_total": {"type": "number"},
      "conflict_detected": {"type": "boolean"}
    },
    "required": ["merchant", "category", "stated_total", "calculated_total", "conflict_detected"]
  }
}
```

> [!IMPORTANT]
> **You need output that matches the schema every time? Use tool use with a JSON schema. A value can be missing from the source? Make its field nullable.**

> [!WARNING]
> Wrong answers:
> - Every field is required. Claude then invents values that are not in the source.
> - "The JSON is valid, so the numbers are correct." A schema checks structure, not meaning.
> - A regular expression that finds JSON inside Claude's text answer.

> [!NOTE]
> Current docs add two more options. **Strict tool use** means `"strict": true` on a tool. **JSON outputs** means a schema for Claude's text answer. Some models do not accept a forced `tool_choice`. On those models, these two options give the same guarantee of structure.

### 4.4 Validation, retry and feedback loops

**The idea.** Your application checks every extraction in code. If a check fails, your application sends the exact errors back to Claude and asks again. There is one exception: if the data is not in the source, a retry cannot help.

<img alt="Extraction with retry: document in, extract with a tool and JSON schema, validate in code, and if invalid loop back with the errors; if valid, store it and send low confidence to a human" src="diagrams/17-extraction-retry.svg" width="500">

**A retry with the errors.** Your application sends a new request to Claude with three things:

1. The source document.
2. The output that failed the check.
3. Each error that the check found, by name.

"Try again, and be more careful" is not useful feedback. Claude does not know what to fix.

**When a retry works, and when it cannot.**

| A retry works | A retry cannot work |
|---|---|
| The date has the wrong format. | The value is only in another document that your application did not send. |
| A number is stored as text. | The source never gives the value. |
| A value is in the wrong field. | |

**Fields that check the source.** You add `calculated_total` to the schema, next to `stated_total`. Claude adds up the line items for `calculated_total` and copies the printed total into `stated_total`. You also add a `conflict_detected` boolean. When the two totals are different, Claude sets it to true. So Claude reports source data that does not agree with itself.

**Feedback on review findings.** You add a `detected_pattern` field to each review finding. Developers dismiss some findings. You can then see which code patterns cause the false positives, and improve the prompt for those patterns.

> [!IMPORTANT]
> **A retry helps only when the answer is in the document that Claude already has.**

> [!WARNING]
> Wrong answers:
> - Three retries for an ID that is only in an attachment that your application did not send.
> - A retry that does not name the errors.
> - Handling syntax errors and semantic errors in the same way. A schema prevents syntax errors. Only your code checks finds semantic errors.

### 4.5 Batch processing

**The idea.** The [Message Batches API](#g-batches) lets your application send many requests at once. It costs half as much as normal requests, but the results can take many hours. So use it only when nobody waits for the result.

<img alt="Batch or synchronous: the synchronous API for someone waiting, pre-merge checks and multi-turn tool loops; the Message Batches API is 50% cheaper, takes up to 24 hours with no latency SLA, has no tool loop inside a request, and matches results by custom_id" src="diagrams/18-batch-or-sync.svg" width="500">

| Fact | Detail |
|---|---|
| Cost | 50% of the normal price |
| Time | Up to 24 hours. There is no guaranteed response time. |
| Tools | A batch request cannot run a tool loop. Your application cannot run a tool in the middle of a request and send the result back. |
| Matching | Your application gives each request a `custom_id`. The results can come back in any order, and the `custom_id` tells your application which result belongs to which request. |

**When to use it.** Use it for jobs where a delay is acceptable, such as reports at night, weekly audits and scheduled test generation. Do not use it for work that blocks a person or a process, such as a required check on a pull request.

**How to check a deadline.** The worst-case time is the time between two submissions plus 24 hours. For example, the results must be ready within 30 hours:

- If your application submits a batch every 8 hours, the worst case is 8 + 24 = 32 hours. This misses the deadline.
- If your application submits a batch every 4 hours, the worst case is 4 + 24 = 28 hours. This meets the deadline.

**Failed requests.** Your application finds the failed requests by their `custom_id`. It fixes them and sends only those requests again. For example, it splits a document that was too long for the context.

**Before a large batch.** First, run the prompt on a small sample and improve it. More requests then succeed the first time, so you send fewer requests again.

> [!IMPORTANT]
> **Someone waits for the result? Use the synchronous API. Nobody waits? Use the Message Batches API.**

> [!WARNING]
> Wrong answers:
> - A batch for a check before a merge, "with a fallback if it times out." The developer must wait up to 24 hours.
> - Sending the whole batch again because a few requests failed.
> - Worrying about the order of the results. Use `custom_id` to match them.

### 4.6 Multi-instance and multi-pass review

**The idea.** When Claude checks its own output in the same session, it usually approves it. A new Claude instance, which did not write the output, finds more problems. A large review also works better as several smaller passes.

<img alt="Multi-pass review: a generator session writes the change, a fresh instance runs per-file passes for local bugs, then an integration pass for data flow across files, then a confidence for each finding with low confidence going to a human" src="diagrams/19-multi-pass-review.svg" width="500">

- **Self-review is weak.** The session that wrote the code still has its own reasoning in its context. So it seldom questions its own decisions. An instruction such as "review your work" does not fix this. Extended thinking does not fix it either.
- **Independent review.** A second Claude instance does not have the first instance's reasoning. So it finds small problems more often.
- **Several passes.** The reviewer checks each file alone for local problems. Then a last pass follows the data from file to file. With smaller passes, each file gets full attention, and the findings do not contradict each other.
- **Route by confidence.** In a check pass, Claude gives a confidence level for each finding. Your application sends the findings with low confidence to a human.

> [!IMPORTANT]
> **A new instance and smaller passes make the review better.** A bigger model or a longer prompt does not.

> [!WARNING]
> Wrong answers:
> - You tell the author session to "check its code again."
> - You use a larger context window to fix uneven attention across 14 files.

### 4.7 The cumulative case: a structured data extraction system

A finance team extracts fields from supplier invoices, receipts and credit notes. An accounting system then uses the data. A design that works has six parts:

1. **Extraction.** Your application uses tool use with a JSON schema. There are three extraction tools, one for each document type. `tool_choice: "any"` makes Claude call one of them when the document type is not known. (4.3)
2. **The schema.** Fields that can be missing are nullable. The expense type is an enum with `"other"` and a detail field, and with `"unclear"`. (4.3)
3. **Examples.** Three targeted examples show a scanned receipt, an invoice with many pages and a credit note. (4.2)
4. **Validation.** Your application checks in code that the line items add up. The schema has `calculated_total`, `stated_total` and `conflict_detected`. (4.4)
5. **Retry.** When a check fails, your application sends back the document, the output and the exact errors. It does not retry values that are missing from the source. (4.4)
6. **Volume.** Your application sends the documents that build up during the day as one batch at night, through the Message Batches API. It sends failed requests again by `custom_id`. When a user uploads a document and waits, your application uses the synchronous API. (4.5)

> [!WARNING]
> Each wrong design fails on one decision:
> - Every field is required. Claude then invents values.
> - "Valid JSON is correct data." Semantic errors then go into the accounting system.
> - A batch for a user who waits for the result on the screen.

---

## Module 5. Context Management and Reliability

**Objectives.** After this module, you can:

- Keep exact facts intact through long conversations, and trim noisy tool output.
- Set clear escalation triggers, and handle ambiguity without guessing.
- Report errors between agents so the coordinator can recover.
- Keep long codebase exploration on track with scratchpads, subagents and compaction.
- Design human review with calibrated confidence and stratified sampling.
- Keep claim-source links and handle conflicting sources in synthesis.

*Where this fits:* **how a system stays correct in long or complex work.** Scenarios 1, 2, 3 and 6 use it.

### 5.1 Preserving critical information in long interactions

**The idea.** In a long conversation, exact details get lost. Your application must keep the important facts in a block that it sends unchanged with every request.

<img alt="Context layout for a long case: system prompt at the top, then a case facts block kept exact and never summarized, a short summary of older turns, recent turns in full, and tool results trimmed to the needed fields" src="diagrams/20-case-facts.svg" width="500">

**How details get lost.**

- **Repeated summaries.** To save space, your application can replace old turns with a summary. Each summary can change an exact value into a vague one. For example, "refund of 129.00 by 12 March" becomes "a refund soon." Amounts, percentages, dates and promises to the customer are most at risk.
- **Lost in the middle.** Claude pays the most attention to the start and the end of a long input. Claude can miss content in the middle.
- **Too much tool output.** One order lookup can give back more than 40 fields, but Claude needs only about 5. Each result stays in the conversation, so the context fills with data that is not needed.
- **Missing history.** The Claude API does not remember earlier requests. Your application must send the complete conversation with every request. If it does not, Claude loses track of the conversation.

**What your application does.**

- **It keeps a case facts block.** The block holds IDs, amounts, dates, statuses and promises. Your application sends it in every request, outside the history that it summarizes. If the customer has several issues, each issue gets its own entry in the block.
- **It trims tool output.** Your application keeps only the useful fields of a tool result before it adds the result to the conversation.
- **It puts a summary first.** When your application gives Claude a large input made from many parts, it puts a summary of the key findings at the start. It also gives each part a clear header.
- **It asks subagents for structured output.** Sometimes the next agent has little space in its context. Then the coordinator asks each subagent for structured findings with dates, source locations and notes on method. It does not ask for long explanations of the subagent's reasoning.

**Example.** Your application sends this block in every request. It never summarizes the block:

```text
<case_facts>  (sent every turn, never summarized)
account: A-7731 (verified)
issue 1: invoice 2290, charged 129.00 instead of 99.00, credit pending
issue 2: order 8812, wrong size, exchange requested
promised: credit visible by 2026-03-12
</case_facts>
```

> [!IMPORTANT]
> **Keep exact facts in a structured block that no summary changes. Remove data that is not needed before it goes into the context.**

> [!WARNING]
> Wrong answers:
> - Your application summarizes everything, also the amounts.
> - Your application keeps all 40 fields "in case Claude needs them."
> - Your application puts the key result in the middle of a long input.

### 5.2 Escalation and ambiguity resolution

**The idea.** Escalation means that the agent passes the case to a human. The agent escalates for one of three reasons:

1. The customer asks for a human.
2. The policy does not cover the request.
3. The agent cannot make progress.

A frustrated customer or a complex case is not, alone, a reason to escalate.

<img alt="When to escalate: a request for a human leads to immediate escalation; if the policy is silent or an exception is needed, escalate with a structured handoff; if the agent is stuck, escalate and say what was tried; otherwise resolve, acknowledge frustration, ask for another identifier when several customers match" src="diagrams/21-escalation.svg" width="500">

| Situation | What the agent does |
|---|---|
| The customer asks for a human. | It escalates at once. It does not investigate first. |
| The customer is frustrated, but the issue is simple and the agent can solve it. | It says that it understands the frustration and offers the solution. If the customer asks for a human again, it escalates. |
| The policy does not cover the request, or it is not clear. | It escalates. For example, the customer asks the store to match a competitor's price, but the policy covers only the store's own price changes. |
| The agent cannot make progress. | It escalates, and it says what it tried. |
| Two or more customers match the lookup. | It asks the customer for another identifier, such as an email address or an order number. It does not guess which customer is correct. |

**Bad reasons to escalate.** A sentiment score measures the customer's mood, not how difficult the case is. Claude's own confidence rating is not reliable either: Claude can be confident and wrong on difficult cases.

**How you set the rules.** Write clear escalation rules in the agent's system prompt. Add a few examples of cases to escalate and cases to solve.

> [!IMPORTANT]
> **The agent escalates when the customer asks for a human, when the policy has a gap, or when it cannot make progress.** It does not escalate because of a sentiment score or its own confidence rating.

> [!WARNING]
> Wrong answers:
> - The agent escalates when a sentiment score drops.
> - The agent escalates when its confidence is below 7 out of 10.
> - Two customers match, and the agent picks the newest account.
> - You train a classifier before you write clear escalation rules.

### 5.3 Error propagation in multi-agent systems

**The idea.** When a subagent cannot finish its task, it reports to the coordinator. The report says exactly what failed, and it includes all the results that the subagent did get. The coordinator then decides what to do next.

<img alt="Error propagation: a subagent hits a timeout, retries locally, still fails and reports up with failure type, query tried, partial results and alternatives; the coordinator decides; the report marks coverage gaps" src="diagrams/22-error-propagation.svg" width="500">

**What the error report contains.**

- The type of failure, such as a timeout.
- The query that the subagent tried.
- Any partial results that it got.
- Other options, such as another source.

With this report, the coordinator can choose to retry later, try another source, or continue with the partial results.

**Two wrong patterns.**

1. **Hiding the error.** The subagent returns an empty result and marks it as a success. The coordinator then believes that there was nothing to find.
2. **Stopping everything.** The whole workflow stops because one subagent failed. All the other results are lost.

**A failed search or an empty result.** These are different, and the subagent reports them differently:

- A timeout means that the search did not run. The coordinator must decide whether to retry.
- A search that ran and found nothing is a valid result.

**Notes on coverage.** The synthesis subagent marks which findings have strong support. It also names the areas where information is missing because a source was not available.

**Example.** A search subagent sends this report to the coordinator after two failed retries:

```json
{"status": "partial", "failure_type": "timeout", "query": "EU battery recycling rules 2026",
 "retries": 2, "partial_results": [{"claim": "...", "source": "..."}],
 "alternatives": ["search the regulator's site", "use the 2025 policy review"]}
```

> [!IMPORTANT]
> **The subagent retries transient errors itself. It reports the errors that it cannot fix to the coordinator, with what it tried and what it got.** A short message such as "search unavailable" does not give the coordinator enough to act on.

> [!WARNING]
> Wrong answers:
> - The subagent catches a timeout and returns `[]` as a success.
> - The coordinator stops the whole research job because of one timeout.
> - The subagent returns a general error message with no details.

### 5.4 Context in large codebase exploration

**The idea.** In a very long session, Claude gradually loses its earlier findings. Three things help: Claude writes its findings to a file, subagents do the searches that make a lot of output, and the developer compacts the conversation.

**Signs that Claude is losing track.** Claude's answers do not agree with its earlier answers. Claude talks about "typical patterns" in place of the specific classes that it found earlier.

**What helps.**

- **A scratchpad file.** Claude writes its key findings to a file, such as `findings.md`. For later questions, Claude reads the file again.
- **Subagents for narrow questions.** The main agent gives specific questions to subagents. Examples are "find all test files" and "trace the dependencies of the refund flow." The subagents do the searches in their own contexts. The main agent keeps the overall view.
- **A summary after each phase.** When one phase of the work ends, the main agent summarizes what it found. It puts that summary in the starting prompt of the subagents for the next phase.
- **`/compact`.** The developer runs this command in Claude Code. It makes the conversation shorter when long search output fills it.
- **Recovery after a crash.** Each agent writes its state to a file at a fixed location. If the system crashes, the coordinator loads a [manifest](#g-manifest), which is a list of those saved states. It then puts each state into the prompt of the agent that restarts. So the agents continue from where they stopped.

**Example.** Claude writes this scratchpad during a long investigation:

```text
findings.md
- InvoiceService.finalize() calls TaxEngine.apply() (src/tax/engine.ts, line 112)
- Rounding happens twice: in TaxEngine and in PdfRenderer  <- likely bug
- Open question: does CreditNoteService reuse the same rounding?
```

> [!IMPORTANT]
> **Claude loses track in a long exploration? Write the findings to a file, give the searches with a lot of output to subagents, and compact the conversation.**

> [!WARNING]
> Wrong answers:
> - You accept a general answer such as "the usual service layer" late in a long session. It shows that Claude lost track of the specific findings.
> - You restart a crashed multi-agent run from the beginning. The saved state lets the agents continue.

### 5.5 Human review workflows and confidence calibration

**The idea.** Before you reduce human review of Claude's output, check the results for each document type and each field. An average for all documents is not enough.

<img alt="Routing extractions to human review: extraction with field-level confidence; route by confidence, with low confidence or conflicting sources to a human first; a stratified random sample of accepted results still goes to humans; measure accuracy by document type and field, then recalibrate thresholds" src="diagrams/23-review-routing.svg" width="500">

**An average can hide problems.** An overall accuracy of 97% can hide one document type or one field with poor results.

**What you do.**

- **Keep a stratified random sample.** Your application sends a random sample of the high-confidence extractions to humans too. "Stratified" means that the sample includes every document type. This sample shows the real error rate, and it finds new types of error.
- **Get a confidence for each field.** Claude gives a confidence value for each field that it extracts. You set the threshold for human review with a labeled test set: documents where you already know the correct answers. You do not guess the threshold.
- **Measure accuracy for each segment.** Before you automate one document type, check the accuracy for that type and for each field.
- **Give reviewers the most important items first.** Your application sends these to humans first: extractions with low confidence, and documents that are not clear or that contradict themselves.

**Example.**

| Segment | Accuracy | Decision |
|---|---|---|
| All documents | 97.2% | This average hides the problem. |
| Typed invoices | 99.3% | Automate, and keep the random sample. |
| Photos of receipts | 95.8% | Humans review the fields with low confidence. |
| Handwritten delivery notes | 72.4% | Humans review every document. |

> [!IMPORTANT]
> **Before you reduce human review: check accuracy for each segment, set thresholds with labeled data, and keep the random sample.**

> [!WARNING]
> Wrong answers:
> - You remove human review because the overall accuracy is high.
> - You trust Claude's raw confidence values without testing them against labeled data.
> - You sample only the low-confidence items. Then you never measure the error rate of the items that your application accepts.

### 5.6 Provenance and uncertainty in multi-source synthesis

**The idea.** Provenance means where a fact came from. Each claim in a report must keep a link to its source. When two sources give different values, the report shows both values. It does not silently choose one.

<img alt="Provenance through synthesis: subagent findings carry source, quote and date; document analysis keeps and marks conflicting values; the coordinator decides how to reconcile; synthesis keeps the claim-source map; the report separates established and contested findings" src="diagrams/24-provenance.svg" width="500">

**How the link to the source gets lost.** A subagent summarizes many findings into a short text. The summary drops the information about which source supports which claim.

**What the agents do.**

- **They keep a link from each claim to its source.** For each claim, the search subagent records the URL or document name and a short quote. The synthesis subagent keeps these links when it combines the findings.
- **They show conflicts.** Two reliable sources can give different numbers. The report then shows both numbers, marks the conflict and cites each source. The document analysis subagent marks each conflict when it finishes. The coordinator decides how to handle each conflict before synthesis starts.
- **They record dates.** Each finding includes the date when the source was published or when the data was collected. Two values from different years are not a contradiction. The value may have changed over time.
- **They separate strong findings from disputed findings.** The report puts findings with strong support apart from findings that sources disagree on. It keeps the original descriptions and the notes on method.
- **They use a format that fits the content.** Financial data goes into tables. News goes into normal text. Technical findings go into structured lists. The report does not force all content into one format.

**Example.** Source A is a national survey with data from 2023. It says that 28% of households own an e-bike. Source B is an industry report with data from 2025. It says 37%. The report shows both values with their dates. It describes the difference as a likely increase over time, not a conflict.

> [!IMPORTANT]
> **Never choose between sources silently. Show each value with its source and date.**

> [!WARNING]
> Wrong answers:
> - The report gives the average of two conflicting numbers.
> - The report removes citations to save space.
> - The report uses the more recent source and does not say so.
> - The report puts all content into the same type of bullet list.

### 5.7 The cumulative case: a multi-agent research system

A consulting team builds a research system. A coordinator gives tasks to four subagents: web search, document analysis, synthesis and report writing. Each report must be complete and must cite its sources. A design that works has six parts:

1. **Context space.** The search subagents return structured findings, not full web pages. Each finding has a claim, a quote, a source and a date. (5.1)
2. **Order of the input.** The input to the synthesis subagent starts with a summary of the key findings. Each part has a header. (5.1)
3. **Errors.** When a search times out, the search subagent retries it. If it still fails, the subagent reports the failure type, the query, the partial results and other options. The job continues. (5.3)
4. **Coverage.** The report shows which areas have strong support and which areas have gaps. (5.3)
5. **Provenance.** The links from claims to sources stay through synthesis. When statistics conflict, the report shows both values, with their sources and dates. (5.6)
6. **Long runs.** Each agent writes its state to a file at a fixed location. After a crash, the coordinator loads the manifest, and the agents continue. (5.4)

> [!WARNING]
> Each wrong design fails on one decision:
> - A search subagent returns an empty result after a timeout. The report then has gaps that nobody sees.
> - The report gives the average of two conflicting numbers. The link to the sources is lost.
> - After a crash, the system starts again from zero. All the earlier work is lost.

---

## Cross-Module Decision Rules and Traps

Wrong options are seldom silly. Most wrong options are good actions for a different problem. Others are a larger fix than the problem needs. Each rule below has two parts: *what the scenario shows*, and *what the correct answer does*. When two answers still look equally good, choose the one that fixes the root cause with the smallest change.

**Agents and orchestration (Module 1)**

- **The agent loop stops too early or never stops:** your application must read `stop_reason`. It loops again on `tool_use` and stops on `end_turn`.
- **A step "usually" happens in the correct order, and money or identity is at risk:** your application enforces the order with a prerequisite gate or a hook. A stronger prompt is not enough.
- **An action above a limit, such as a large refund, must never happen without approval:** a `PreToolUse` hook denies the call and tells Claude to escalate.
- **Tools return dates and codes in mixed formats:** a `PostToolUse` hook converts them to one format before Claude reads them.
- **The report misses whole subtopics:** the coordinator split the task too narrowly. Fix the coordinator's split.
- **A subagent "does not know" earlier findings:** the coordinator must put the findings into the subagent's prompt, as structured data.
- **Subagents that should run in parallel run one after another:** the coordinator must write several Task calls in one response.
- **The coordinator does all the work itself:** its `allowedTools` list does not include `"Task"`.
- **A human support agent cannot act on an escalated case:** the agent must send a structured handoff summary.
- **You resume a session after code changes:** tell Claude which files changed. If the old context is mostly out of date, open a new session and give it a summary.
- **You want to compare two approaches from one analysis:** fork the session with `fork_session`.

**Tools and MCP (Module 2)**

- **Claude chooses the wrong one of two similar tools:** improve the tool descriptions first. Then rename or split the tools if needed.
- **The agent retries an action that can never succeed:** the tool must return `errorCategory` and `isRetryable: false`.
- **A tool returns "no results" after a timeout:** the tool must return an error, not an empty list.
- **An agent uses a tool outside its role:** remove the tool from that agent. If the agent often needs it, give it one narrow tool.
- **You need structured output, not text:** set `tool_choice: "any"`. One tool must run first: name it in `tool_choice`.
- **The team shares an MCP server that needs a token:** put the server in `.mcp.json`, with the token as `${VAR}`. A personal server goes in `~/.claude.json`.
- **The agent uses Grep when an MCP tool is better:** improve the MCP tool's description.
- **The agent makes many tool calls only to see what exists:** the MCP server gives a resource.
- **Claude must find the places that call a function:** use Grep. To find files by name, use Glob. Edit fails because the text is not unique: use Read, then Write.

**Claude Code (Module 3)**

- **A new teammate does not get an instruction:** the instruction is in a user-level file. Move it to the project CLAUDE.md.
- **Every developer needs a command after they clone the repository:** save it in `.claude/commands/` or `.claude/skills/` in the repository.
- **A skill's output fills the main session:** set `context: fork` in the skill.
- **A skill must not run destructive tools:** limit its tools with `allowed-tools`.
- **Test files in many folders need the same conventions:** write one `.claude/rules/` file with a `paths` glob.
- **The change is large, changes the architecture or has several possible approaches:** use plan mode. One clear fix: use direct execution.
- **Search output fills the context:** let the Explore subagent do the search.
- **A description in words gives different results each time:** give Claude 2 or 3 examples of input and output.
- **The CI job stops and waits:** add `-p`. A script must read the CI output: add `--output-format json` with `--json-schema`.
- **The pull request gets the same comments again after new commits:** add the findings from the last run to the prompt. Ask Claude to report only issues that are new or still open.

**Prompts and output (Module 4)**

- **The reviewer reports too many false positives:** write explicit lists of what to report and what to skip. "Be conservative" does not work.
- **One noisy category makes developers distrust all findings:** turn that category off while you fix its prompt.
- **Claude's format or judgment changes from run to run:** add 2 to 4 targeted examples, each with its reason.
- **Claude invents values for fields that are not in the source:** make those fields nullable.
- **The JSON is valid, but the numbers are wrong:** your application checks the meaning in code, with `calculated_total` and `conflict_detected`.
- **A retry keeps failing:** check whether the information is in the document at all.
- **You want to reduce the cost of a nightly job:** use the Message Batches API. A check that blocks a merge: use the synchronous API.
- **The session that wrote the code also reviews it:** use a separate Claude instance for the review.
- **A review of 14 files gives shallow or contradictory findings:** do one pass for each file, then one integration pass.

**Context and reliability (Module 5)**

- **Amounts and dates change during a long chat:** your application keeps them in a case facts block, outside the summary.
- **Tool output fills the context:** your application keeps only the needed fields before it adds a result.
- **Claude misses findings in the middle of a long input:** put the key findings first, and use section headers.
- **The customer asks for a human:** the agent escalates at once.
- **The policy does not cover the request:** the agent escalates.
- **Several customers match the lookup:** the agent asks for another identifier.
- **The agent escalates at the wrong times:** write explicit escalation rules with examples. Do not use a sentiment score or Claude's own confidence rating.
- **A subagent fails:** it retries locally. Then it sends the coordinator a structured error report with its partial results.
- **Claude loses track in a long exploration:** use scratchpad files, subagents and `/compact`.
- **Overall accuracy is high, and you plan to reduce human review:** first check accuracy for each document type and each field.
- **Two sources give different values:** the report keeps both values, with their sources and dates.

---

## Rapid Recall

Read each line aloud. If you cannot explain a line, go back to its section.

**Module 1**

- **The loop:** on `tool_use`, your application runs the tools, adds the results and calls Claude again. On `end_turn`, it stops.
- **Tool results:** your application sends all `tool_result` blocks in one user message. Each block carries the `tool_use_id` of its request.
- **Hub and spoke:** the coordinator sends and receives every message. No subagent sends a message to another subagent.
- **AgentDefinition:** a description, a prompt, a tool list and an optional model.
- **Subagent context:** a subagent knows only its prompt. It gets nothing else from the coordinator.
- **Parallel subagents:** the coordinator writes several Task calls in one response.
- **Enforcement:** gates and hooks make a rule hold every time. Prompts only guide Claude.
- **Hooks:** `PreToolUse` can block or change a call. `PostToolUse` cleans the result before Claude reads it.
- **Decomposition:** chain the steps that you know. Plan unknown work while it happens.
- **Sessions:** resume when the old context is still true. Fork to compare approaches. Start fresh with a summary when the context is out of date.

**Module 2**

- **A good tool description:** purpose, inputs, limits of use, edge cases and output.
- **Types of tool error:** transient, validation, business and permission.
- **Error fields:** `isError`, `errorCategory`, `isRetryable` and a message.
- **An empty result is not an error.** It means that the query ran and found nothing.
- **Tools for each agent:** Claude chooses better from 4 or 5 tools than from 18.
- **tool_choice:** with `auto`, Claude may call a tool. With `any`, it must call a tool. With a named tool, it must call that tool.
- **MCP scopes:** `.mcp.json` for the team, `~/.claude.json` for you only, `${VAR}` for secrets.
- **Built-in tools:** Grep searches text in files. Glob finds files by name. Read and Write work on whole files. Edit changes one unique place. Bash runs commands.

**Module 3**

- **CLAUDE.md levels:** user, project and directory.
- **A large configuration in parts:** `@import` and `.claude/rules/`.
- **See which files loaded:** `/memory`.
- **Skill settings:** `context: fork`, `allowed-tools` and `argument-hint`.
- **Rules for a file type:** a `paths:` glob in a `.claude/rules/` file.
- **Plan mode:** for large changes, architecture and several possible approaches. Direct execution: for small, clear changes.
- **Better results:** examples, tests first, the interview pattern, and one message for linked bugs.
- **CI flags:** `-p`, `--output-format json` and `--json-schema`.

**Module 4**

- **Fewer false positives:** lists of what to report and skip, with an example for each severity.
- **Few-shot:** 2 to 4 targeted examples, each with its reason.
- **Structured output:** tool use with a JSON schema. It prevents syntax errors but not semantic errors.
- **Schema design:** a nullable field when the value can be missing. An enum with `other` and `unclear`.
- **A useful retry:** the document, the failed output and the exact errors.
- **Message Batches API:** 50% of the cost, up to 24 hours, no guaranteed time, `custom_id`, no tool loop.
- **Review:** a new instance, one pass for each file, then an integration pass.

**Module 5**

- **Context risks:** summaries make facts vague, the middle of a long input gets missed, and tool output fills the context.
- **Case facts:** your application keeps exact facts outside the summary.
- **Reasons to escalate:** a request for a human, a gap in the policy, or no progress.
- **Not reasons to escalate:** a sentiment score, or Claude's own confidence rating.
- **Error report:** the failure type, the query, the partial results and other options.
- **Long exploration:** a scratchpad file, subagents, summaries after each phase, `/compact` and manifests.
- **Human review:** a stratified sample, a confidence for each field, thresholds set with labeled data, and accuracy for each segment.
- **Provenance:** a link from each claim to its source, both values when sources conflict, and dates.

---

## Glossary

- <a id="g-agentdefinition"></a>**AgentDefinition:** the Agent SDK configuration of one subagent type: description, system prompt, allowed tools and optional model.
- <a id="g-agentic-loop"></a>**Agentic loop:** the code in your application that sends a request to Claude, runs the tools that Claude asks for, adds the results and sends the next request. It repeats until `stop_reason` is `end_turn`.
- <a id="g-agent-sdk"></a>**Agent SDK:** Anthropic's library that runs the agent loop, tools, hooks and subagents for you. Python and TypeScript.
- <a id="g-ai-fluency"></a>**AI Fluency competencies:** four habits from the AI Fluency course. *Delegation:* you decide which work the AI does. *Description:* you tell the AI clearly what you want. *Discernment:* you check the AI output. *Diligence:* you take responsibility for the result.
- <a id="g-allowedtools"></a>**allowedTools:** the list of tools that an agent can use without asking for permission. A coordinator needs `"Task"` in this list to start subagents.
- <a id="g-argument-hint"></a>**argument-hint:** skill frontmatter that shows what to type after the command.
- <a id="g-allowed-tools"></a>**allowed-tools:** skill frontmatter that limits which tools the skill may use.
- <a id="g-batches"></a>**Message Batches API:** an asynchronous API at half price. Up to 24 hours, no latency guarantee, `custom_id` per request.
- <a id="g-case-facts"></a>**Case facts block:** a structured block of exact facts, such as IDs, amounts and dates. Your application sends it with every request and never summarizes it.
- <a id="g-claude-md"></a>**CLAUDE.md:** persistent instructions that Claude Code reads at session start. Levels: user, project and directory.
- <a id="g-compact"></a>**/compact:** a Claude Code command that summarizes the conversation to free context.
- <a id="g-context"></a>**Context:** all the text that Claude can see in one request: the system prompt, the conversation, the tool definitions and the tool results. It has a size limit. As it gets longer, Claude gives less attention to each part.
- <a id="g-context-fork"></a>**context: fork:** skill frontmatter that runs the skill in an isolated subagent context. Only the result returns.
- <a id="g-coordinator"></a>**Coordinator:** the agent that splits a task, delegates to subagents, and combines and checks their results.
- <a id="g-custom-id"></a>**custom_id:** your label on each batch request, used to match results and resubmit failures.
- <a id="g-detected-pattern"></a>**detected_pattern:** a field on a review finding that records which code pattern triggered it, to analyze false positives.
- <a id="g-deterministic"></a>**Deterministic or probabilistic:** deterministic code gives the same result every time. A prompt is probabilistic: it makes an outcome more likely, but not certain.
- <a id="g-direct-execution"></a>**Direct execution:** Claude Code makes the change at once, without a planning phase.
- <a id="g-end-turn"></a>**end_turn:** the `stop_reason` that means Claude has finished.
- <a id="g-escalation"></a>**Escalation:** handing a case to a human. Triggers: a request for a human, a policy gap, no progress.
- <a id="g-explore"></a>**Explore subagent:** a built-in Claude Code subagent that can only read. It searches in its own separate context and sends back only a summary.
- <a id="g-few-shot"></a>**Few-shot prompting:** giving a few worked examples in the prompt to steer format and judgment.
- <a id="g-fork-session"></a>**fork_session:** an option that copies an existing session into an independent branch.
- <a id="g-glob"></a>**Glob:** a built-in tool that finds files by name or path pattern.
- <a id="g-grep"></a>**Grep:** a built-in tool that searches inside files for text or a pattern.
- <a id="g-handoff"></a>**Handoff summary:** a structured summary for a human who takes over a case: customer ID, root cause, amount, recommended action.
- <a id="g-hook"></a>**Hook:** a function that you write and the Agent SDK runs at a fixed point in the loop, such as before or after a tool call. Claude cannot skip it.
- <a id="g-hub-spoke"></a>**Hub and spoke:** an architecture where all subagent communication goes through the coordinator.
- <a id="g-import"></a>**@import:** CLAUDE.md syntax that pulls another file into the instructions.
- <a id="g-interview"></a>**Interview pattern:** you ask Claude to ask you questions before it builds anything. This finds design problems early.
- <a id="g-iserror"></a>**isError:** a flag in an MCP tool result. The MCP server sets it to true when the tool failed.
- <a id="g-isolated-context"></a>**Isolated context:** a subagent or a new session starts with an empty conversation. It sees only the text that it receives.
- <a id="g-isretryable"></a>**isRetryable:** an error metadata field that says whether a retry can succeed.
- <a id="g-lost-middle"></a>**Lost in the middle:** the effect where a model misses information in the middle of a long input.
- <a id="g-manifest"></a>**Manifest:** a list of saved agent states that a coordinator loads to resume after a crash.
- <a id="g-mcp"></a>**MCP (Model Context Protocol):** a standard way for a separate program, an MCP server, to give tools, resources and prompts to Claude Code or to an agent.
- <a id="g-mcp-json"></a>**.mcp.json:** the project-scope MCP configuration file, shared through version control.
- <a id="g-mcp-resource"></a>**MCP resource:** read-only content a server exposes, such as a catalog or a schema.
- <a id="g-memory"></a>**/memory:** a Claude Code command that shows which memory files are loaded.
- <a id="g-multi-pass"></a>**Multi-pass review:** a review split into per-file passes and a cross-file integration pass.
- <a id="g-nullable"></a>**Nullable field:** a schema field that may be null, so the model need not invent a value.
- <a id="g-p-flag"></a>**-p (--print):** the Claude Code flag for one non-interactive run.
- <a id="g-plan-mode"></a>**Plan mode:** a Claude Code mode that explores and proposes a plan before any change.
- <a id="g-posttooluse"></a>**PostToolUse:** a hook event after a tool returns and before Claude reads the result.
- <a id="g-pretooluse"></a>**PreToolUse:** a hook event before a tool runs. It can allow, deny or rewrite the call.
- <a id="g-prerequisite-gate"></a>**Prerequisite gate:** code in your application that blocks a tool call until an earlier step has succeeded.
- <a id="g-prompt-chaining"></a>**Prompt chaining:** a fixed series of focused requests to Claude. Each request uses the output of the request before it.
- <a id="g-provenance"></a>**Provenance:** the record of where each claim came from.
- <a id="g-rules"></a>**.claude/rules/:** a folder of topic rule files. A `paths` glob makes a rule load only for matching files.
- <a id="g-scratchpad"></a>**Scratchpad file:** a file where an agent writes key findings to read back later.
- <a id="g-semantic-error"></a>**Semantic error:** output that matches the schema but has wrong values, such as totals that do not add up.
- <a id="g-skill"></a>**Skill:** a folder with a `SKILL.md` that defines an on-demand workflow, run as a slash command.
- <a id="g-stop-reason"></a>**stop_reason:** a field in Claude's response that tells your application why Claude stopped, such as `tool_use` or `end_turn`.
- <a id="g-stratified"></a>**Stratified random sampling:** a random sample drawn from each segment, such as each document type, to measure error rates.
- <a id="g-subagent"></a>**Subagent:** an agent that a coordinator starts for one part of a task. It has its own context and knows only what its prompt tells it.
- <a id="g-task-tool"></a>**Task tool:** the exam's name for the tool that spawns a subagent. Current docs call it the Agent tool.
- <a id="g-tool-choice"></a>**tool_choice:** the API setting that controls whether Claude must call a tool: `auto`, `any`, a named tool or `none`.
- <a id="g-tool-result"></a>**tool_result:** the content block in which your application sends a tool's output back to Claude. Its `tool_use_id` matches the request that it answers.
- <a id="g-tool-use"></a>**tool_use:** a content block in which Claude asks your application to run a tool. It is also the `stop_reason` that means Claude waits for tool results.

---


## Readiness Self-Check

Each question has four options and one best answer. Questions are grouped by the six exam scenarios. Choose your answer before you open it. If you get one wrong, re-read the section in brackets.

### Scenario 1: Customer support resolution agent

**1.** Logs show the agent sometimes calls `process_refund` before `get_customer` has verified the account. The team must stop this completely. What do you do?

- **A.** Add "Always verify the customer first" to the system prompt in capital letters.
- **B.** Add five few-shot examples that call `get_customer` first.
- **C.** Move `process_refund` to the end of the tool list.
- **D.** Add a gate in the tool-running code that refuses `process_refund` until a verified customer ID exists.

<details>
<summary>Show answer</summary>

**D.** The rule protects money and identity, so it must hold every time. Only code in your application can do that. The gate checks for a verified customer ID before it runs `process_refund`. A prompt (A) and examples (B) make the correct order more likely, but not certain. The order of the tool list (C) does not decide the order in which Claude calls the tools. [1.4]
</details>

**2.** A customer writes: "I have explained this three times. Put me through to a real person now." The request is only to update a delivery address. What should the agent do?

- **A.** Escalate to a human at once.
- **B.** Fix the address first, because the issue is simple, then offer a human.
- **C.** Check the account, then decide if escalation is needed.
- **D.** Run a sentiment check, and escalate only if the score is below the threshold.

<details>
<summary>Show answer</summary>

**A.** The customer asks for a human in clear words. The agent escalates at once. It does not fix the issue first (B) or investigate first (C). A sentiment score (D) is not a reason to escalate or not to escalate. [5.2]
</details>

**3.** `get_customer("Sam Lee")` returns two accounts. What should the agent do?

- **A.** Choose the account with the most recent order.
- **B.** Escalate to a human, because the case is ambiguous.
- **C.** Ask the customer for another identifier, such as an email address or an order number.
- **D.** Choose the account with the higher lifetime value.

<details>
<summary>Show answer</summary>

**C.** Two customers match, so the agent cannot know which account is correct. It asks the customer for another identifier. A guess based on the latest order (A) or on value (D) can give one customer access to another customer's account. Two matches are a normal step, not a reason to escalate (B). [5.2]
</details>

**4.** In a long session, the agent forgets that it promised a replacement by a specific date. Earlier turns were summarized. What is the best fix?

- **A.** Summarize more often, so the summary stays short.
- **B.** Keep a case facts block with amounts, dates and promises in every prompt, outside the summary.
- **C.** Switch to a model with a larger context window.
- **D.** Ask the agent to re-read the whole conversation each turn.

<details>
<summary>Show answer</summary>

**B.** Each summary can make an exact fact vague, so the promise and its date get lost. Your application keeps exact facts in a case facts block. It sends the block with every request and never summarizes it. More summaries (A) lose more detail. A larger window (C) and re-reading (D) do not protect the facts from summaries. [5.1]
</details>

**5.** The order tool returns 45 fields per lookup. After ten lookups, the agent's answers get worse. What should you change first?

- **A.** Trim each tool result to the relevant fields before it enters the context.
- **B.** Add a system prompt line: "Ignore fields you do not need."
- **C.** Increase `max_tokens`.
- **D.** Split the agent into two agents.

<details>
<summary>Show answer</summary>

**A.** Each lookup adds 45 fields to the context, but only a few are useful. Your application keeps only the useful fields before it adds the result. A prompt line (B) does not remove the data from the context. `max_tokens` (C) limits Claude's answer, not the input. Two agents (D) is a larger change than the problem needs. [5.1]
</details>

### Scenario 2: Code generation with Claude Code

**6.** A new developer says Claude ignores the team's rule about named exports. Other developers do not have this problem. What is the most likely cause?

- **A.** The new developer's Claude Code version is too old.
- **B.** The rule needs a `PreToolUse` hook.
- **C.** The rule must use the word IMPORTANT.
- **D.** The rule is in another developer's `~/.claude/CLAUDE.md`, not in the project CLAUDE.md.

<details>
<summary>Show answer</summary>

**D.** Only one developer has the problem, so the rule is probably in a personal file. Claude Code reads `~/.claude/CLAUDE.md` only on the machine where it is saved. Move the rule to the project CLAUDE.md, which is in version control. Then run `/memory` to see which files loaded. [3.1]
</details>

**7.** Test files sit next to source files in 60 folders. You want testing conventions to load only when Claude edits a test file. What do you use?

- **A.** A CLAUDE.md file in each of the 60 folders.
- **B.** A section in the root CLAUDE.md.
- **C.** A `.claude/rules/testing.md` file with `paths: ["**/*.test.*"]`.
- **D.** A `/test-rules` skill that developers run first.

<details>
<summary>Show answer</summary>

**C.** A rule file in `.claude/rules/` with a `paths` glob applies to one type of file in every folder. Claude Code loads it only when Claude works on a matching file. Sixty CLAUDE.md files (A) are hard to keep the same. A root section (B) loads for every file. A skill (D) works only when a developer remembers to start it. [3.3]
</details>

**8.** You must migrate a logging library that is used in 70 files, and there are two possible replacement designs. How do you start?

- **A.** Direct execution, file by file.
- **B.** Plan mode to explore usage and choose a design, then execute the plan.
- **C.** Direct execution, and switch to plan mode if problems appear.
- **D.** A skill with `context: fork` that edits all files at once.

<details>
<summary>Show answer</summary>

**B.** The change touches 70 files and has two possible designs. In plan mode, Claude explores how the library is used and proposes a design. You approve it before any file changes. Then Claude applies the plan with direct execution. Starting with direct edits (A, C) can cause expensive rework. [3.4]
</details>

**9.** A `/map-services` skill prints thousands of lines and fills the main conversation. What should you add to its frontmatter?

- **A.** `allowed-tools: Read`
- **B.** `argument-hint: [service-name]`
- **C.** `model: haiku`
- **D.** `context: fork`

<details>
<summary>Show answer</summary>

**D.** With `context: fork`, Claude Code starts a separate subagent for the skill. The main conversation gets only the final result. `allowed-tools` (A) limits tools, not output. `argument-hint` (B) shows the expected input. A different model (C) still prints the same lines. [3.2]
</details>

**10.** Three bugs in a date parser interact: fixing one changes the behavior of the others. How do you give them to Claude?

- **A.** All three in one detailed message.
- **B.** One at a time, and test after each fix.
- **C.** Each in a separate session, so the contexts stay clean.
- **D.** Only the first bug. The others may disappear.

<details>
<summary>Show answer</summary>

**A.** The three bugs affect each other, so a fix for one changes the others. When you describe all three in one message, Claude can find a fix that works for all of them. One at a time (B, C) can cause each fix to break another. Bugs that do not affect each other can go one at a time. [3.5]
</details>

### Scenario 3: Multi-agent research system

**11.** The final report on "urban heat islands" covers only temperature data. It misses health effects and policy responses. Each subagent's output is accurate. Where is the problem?

- **A.** The search subagent's queries are too narrow.
- **B.** The coordinator split the topic too narrowly.
- **C.** The synthesis subagent drops findings.
- **D.** The report subagent needs a longer output limit.

<details>
<summary>Show answer</summary>

**B.** Each subagent did its own task well, but whole subtopics are missing. So no subagent received those subtopics. The coordinator decides how to split the topic, so the coordinator's split is too narrow. The search, synthesis and report subagents (A, C, D) only work on what the coordinator gives them. [1.2]
</details>

**12.** The synthesis subagent writes "according to recent studies" without citations, even though the search subagent had them. What is the fix?

- **A.** Tell the synthesis subagent to "always cite sources."
- **B.** Give the synthesis subagent a web search tool.
- **C.** Have subagents pass structured findings with claim, excerpt, source and date, and require synthesis to keep the mapping.
- **D.** Let the synthesis subagent read the search subagent's history.

<details>
<summary>Show answer</summary>

**C.** The synthesis subagent cannot see what the search subagent found. It sees only its own prompt. So each finding must travel as structured data, with its claim, quote, source and date, and the synthesis subagent must keep these links. An instruction (A) cannot add sources that the subagent never received. Subagents cannot read each other's history (D). [1.3, 5.6]
</details>

**13.** The web search subagent times out on one subtopic. What should reach the coordinator?

- **A.** The failure type, the query tried, partial results and alternative approaches.
- **B.** An empty result list with status "success".
- **C.** A message that stops the whole research job.
- **D.** A generic "search unavailable".

<details>
<summary>Show answer</summary>

**A.** The coordinator decides what happens next, so it needs details. With the failure type, the query, the partial results and other options, it can retry, try another source or continue. An empty "success" (B) hides the failure. Stopping the whole job (C) loses all other results. A general message (D) gives the coordinator nothing to act on. [5.3]
</details>

**14.** Two credible sources give 18% and 26% for the same measure. What should the report do?

- **A.** Report the average, 22%.
- **B.** Report the more recent figure only.
- **C.** Leave the measure out.
- **D.** Report both, with sources and dates, and mark the difference.

<details>
<summary>Show answer</summary>

**D.** The report must not choose between sources silently. It shows both values, with their sources and dates, and marks the difference. The dates can show that the value changed over time. An average (A) is a number that no source reported. Only the recent value (B) or no value (C) hides information from the reader. [5.6]
</details>

**15.** The coordinator starts four search subagents, but they run one after another. What is wrong?

- **A.** The subagents need `fork_session`.
- **B.** The coordinator emits one Task call per turn instead of all four in one response.
- **C.** The subagents share one tool.
- **D.** The coordinator's `max_tokens` is too low.

<details>
<summary>Show answer</summary>

**B.** The Agent SDK runs subagents at the same time only when the coordinator writes all the Task calls in one response. With one Task call per response, each subagent starts after the one before has finished. `fork_session` (A) copies a session, and it does not start subagents. [1.3]
</details>

### Scenario 4: Developer productivity tools

**16.** The agent must find every place that calls `chargeCard()`. Which tool does it start with?

- **A.** Glob
- **B.** Read on every file
- **C.** Grep
- **D.** Bash with `ls -R`

<details>
<summary>Show answer</summary>

**C.** Grep searches the text inside files, so it finds each call to `chargeCard()`. Glob (A) and `ls -R` (D) find files by name only. Reading every file (B) fills the context with text that is not needed. [2.5]
</details>

**17.** Edit fails because the target line appears twice in the file. What should the agent do instead?

- **A.** Retry Edit with the same text.
- **B.** Use Glob to find the line.
- **C.** Delete the file and start again.
- **D.** Read the full file, then Write the changed version.

<details>
<summary>Show answer</summary>

**D.** Edit needs a piece of text that occurs only once in the file. The same text again (A) fails again. So Claude uses Read to load the file and Write to save the changed version. Glob (B) finds files, not lines. Deleting the file (C) loses data. [2.5]
</details>

**18.** The team's issue-tracker MCP server needs an API token. Every developer should get the server. How do you configure it?

- **A.** In `.mcp.json` in the repository, with the token as `${TRACKER_TOKEN}`.
- **B.** In `.mcp.json`, with the token pasted in.
- **C.** In each developer's `~/.claude.json`.
- **D.** In CLAUDE.md, with setup steps.

<details>
<summary>Show answer</summary>

**A.** `.mcp.json` is in the repository, so every developer gets the server. Claude Code replaces `${TRACKER_TOKEN}` with the token from each developer's machine. So the token never goes into version control. A pasted token (B) is visible to everybody with the repository. `~/.claude.json` (C) is personal. CLAUDE.md (D) does not configure servers. [2.4]
</details>

**19.** The agent makes many list calls just to learn which database tables exist. What reduces these calls?

- **A.** A longer system prompt with all table names.
- **B.** Give the agent Bash access to the database.
- **C.** Expose the schema as an MCP resource.
- **D.** Raise the turn limit.

<details>
<summary>Show answer</summary>

**C.** An MCP resource gives the agent a list of what exists, such as the database schema. The agent reads it once and does not need many exploratory calls. A long prompt (A) gets out of date. Bash access (B) gives the agent more power than it needs. A higher turn limit (D) allows more calls but does not reduce them. [2.4]
</details>

**20.** After four hours of exploring a legacy system, the agent describes "a typical repository layer" instead of the classes it found. What helps most?

- **A.** Restart and explore everything again.
- **B.** A scratchpad file for key findings, subagents for noisy searches, and `/compact`.
- **C.** Ask the agent to "be more specific."
- **D.** Use a larger model.

<details>
<summary>Show answer</summary>

**B.** A general answer late in a long session shows that Claude lost track of its earlier findings. Claude writes key findings to a scratchpad file, subagents do the searches that make a lot of output, and `/compact` makes the conversation shorter. A restart (A) loses four hours of work. "Be more specific" (C) does not bring back lost details. [5.4]
</details>

### Scenario 5: Claude Code for continuous integration

**21.** A pipeline step runs `claude "Review this PR"` and never finishes. What is missing?

- **A.** `--output-format json`
- **B.** A CLAUDE.md file.
- **C.** A `--batch` flag.
- **D.** The `-p` flag.

<details>
<summary>Show answer</summary>

**D.** Without `-p`, Claude Code starts an interactive session and waits for a person to type. In a pipeline nobody types, so the job never ends. `--output-format json` (A) changes only the output format. There is no `--batch` flag (C). [3.6]
</details>

**22.** Developers ignore the review bot because its style comments are often wrong. Its security findings are accurate. What do you do first?

- **A.** Define exact report and skip rules, and pause the style category until its rules improve.
- **B.** Tell the bot to report only findings it is 90% sure of.
- **C.** Run the review three times and keep only repeated findings.
- **D.** Switch to a larger model.

<details>
<summary>Show answer</summary>

**A.** Developers ignore all findings because one category is noisy. You write exact rules for what to report and skip, and you turn off the style category until its rules are better. Claude's stated confidence (B) does not make findings more accurate. Keeping only repeated findings (C) removes real bugs that Claude finds in only some runs. [4.1]
</details>

**23.** After each new commit, the review bot posts the same comments again. What fixes this?

- **A.** Use a fresh session with no history.
- **B.** Include earlier findings and ask for only new or unresolved issues.
- **C.** Run the review only once per pull request.
- **D.** Lower the model temperature.

<details>
<summary>Show answer</summary>

**B.** The reviewer cannot know what it reported before unless the pipeline tells it. So the pipeline gives it the earlier findings and asks only for new or unfixed issues. A session with no history (A) causes the same duplicates. One review for each pull request (C) misses problems in later commits. [3.6]
</details>

**24.** The team wants a cheaper review. Today the same synchronous call runs a blocking pre-merge check and a nightly full-repository audit. What should change?

- **A.** Move both to the Batches API.
- **B.** Move only the pre-merge check to the Batches API.
- **C.** Move only the nightly audit to the Batches API.
- **D.** Keep both synchronous, and shorten the prompts.

<details>
<summary>Show answer</summary>

**C.** The Message Batches API costs half as much, but results can take up to 24 hours. The nightly audit can wait, so it moves to batches. The check before a merge blocks developers, so it stays on the synchronous API. Moving the check to batches (A, B) can make developers wait up to 24 hours. [4.5]
</details>

**25.** Claude Code generated a feature in one session. How should the code be reviewed?

- **A.** Use a separate instance without the generator's reasoning.
- **B.** Ask the same session to review its code carefully.
- **C.** Enable extended thinking in the generating session.
- **D.** Ask the same session for a confidence score.

<details>
<summary>Show answer</summary>

**A.** The session that wrote the code still has its own reasoning in its context, so it seldom questions its own decisions. A separate Claude instance does not have that reasoning, so it finds more problems. Asking the same session (B, D) or giving it more thinking time (C) does not remove its own reasoning. [4.6]
</details>

### Scenario 6: Structured data extraction

**26.** Some contracts have no termination date, but the model fills one in. The schema marks the field as required. What is the fix?

- **A.** Add "do not invent dates" to the prompt.
- **B.** Retry until the field is empty.
- **C.** Make the field nullable or optional.
- **D.** Add a default date in code.

<details>
<summary>Show answer</summary>

**C.** A required field forces Claude to write a value, even when the contract has no date. A nullable or optional field lets Claude return null when the value is missing. A prompt line (A) does not change what the schema requires. A retry (B) faces the same requirement. A default date (D) puts false data into the system. [4.3]
</details>

**27.** Extraction output is always valid JSON, but line items sometimes do not add up to the invoice total. What does this show?

- **A.** The schema is wrong.
- **B.** The model needs a higher `max_tokens`.
- **C.** `tool_choice` should be `"auto"`.
- **D.** Tool use removes syntax errors, not semantic errors. Add code validation.

<details>
<summary>Show answer</summary>

**D.** Tool use with a schema makes sure the JSON has the correct structure. It does not check whether the values make sense. So your application checks the meaning in code, for example with `calculated_total` and `conflict_detected`. The schema (A) is not wrong. `max_tokens` (B) and `"auto"` (C) do not change the values. [4.3, 4.4]
</details>

**28.** Validation fails because a purchase order number is not in the invoice. The number is only in a separate email that was not sent. What should happen?

- **A.** Retry with the validation error.
- **B.** Do not retry. Mark the field null and route the case for the missing source.
- **C.** Retry three times with a stronger prompt.
- **D.** Ask the model to estimate the number.

<details>
<summary>Show answer</summary>

**B.** A retry helps only when the answer is in the document that Claude has. Here the number is only in an email that your application did not send. So a retry (A, C) cannot find it, and an estimate (D) is invented data. Your application marks the field null and routes the case so a person can get the missing source. [4.4]
</details>

**29.** Documents arrive as invoices, receipts or credit notes, and the type is not known in advance. There is one extraction tool per type. Which `tool_choice` guarantees structured output?

- **A.** `"any"`
- **B.** `"auto"`
- **C.** `{"type": "tool", "name": "extract_invoice"}`
- **D.** `"none"`

<details>
<summary>Show answer</summary>

**A.** With `"any"`, Claude must call one of the extraction tools, and Claude chooses the tool for the document type. `"auto"` (B) lets Claude answer in text. A named tool (C) forces the invoice tool for receipts and credit notes too. `"none"` (D) prevents all tool calls. [4.3]
</details>

**30.** Overall extraction accuracy is 97%. The team wants to stop human review. What must happen first?

- **A.** Nothing. 97% is above the target.
- **B.** Ask the model to rate its own confidence and trust it.
- **C.** Review only the documents the model marks as low confidence.
- **D.** Measure accuracy by document type and by field, and calibrate confidence thresholds on a labeled set.

<details>
<summary>Show answer</summary>

**D.** An average of 97% can hide one document type or one field with poor accuracy. First measure accuracy for each document type and each field. Then set confidence thresholds with a labeled set. Claude's own confidence (B) is not tested. Reviewing only low-confidence items (C) never measures the errors in the items that your application accepts. [5.5]
</details>

---

## Appendix: Exam Words and Current Docs Words

Some names in the exam guide are older than the current tool names. Answer the exam in the exam's words. Use the current words when you write code.

| Topic | Exam answer | Current docs |
|---|---|---|
| Subagent launch | The **Task** tool. `"Task"` must be in `allowedTools`. | Called the **Agent** tool. Some event lists still show "Task". |
| Forcing a tool call | `tool_choice: "any"` or a named tool | Some newer models reject both. Use `"auto"` with strict tool use, or JSON outputs, there. |
| Custom slash commands | Files in `.claude/commands/` | Supported. Skills in `.claude/skills/` now cover commands too. |
| Number of few-shot examples | 2 to 4 targeted examples | The prompting guide suggests 3 to 5 |
| Checking loaded memory files | `/memory` | `/memory` still works. `/context` also shows what fills the context. |
