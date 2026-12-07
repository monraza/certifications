# Claude Certified Architect Professional: Quick Revision Guide

This guide covers the five modules of the **Claude Certified Architect Professional** course (M1 to M5). It uses the same terms as the course, because the exam uses them too. The style follows ASD-STE100 (Simplified Technical English) most of the way.

> [!IMPORTANT]
> These are personal study notes. They are not made, checked or endorsed by Anthropic. Claude and Anthropic are trademarks of Anthropic, PBC. No exam questions are included.

**How to use this guide**

1. On the night before the exam, read the [Last-15-minutes cheat sheet](#last-15-minutes-cheat-sheet). Then read the [Common traps](#common-traps).
2. For each module, read **Core frameworks** and **Decision rules**.
3. Do the **Practice checks** before you open the answers. Click ▸ to show an answer.
4. Read the ⚠️ **Watch Out** lines carefully. Each module teaches through these failure stories. Exam questions often use the same patterns.

> **Facts that change:** Model names, prices, feature availability, FedRAMP scope, and Foundry residency change often. The course tells you to check them on platform.claude.com. Learn the decision rule, not the number.

> **Key terms:** The course often says a constraint is **"load-bearing."** This means it is the one constraint that decides the answer. This guide says "deciding constraint."

---

## Contents

- [M1. Claude Platform and Solution Design](#m1-claude-platform-and-solution-design)
- [M2. Enterprise Integration and Production](#m2-enterprise-integration-and-production)
- [M3. Responsible AI, Safety and Risk](#m3-responsible-ai-safety-and-risk)
- [M4. Stakeholder Engagement, Lifecycle and GTM](#m4-stakeholder-engagement-lifecycle-and-gtm)
- [M5. Team Enablement and Operational Productivity](#m5-team-enablement-and-operational-productivity)
- [Last-15-minutes cheat sheet](#last-15-minutes-cheat-sheet)
- [Common traps](#common-traps)
- [The four AI Fluency competencies (4D)](#the-four-ai-fluency-competencies-4d)

---

## M1. Claude Platform and Solution Design

**Objectives:**
- Split a request into work for Claude, existing systems, and humans.
- Choose an augmented call, a workflow, or an agent, and name the cost of each.
- Pick a reference architecture. See when retrieval does a job that live data must do.
- Make model, context-window, and context-strategy decisions. Use evals before each model change.
- Know where each entry point fits (Claude.ai, API, SDK, Claude Code, MCP).
- Keep entry points, build-time interfaces, and delivery routes separate. Know which ones governance removes first.

### Core frameworks

**The four properties**

Each property is a strength and a limit together. You design around them. You do not "fix" them.

| Property | Strength | Limit | Mitigation |
|---|---|---|---|
| **Next-token prediction** | Common patterns: summarize, reformat, explain | Exact details: names, dates, citations, statistics | Citations, uncertainty signals, **generator-verifier loops**, tool calls for facts |
| **Knowledge** | Topics that are common, recent, and consistent. This is **parametric knowledge**: what the model learned in training. | Rare, niche, disputed, or fast-changing topics. The model sounds equally confident about these. | Web search, **RAG, tools, MCP**. Make an external, **authoritative** system the source of truth. |
| **Working memory** | All content inside the context window | **A hard limit.** Content outside the window does not exist for the model. | Load context in steps, split documents into chunks, put important content first, summarize across turns |
| **Steerability** | Short, clear instructions that you can check | Unclear instructions, long reasoning, exact maths and logic. The model can follow the words but miss the intent. | System prompts, structured outputs, code execution. **State the goal again** next to the instruction. |

Context-limit errors:
- A request with too many tokens fails before generation with **400 `invalid_request_error`**.
- A request with too many bytes fails with **413 `request_too_large`**.
- A request that fits but runs out of room during generation stops with **`model_context_window_exceeded`**.
- Check the `usage` field and the token-counting API to prevent these errors.

**Each property causes a design need:**
- Non-determinism (different output for the same input) is *why we need evaluation frameworks*.
- The knowledge limit is *why we need retrieval and tools*.
- The finite context is *why context strategy is a design decision*.
- Confidence is not correctness. This is *why the position of human review matters*.

**Three layers**

Each deployment has all three layers. Each layer is a different discussion with a different stakeholder.

| Layer | What it decides | Examples |
|---|---|---|
| **Entry points** | Who uses Claude and how. The *user and the work* decide this. | Claude.ai (web, mobile, Desktop), Claude Code, Cowork, Claude in Chrome, Claude for Excel, a custom app |
| **Build-time interfaces** | What the engineers write code against. The *team and the integration* decide this. | Direct API, SDKs, MCP, Agent SDK |
| **Delivery routes** | Whose infrastructure runs the API traffic. *Cloud contracts and compliance* decide this. | Anthropic directly, AWS Bedrock, GCP Vertex AI, Microsoft Foundry |

**Seven primitives, one job each:**
- Tools: **Act**.
- MCP: **Connect** (share tools across clients).
- Subagents: **Isolate or run in parallel**.
- Hooks: **Guarantee** (deterministic code that the model cannot skip).
- Skills: **Package a procedure** (with versions).
- Agent Teams: **Coordinate peers**.
- Dynamic Workflows: **Build the steps at runtime**.

Use the **smallest number of primitives** that meets the requirement.

**Decomposition: three owners**
- **Claude:** language understanding, summaries, planning, drafts, and actions through tools.
- **Existing systems:** anything the partner already made reliable. Examples are rule engines, databases of record, and policy tables.
- **Humans:** judgment, exceptions, approvals, and cases where being correct is more important than being fast.
- Justify each choice with **reversibility, stakes, and accountability**. This is the Delegation competency.
- Example (claims triage):
  - *Read the claim:* Claude.
  - *Decide priority:* the rule engine.
  - *Find coverage:* the live system, through a tool or MCP.
  - *Email the adjuster:* split it. Claude writes the draft. The email system sends it. A human approves it above a value limit.

**Three patterns**

Two axes describe the patterns: how predictable the path is, and how much freedom the model has.

| Pattern | Who controls the flow | Use it when |
|---|---|---|
| **Augmented LLM** | Your code. The model does one bounded call. It can still use tools, retrieval, or thinking. | The task is clear, you can check the output, and you do not need several steps |
| **Workflow** | Your code, with named steps | Errors are costly, you need to see what happened, and you know the steps in advance |
| **Agent** | **The model** | You cannot list the steps, *and* errors are acceptable and recoverable. You must limit tools, set turn budgets, set permissions, and set stop rules. **These limits are not optional.** |

**Workflow sub-patterns:**
- **Chaining:** each step uses the output of the step before it. Example: extract, then classify, then summarize.
- **Routing:** a classifier picks the path.
- **Parallelization:** independent tasks run at the same time. Then the results are combined or voted on.
- **Evaluator-optimizer:** one call writes a draft. A second call grades it and asks for changes. The loop stops when the draft passes or reaches the retry limit. Use it when you can check quality but one attempt is not reliable enough.

You can combine sub-patterns. Start with the simplest one. Change only when measurements show a problem.

**Five-factor pattern table** (the cost of each pattern for each factor)

| Factor | Augmented | Workflow | Agent |
|---|---|---|---|
| Predictability | Low | Low | High |
| Error cost | Medium | **Low** (checks between steps) | High |
| Observability | Medium | **Low** (logs like normal code) | High (the path reads like a transcript) |
| Latency | **Low** | Medium (steps add up) | High (plan for the worst case) |
| Cost | **Low** | Medium | High (agents without limits cost the most) |

Design is more important than the label. A bad workflow can cost more than a good agent. **An agent's freedom is your risk.** Give it as few tools as possible.

**Fine-tuning** is correct only in three cases:
- Very high volume, where inference cost is the main limit.
- Strict latency, where a small special model is faster.
- A fixed output format that prompting cannot get right.

Access to fine-tuning is limited. Ask the account team first.

**Packaging options:** prompt only, then direct tool use, then a **Skills-based architecture**. Use a Skill when a procedure repeats, many teams share it, or it needs versions and control.

**Multi-agent systems (orchestrator and subagents)**
- The orchestrator **owns the goal**. It splits the work, sends tasks, and combines the results. It never does the subtasks itself.
- Each subagent owns one small task in its own context.
- Design three things on purpose: how to split the work, how to format results, and how to resolve conflicts and gaps.
- **Fan-out** is the common shape. Examples: 400 files, 200 documents, or 50 rules. Each subagent gets a clean context, and tasks run at the same time.
- **Failures are not equal.** A subagent failure is usually recoverable: retry it, send it elsewhere, or flag the gap. An orchestrator failure often is not recoverable. **Save the orchestrator's progress** at checkpoints.
- Controls:
  - Check each result.
  - Set a clear rule for conflicts, or send them to a human.
  - Use a **shared trace ID** across all agents.
  - **Check coverage: results returned must equal tasks sent.**
- Put a human gate **before any action that you cannot undo or that has high stakes**. Check a sample of lower-stakes actions.

**Five reference architectures**

| Architecture | Good design | Common errors |
|---|---|---|
| Agent | Limited tools and a turn budget | No limits. Tools change data with no review, no turn limit, and no goal check. |
| RAG | A stable corpus, split into chunks and indexed | **RAG on live data** (orders, stock, tickets) |
| Document processing (evaluator-optimizer) | OCR, schema extraction, validation, and routing of exceptions | **No exception path** for extractions with low confidence |
| Customer service / triage (routing) | Find the intent. Send document questions to retrieval, live-data questions to the API, and high-risk actions to a human. | Retrieval for order status. No human escalation. An agent before anyone measured the simpler routed workflow. |
| Coding agent | The agent explores the code. Edit, test, and review are **deterministic** steps. | Edits and commits with no review gate. No regression evals for each language. |

Use a second pattern only when two parts of the problem **fail in different ways**. Two architectures double the maintenance work. They also need **separate eval sets**. If you are not sure, use one.

**RAG design**
- **The corpus decides the chunking:**
  - Fixed-size: for plain text with no clear structure.
  - Semantic: for prose, so each chunk makes sense by itself.
  - Hierarchical: for contracts, manuals, and policies, where the section gives meaning.
- **The queries decide the indexing:**
  - Dense (embeddings): for queries about meaning and concepts.
  - Sparse (keywords, BM25): for part numbers, citations, and error codes.
  - **Hybrid:** for mixed queries. This is the usual case in production. Merge the two lists with **reciprocal rank fusion**.
- Each design balances three things: quality, latency, and maintenance.
- You cannot see retrieval quality in the output. **Measure it against a labeled test set.**

**Model and context**
- Keep four terms separate:
  - The **context window** resets on each call.
  - **Retrieval** adds content to the window.
  - **Application state** belongs to your system. The model needs a tool call to get it.
  - **Summaries and memory** exist only because your app stores them. They are not a model feature.
- **Plan for the largest realistic request**, not the full window. Include the conversation, retrieved content, system prompt, working space, and a safety margin. The window is a limit, not a target. Measure tokens from `usage`.
- **Four context strategies:**
  - Monolithic: everything in one prompt. Good for bounded tasks and cacheable prefixes. It fills up without warning.
  - **Progressive:** load only what the next step needs. *This is the default for most production systems.* It is harder to rebuild what the model saw at step N.
  - Retrieval: for large or fast-changing corpora, and when you need citations. The correct document can be missing from the top results.
  - Compaction: summarize old context in long sessions. It can lose IDs and numbers. You usually cannot undo it.
- Production systems **use all four together**. Example (coding agent): a fixed prefix at the start, recent steps during work, retrieval when it needs a new file, and compaction when context fills.
- Context *strategy* and context *size* are separate decisions.
- **Extended thinking:**
  - You pay for thinking tokens at the output rate. They also add latency.
  - On current models, use **adaptive thinking with the effort parameter**.
  - `budget_tokens` is deprecated or removed on the newest models.
  - You pay for the thinking tokens used, not for the shorter summary you see.
- **Example: a good downgrade from Sonnet to Haiku**
  - The team tested 250 documents, sampled across all document types.
  - Sonnet scored 0.94. Haiku scored 0.86. Two document types scored 0.71 and 0.74 on Haiku.
  - The rule, set before the test: "Reject if any type is below 0.85." So the team rejected the full move.
  - **The fix:** send those two types to Sonnet and all other types to Haiku.
  - The lesson: set the threshold *before* the test, and look at *each segment*.

**Prompting as architecture**
- A system prompt for enterprise use has three parts: **role and scope, constraints (must and must not), and an output contract**. Unclear wording repeats as an error in every request.
- **Templates:** the fixed text holds the guardrails. A user fills in the variable parts but cannot remove a rule.
- **Description** (a 4D competency) means stating the scope, the format, and the constraints.
- **Underspecification** is the main failure. Where the prompt says nothing, the model guesses, and it guesses differently each time. A guardrail with unclear wording is worse than no guardrail.
- **Choose the technique by task difficulty:**
  - Zero-shot (instructions only): the default.
  - Few-shot (examples): when it is easier to show the format than to describe it.
  - Chain-of-thought (step-by-step reasoning): when the answer depends on a sequence of steps.
  - Use the lightest technique that works.
- A prompt does not work the same way on every model. You ship the **prompt and model together**.
- Avoid bias: use neutral wording and **balanced examples**.
- **Caching:**
  - A cache breakpoint marks the end of the fixed prefix.
  - **Put fixed content before changing content.**
  - Choose the cache lifetime (TTL) by how often you call the prompt.
  - Writing to the cache costs extra. A prompt that you call rarely may never save money.
- **Prompt library or Skill?**
  - A library is a set of prompt parts. Engineers change them often. One team uses them. Control is light.
  - A **Skill** is a SKILL.md file, optional scripts, and versions. Use it for a stable procedure that many teams use and that needs approval and rollback.
- Put a rule like "never promise a refund" in the **output contract**, not as a sentence in the role text.

**Entry points**
- **Claude.ai:**
  - Consumer plans: Free, Pro, and Max.
  - **Claude for Work, Team plan:** admin controls, SSO and SAML, domain capture, and no training on customer data.
  - **Claude for Work, Enterprise plan:** all Team features, plus SCIM, retention settings, audit logs, a Compliance API, and a HIPAA-ready option with a BAA.
  - No build cost. You cannot put it inside another product.
- **Claude Code:** for engineers (terminal, IDE, desktop, web). It is the wrong tool for work that is not engineering.
- **Cowork:** a desktop agent for people who are not developers. It acts on local files and apps. Permissions and review are more important here.
- **Claude in Chrome** (tasks in web apps) and **Claude for Excel** (spreadsheet work).

**Build-time interfaces**
- **API and SDK** do the same thing. The SDK is easier to use. **The SDK is the default.** Use raw HTTP only for a new feature that the SDK does not have yet.
- **MCP and API tool use** are different layers, not alternatives. MCP *shares* tools across clients. API tool use *calls* a tool in one request. **Use MCP only when two or more clients need the same tools.**
- The **Anthropic SDK** is a wrapper with no loop. The **Agent SDK** (`@anthropic-ai/claude-agent-sdk` or `claude-agent-sdk`) runs the same agent loop as Claude Code, inside your own product.
- Quick rule:
  - One request and one response: API or SDK.
  - Tools shared across clients: MCP.
  - A multi-turn agent inside your product: Agent SDK.

**Claude Code layers**
- **Shaping layers** (what the agent knows and does): CLAUDE.md, Skills, subagents, MCP.
- **Governing layers** (what the agent can touch): **hooks** (deterministic gates), **permission modes**, and sandboxing.
- Six permission modes:
  - *default:* asks before each action.
  - *acceptEdits:* allows file edits and common file commands.
  - *plan:* read-only until the user approves a plan.
  - *auto:* a classifier allows safe actions and blocks risky ones (research preview).
  - *dontAsk:* blocks anything that would ask. Use it for **locked-down CI**.
  - *bypassPermissions:* skips all checks. Use it **only in containers or CI**.

**Delivery routes**
- The model works the same on every route. The routes differ in billing, identity, region, and contract.
- Identity on each route: an Anthropic key, AWS IAM, Google credentials, or Entra ID.
- **Bedrock:** for partners with an AWS agreement. It uses the Messages API at `/anthropic/v1/messages`. Inference profiles handle routing across regions.
- **Vertex:** for partners on GCP. You turn on models for each project in Model Garden.
- **Foundry:** for partners with an Azure agreement. It has two hosting forms: *Hosted on Azure* and *Hosted on Anthropic*. Check residency for each.
- **Direct API:** when there is no cloud contract, or the partner wants new features first.
- **Skills as integration:** use the `container.skills` parameter and the `/v1/skills` endpoint. Skills need the **Code Execution Tool**, so they depend on a sandbox.

**Regulated constraints remove options first**

| Constraint | Not allowed | Usually allowed |
|---|---|---|
| Attorney-client privilege | Consumer Claude.ai. Anything the firm cannot audit from start to end. | API or SDK behind the firm's app, with SSO and a **firm-approved gateway that logs every request**. The firm owns the audit trail. |
| HIPAA | Any setup without a BAA. **A BAA covers only a specific setup.** Beta features are usually not covered. | API or SDK on a setup that the BAA covers, through the route the partner already uses |
| GDPR / data residency | Routes where you cannot fix the region | Bedrock or Vertex fixed to a region, with the DPA from the cloud contract. Check Foundry first. |
| FedRAMP | Routes without authorization | Claude for Government (FedRAMP High), Bedrock GovCloud (High, IL4/5), Vertex Assured Workloads (High, IL2). **New models arrive later on these routes.** |
| Internal residency policy | Clouds that are not on the approved list | The cloud that the CIO approved. This is a procurement decision. |

### Decision rules
- **Shippable** means ready for production. The system passed its evals and review gates for accuracy, latency, cost, and reliability. A demo that works on easy inputs is not shippable.
- First check that **governance does not remove a route**. Then look at cost and latency.
- If you do not choose a model, you choose the most expensive one.
- An agent fails inside its path, where no code check can stop it. A workflow fails at a step that you can debug.
- Pin model versions and test again before each version change. This applies to *all* patterns.

### ⚠️ Watch Outs
- **A deterministic rule given to the model:** A team moved a £5,000 rule from SQL into a prompt. Claims above £5,000 needed a senior adjuster. 41 of 14,000 claims went to the wrong place. The text said "around five thousand pounds." An **audit** found the problem, not monitoring. Rule: keep business-critical rules deterministic, tested, and owned.
- **An agent "for flexibility":** A team chose an agent to keep options open. The traces showed only **4 paths**. A router and 4 chains were enough. No step could show who approved a payment. The model version changed with no new test.
- **A lost task in fan-out:** The summary said "48 sections reviewed." The contract had 50. One subagent timed out. Another returned an empty result. Fix: a **coverage check** before the summary.
- **Retrieval instead of a tool call:** A user asked, "Where's my order?" The system merged two old chunks. The order was actually back at the depot. **Similarity is not truth.** Call the order API.
- **Opus on every call:** Cost was 7 times the plan. Latency was 2.3 s against an 800 ms target. Customer satisfaction did not change. The team moved the classifier to Haiku, summaries to Sonnet, and only the final answer to Opus. **Cost fell by 71%.** Latency fell to 940 ms. Extended thinking was also on for a classifier that did not need it.
- **A cache that never hit:** The document came before the fixed instructions.
- **Claude Code in a bank branch:** The design used Claude Code, MCP, and compliance subagents for branch staff. Fix: a **custom web app on the API**, with SSO, compliance in **deterministic server code**, and audited tool calls at the server.

### Practice checks

<details><summary>1. Put each item in a layer: claude.ai, Direct API, Claude Desktop, SDKs, Bedrock/Vertex/Foundry, Claude Code, MCP, Agent SDK.</summary>

Entry points: claude.ai, Claude Desktop, Claude Code. Build-time interfaces: Direct API, SDKs, MCP, Agent SDK. Delivery routes: Bedrock, Vertex, Foundry.
</details>

<details><summary>2. A field-service assistant. Who owns each task? (summarize case notes · current stock for SKU 78-A · approve a refund above £2,000 · read a part number from a photo · total billable time · write a delay email · check the warranty · escalate a safety incident)</summary>

Claude: summarize, read the photo, write the email. Systems: stock level, billable time (a calculation), warranty check. Human: refund approval, safety escalation.
</details>

<details><summary>3. Shipping exceptions. Who owns each step? (read the carrier note · decide refund eligibility under the policy · find the contract tier · write the customer message · issue the refund)</summary>

Claude, system, system, Claude, **human**.
</details>

<details><summary>4. An orchestration design. Which 3 parts have defects? (1 split by document · 2 parallel subagents · 3 the summary adds up the returned verdicts · 4 auto-archive with no human gate · 5 no retry or gap flag · 6 a shared trace ID)</summary>

**3** (no coverage check), **4** (an action that you cannot undo, with no gate), **5** (a recoverable failure that nobody recovers). Parts 1, 2, and 6 are correct.
</details>

<details><summary>5. A customer-service design. Which 3 parts are wrong? (intent classifier · retrieval over an Order Status Index · retrieval over product manuals · an agent loop with refund, cancel, and update tools · no human escalation · a response writer)</summary>

**Retrieval over the Order Status Index** (live data needs a tool call). **The agent loop with tools that change data** (use the routed workflow with approval). **The missing escalation path.**
</details>

<details><summary>6. Choose a technique: sort a ticket into 5 named categories · extract date, vendor, and amount from different receipts · a contract clause with three conditions that interact · summarize 400 words in 2 sentences.</summary>

Zero-shot, few-shot, chain-of-thought, zero-shot.
</details>

<details><summary>7. Cost and latency calculator. Which setting is the deciding control?</summary>

**B:** the control for the budget with the least margin. If latency is tight, it is the model tier and thinking. If cost is tight, it is the model tier and context strategy.
</details>

<details><summary>8. Pick the entry point and the deciding trade-off. (2) A bank on AWS that needs core-banking data. (3) A law firm that must own the audit trail for privileged review. (4) Warehouse staff, not technical, on tablets. (5) A hospital whose BAA already covers Bedrock. (6) Trade comments in 400 ms, firm on GCP.</summary>

(2) **Bedrock.** Integration depth and the AWS agreement decide. (3) **API or SDK behind the firm's gateway.** Governance decides: the firm must *own* the audit trail. Enterprise logs stay with Anthropic. (4) **claude.ai with a Project.** The audience decides. (5) **Bedrock.** Governance decides: *the existing BAA covers this setup.* The US region is not the reason. (6) **Vertex.** Latency decides: the request stays inside the firm's cloud.
</details>

<details><summary>9. Law-firm contract review. Which option is correct? (A: a Claude.ai Project · B: the API, with the full playbook in the system prompt on each call · C: the API with an open agent and Opus on every call · D: the API with SSO and a gateway, a parallel workflow with a schema check, the playbook retrieved for each clause, Sonnet with progressive context, and the associate signs off)</summary>

**D.** A fails on privilege. B uses a frozen copy of the playbook and pays to process it on each call. C uses an agent that it does not need, and Opus on every call is too expensive.
</details>

---

## M2. Enterprise Integration and Production

**Objectives:**
- Write evals before code. Know code-based and model-based evals. Use evals as the gate for each change.
- Use the POC-to-production checklist: cost and latency against the budget, retries, fallbacks, circuit breakers, failure modes for each architecture, and reliable agents.
- Size a use case and check feasibility with the four properties.
- Design enterprise integration: compliance, identity, authorization, data, and observability.
- Plan an A/B test and read the result without claiming too much.

### Core frameworks

**Why evals come first:**
- They make you define success in numbers.
- They show wrong assumptions early, when changes are cheap.
- They give you a gate for each model, prompt, or retrieval change.
- *If you cannot write an eval for a behavior, you cannot verify it.*

**Eval workflow:**
1. Define the task: the spec, the test prompt, and the pass criteria.
2. Build the **golden dataset**. It must be representative, with edge cases and counterexamples.
3. Run automated checks.
4. Score with a judge.
5. Read the results and act. **Look at each category.** A higher average that makes edge cases worse is not progress.

| Eval type | Use for | Cost | Limit |
|---|---|---|---|
| **Code-based** | Clear behavior: schema, regex, JSON, length, match with authoritative data | Milliseconds, almost free | Cannot judge tone, quality, or reasoning |
| **Model-based (LLM judge)** | Behavior that needs judgment: quality, following instructions, reasoning, safety | About one model call for each item | Not consistent on borderline cases. **Make the judge give its reasons.** |
| **Human review** | High-stakes or new behavior. Also for calibrating judges. | The highest. Use samples only. | Slow and not consistent |

**The grading ladder:**
1. Use **code** wherever possible.
2. Use an **LLM judge** for behavior that needs judgment. Make it strict:
   - Use detailed rubrics.
   - Use a **small fixed set of verdict labels**, not free scores.
   - **Calibrate it against human labels** before you trust it.
   - Use **a different model** from the one you test. This prevents bias toward its own output.
3. Use **humans last**.

An uncalibrated judge is worse than no judge. **Many simple tests are better than a few perfect ones.**

**Success criteria:**
- Name the behavior exactly. Example: "Extract the filer's name, claim number, incident date, and amount."
- Set thresholds **from the business requirement**, not from what the prototype scores. Examples: 100% on structured fields, a **hallucination rate** below 2%, and 99.5% schema compliance. Hallucination rate is the share of answers that state information with no support.
- Make each failure mode a category in the dataset.
- **Include difficult and messy inputs.**

**Multi-turn evals** are a separate category. They need their own golden set of full conversations. They check that the system keeps context, does not invent details, and keeps quality in long conversations.

**POC and production**

A demo hides four things: **cost, latency (p95 under load), reliability, and failure modes**. Also measure the **business metric** during the POC. A system that fits the budget but does not move the metric is still a failure.

**Cost model:**
- Inputs: volume × tokens per request (input and output have different prices) × model tier.
- Model the **distribution**. Long requests can make an average-based estimate **2 to 3 times too low**.
- Use the cache-read price for cached tokens.
- Caching needs explicit `cache_control` markers. **Cache writes cost more.** The default cache lifetime is **5 minutes**. Workloads with few requests save little.
- The **Batch API** gives a discount (for example 50%, up to 100,000 requests in a batch). Use it when the SLA allows slow, asynchronous results. **Check that the BAA covers it** for regulated data.
- Do a **sensitivity analysis**. What happens if volume doubles? What if more requests are long?

**Reliability controls:**
- **Exponential backoff** for temporary errors (429, timeout, 5xx, 529). Set a maximum number of tries and a maximum wait.
- **Fallback chains** to another model tier or a cached response. Test them in your evals.
- **Circuit breakers** stop calls to a service when its error rate is too high. Requests then fail fast.
- **Position:** retries next to the call, circuit breaker at the service boundary, fallback in the orchestration layer.
- **Pin model versions.** Watch the deprecation page. Keep a runbook for version updates.

**Failure modes by architecture:**

| Architecture | What fails first | Mitigation |
|---|---|---|
| Agent | Tool use with no limit, and context that grows | Token budgets per turn, a maximum number of tool calls, stop rules, few tools. **Test when the agent stops.** |
| RAG | **Retrieval quality gets worse over time** | Track retrieval precision and recall. Keep live-data queries separate from static queries. |
| Document pipeline | No exception path | Confidence scores. Send low-confidence items to a human queue. Put difficult documents in the eval set. |
| Orchestrator-workers | Unclear failure boundaries, broken traces, lost tasks | Define recoverable and unrecoverable failures. Use a shared trace ID. Check coverage. |

**Sizing uses four inputs:**
- Call volume. **Get it from the business owner**, not from a sample.
- The token distribution.
- The model tier.
- Sensitivity.

**Scoping sequence:**
1. Business requirement.
2. **A list of capabilities.**
3. A sketch: who owns each capability (Claude, a system, or a human).
4. **Boundary conditions.** Example: "It works for documents up to 20 pages."
5. **Write the boundary conditions into the statement of work (SOW).**

**Feasibility with the four properties:**
- Next-token prediction: does the task need exact values? Then verify them.
- Knowledge: is the information rare or private? Then use RAG or tools.
- Working memory: is the total input too large? Then use chunking or a pipeline.
- Steerability: are the instructions unclear or numerical? Then use schemas, code execution, or an evaluator-optimizer.
- **People forget working memory most often.**

| Verdict | Meaning | What to write down |
|---|---|---|
| **Feasible as scoped** | All four properties favor Claude. Cost and p95 fit. No control changes the architecture. | The assumptions. If they change, the verdict changes. |
| **Feasible with constraints** | It works only if you enforce conditions. Examples: a length limit, a refresh schedule, a review gate. | Each constraint, and what fails if someone breaks it |
| **Not feasible** | A limit that you cannot work around, or cost far above the budget | The constraint that stops it. Offer a smaller scope if that changes the verdict. |

**ROI mapping:**
- Five value types: **efficiency, transformation, productivity, solution cost, and performance SLAs**.
- Value = new state − current state (in the same business unit) − running cost.
- Four steps:
  1. **Measure** the current state. Do not guess it.
  2. Estimate the new state in the same unit. **Include the cost of human review.** Do not assume full automation.
  3. Subtract the running cost from the sizing model. Use the distribution, not the average.
  4. State the **payback period and its sensitivity**.
- Common errors: a guessed baseline, assuming full automation, and using average cost.

**Integration layers** (compliance first, then four more)
1. **Compliance:** which routes and entry points are still allowed (BAA, FedRAMP, residency, vendor list).
2. **Identity and SSO:** **your server adds the identity.** A role in the user message ("As a senior manager…") can be false.
3. **Authorization:** the current access rules must also control the Claude layer. If not, Claude becomes a way around them.
4. **Data and PII:** the context window **does not protect data**. Anthropic does not keep API content by default, but your own app logs do. **Send only what the task needs.** Use reference IDs where possible.
5. **Observability:** log four things:
   - The **request:** model version, input tokens, prompt ID.
   - The **response:** output tokens, latency, stop reason.
   - The **context:** user role, session, cache hit.
   - The **outcome:** did the next system accept or reject the output?

   Security teams do not approve an agent action that the logs do not record.

**Entry points for integration:**
- Direct API: full control. You build everything.
- SDK: easier. Upgrades can change behavior.
- **Claude Code: for developers only. Never use it as the back end of a product for many users.**
- Agent SDK: a managed multi-turn loop in your product.
- MCP: keeps integration apart from orchestration. Debugging is harder.

**Compliance and integration, key points:**
- *Privilege:* a gateway holds the API key and the audit log. Use SSO. The server assigns roles.
- *HIPAA:* the BAA must cover the *specific setup* (direct API with a BAA, Bedrock, or Vertex). Remove all PHI that the task does not need.
- **Data-residency pinning:** set it at the integration or route layer. **Check it on each request.** Do not assume it from the entry point.
- *GDPR:* keep processing in the approved region.
  - The direct API's **`inference_geo` supports only "us" and "global."** For an **EU residency requirement, use a cloud route.**
  - On the direct API, the DPA is with Anthropic. On a cloud route, the DPA comes from the cloud contract.
- *FedRAMP:* use Claude for Government, Bedrock GovCloud, or Vertex Assured Workloads. **Claude Enterprise on the direct API does not have FedRAMP authorization.**
- *Internal policy:* use the cloud that the CIO approved. Send logs to the existing log system.

**Least privilege:** check each tool. Is it necessary or only convenient? Give each subagent only the tools for its task. **Use a separate API key for each tenant.**

**A/B testing:**
- Write a hypothesis with a treatment, a metric, a threshold, and a constraint. Example: "+5% task success with no worse p95 latency."
- Assign requests at random. Keep each user in the same group.
- **Choose one main metric before the test.** If you choose it after, you pick the result you want.
- Calculate the sample size from the smallest effect you want to see, the baseline, and the confidence level. LLM output varies a lot, so you need **larger samples**.
- **A significant result is not always worth shipping.** Check that the gain is large enough to pay for maintenance. Check that other metrics did not get worse. Also check how the change affects special input types, such as seasonal cases.
- **Live A/B test:** use it when you can accept a small, limited risk and you have enough traffic.
- **Shadow testing:** send a copy of live traffic to the new version. Users still get the current version. Score the new outputs offline. Use it when one bad output is too risky, or traffic is too low. **In regulated work, it is often the only option.** You lose real user signals.

**Observability at scale:**
1. Trace each request.
2. Combine traces into metrics: cost per request, p50 and p95, success rate, errors by type. **Also look at each request**, not only averages.
3. Set alerts. Examples: cost above **150% of the 7-day average**, or p95 above the SLA. Drift needs comparisons of output distributions over time.
4. **Find the cause of a change:** model drift, **data drift**, or **a model update**. Each needs a different fix.

**Types of failure:**
- Prompt failure: the instruction was unclear. Fix the prompt.
- **Hallucination:** the model stated something with no support. Add retrieval, tools, or verification. Stronger wording does not help.
- Model mismatch: the wrong tier, or a change with no new test. Choose again, with an eval.
- Orchestrator-workers failure: trace across the orchestrator and the subagents.

**Business translation layer:** connect technical metrics to business KPIs **during design**. Examples: task success connects to first-contact resolution. Latency connects to handle time.

### ⚠️ Watch Outs
- **The wrong eval suite:** A team tested 10 familiar contracts. Nobody updated the tests after a prompt change. The team used spot checks as evals. The system failed on contracts with unusual obligation structures.
- **The demo cost became the real bill:** Nobody scaled the POC cost to production volume. **Long documents used 80% of the tokens.** A 529 error at peak stopped the whole workflow, because there was no fallback.
- **Scoping without constraints:** The Architect promised "six weeks." Then the partner said: 800 contracts a day, up to 300 pages, results in 30 seconds. At 800 a day, a request arrives about every 108 seconds. Volume affects *cost* more than latency. The context window depends on the model tier.
- **PII in the prompt:** A social security number and an insurance ID were in the user message. Thousands of plain-text log entries contained them. Fix: remove the data on the server, and retrieve only the fields the task needs.
- **The 50-session "winner":** The new prompt scored 68% against 62%. Later it fell to 61%. The sample was too small, the inputs were not controlled, and the team chose the metric after the test.

### Practice checks

<details><summary>1. Code-based or model-based? (1 valid JSON for the schema · 2 sound reasoning · 3 under 500 tokens · 4 good handling of an angry complaint · 5 the claim number matches the source · 6 the summary has the key points · 7 all required sections are present · 8 a professional brand tone)</summary>

Code: 1, 3, 5, 7. Model: 2, 4, 6, 8.
</details>

<details><summary>2. Calculator (50,000 requests a month, a fixed 5,000-token system prompt, $800 limit, 3 s p95). Which change did the most?</summary>

**B. Prompt caching.** The fixed 5,000-token prompt is the largest input cost.
</details>

<details><summary>3. Feasibility: (1) reports of 10 to 40 pages, 50 a week, 24 hours, $500 · (2) 5,000 carrier emails a day, written into the order system · (3) live trading advice in under 2 seconds</summary>

(1) **Feasible as scoped.** It fits on Sonnet. (2) **Feasible with constraints.** The system writes to a system of record, so extraction accuracy decides. It needs a code-based eval and human review of low-confidence items. (3) **Not feasible as described.** It needs live market data. First check that a market-data tool call fits in 2 seconds.
</details>

<details><summary>4. A design for many tenants. Which parts are problems?</summary>

Problems: Claude Code as the back end of the customer chat. One API key for all tenants. A permission check based on "I am a premium customer." Account number and email in the user message and the logs. CRM handoff with no logging. Correct: a server-side authentication layer. Data kept apart for each tenant.
</details>

<details><summary>5. Experiment plane (A: FAQ wording · B: medical summary prompt · C: a new routing category with 30% of traffic · D: Sonnet to Haiku for formatting · E: RAG prompt at 200 requests a day)</summary>

A: small effect, low confidence. **B: small effect, HIGH confidence.** The consequence of an error decides the confidence. C: large effect, high confidence. D: large effect on cost, moderate confidence. E: small effect, moderate confidence (low traffic).
</details>

<details><summary>6. Insurance eval framework. Which grading method for: accuracy, latency, safety (faithful summary and no auto-deny), data leaks between claimants, cost?</summary>

- Accuracy: code.
- Latency: code.
- Safety: **split it.** Use code for the deny action. Use a judge for faithfulness.
- Data leaks: **code.** Scan each summary for other claimants' IDs. The check is deterministic, even though the stakes are high.
- Cost: code.
</details>

<details><summary>7. A consulting knowledge assistant (12,000 docs of 5 to 80 pages, 800 a day, $3,000, 8 s p95, Okta and SharePoint, documents under NDA). What are the key numbers?</summary>

An 80-page document is about 29,000 tokens, so it fits in the window. The full corpus is about **175 million tokens**, so you need **RAG**. Verdict: **feasible with constraints.** The boundary condition is **index coverage and freshness**. The server checks the Okta token and adds the role. The retrieval layer filters confidential documents before Claude sees them. A/B test: to see 70% go to 75%, you need about **1,500 sessions in each group**, which is about **4 days**. Use a fallback from Sonnet to Haiku. The main risk is retrieval drift.
</details>

---

## M3. Responsible AI, Safety and Risk

**Objectives:**
- Know what training prevents and what your application must enforce.
- Put input screening, output screening, and tool authorization in the correct places. Choose model-based or deterministic checks. **Fail closed.**
- Find where unfair results come in. Define explanations for users, regulators, and your team.
- Send decisions to review by confidence, reversibility, and cost.
- Map each obligation to a control, an owner, and evidence.

### Core frameworks

**Training-time alignment and inference-time control**
- Anthropic trains Claude against a **constitution** (latest version: January 2026).
- Its priority order is: **broadly safe, ethical, follows guidelines, genuinely helpful**. The model weighs these together. It does not apply them in a strict sequence.
- Training reduces **general harm**. It does not know your domain policy, your data rules, or your access model.
- **Inference-time control** enforces your rules. It includes system instructions, screening, tool permissions, and review gates. **Instructions alone do not enforce anything.**

**Four safety layers**

| Layer | Covers | Does not cover | Owner |
|---|---|---|---|
| Trained behavior | General harmful output, always on | Your domain, data, and access rules | Anthropic |
| System-prompt instructions | Role, tone, and stated rules | Anything that unusual or hostile input can talk it out of | Architect |
| Runtime screening | Content that is not allowed, in or out | Actions with side effects. New attacks. | Architect |
| Authorization | Whether *this caller* can do *this action* here | Content quality and fairness | Architect |

**Risk categories:**
- Direct prompt injection: the user writes input that overrides the instructions.
- **Indirect prompt injection:** instructions arrive through retrieved content or tool outputs.
- Token-budget exhaustion: very large input fills the context or the output budget.
- Tool and action abuse: someone makes the model call a tool against policy.
- Data exposure: sensitive data goes into the context or the logs.

**Vulnerability assessment:** follow the request and data paths. At each point (user input, retrieved content, tool outputs, model output, logs), ask two questions. What can an attacker do here? Which control stops it?

**The deliverable is a written document.** For each risk, record the category, the component, likelihood × impact, the mitigation, the owner, and the evidence.

**The guarded request path:**
1. Input screening: can the request go to the model?
2. The model call.
3. Output screening: is the response safe to return?
4. **Tool-call authorization before any action with a side effect.**
5. The response goes to the user.

**Log every blocked or failed gate.**

| Point | Use a model-based check when | Use a deterministic check when |
|---|---|---|
| Input | The intent is unclear: jailbreak or injection patterns | You have a blocklist, a regex, or a length or format rule |
| Output | You check toxicity or policy compliance (a judge) | You check for a known string, a forbidden field, or a schema |
| **Tool authorization** | **Almost never** | **Almost always:** an allowlist, identity, and scope. You must be able to prove and replay the decision. |

- **Use both types in a chain.** People can trick model-based checks. Deterministic rules are fixed: they miss new patterns and block too much. Put them in series so that each one covers the gaps of the other.
- **Indirect injection** is the most common attack in RAG and agent systems. **Screen retrieved content and tool outputs before you add them to the context.** Use the same classifier as for user input.
- **Refusals:**
  - The API returns `stop_reason: "refusal"` and a **`stop_details`** object (from Opus 4.7).
  - `stop_details` has a category and an explanation. Both are null if no category applies.
  - Categories include cyber, bio, frontier_llm, and reasoning_extraction.
  - Handle each category differently. Your code must also work when `stop_details` is missing.
  - **After a refusal, reset or rephrase the context.** If you send the same context again, you get more refusals.
- **Fail open or fail closed:**
  - This applies only to **guardrails that your team builds**. Anthropic's built-in controls are not configurable and do not fail open.
  - **Choose fail closed on purpose.** If you do not choose, the code around the guardrail usually lets traffic through.
- **Skill supply-chain security:**
  - **Audit the bundle.** Look for unusual calls: network, shell, file system, and credentials. Look for actions outside the stated purpose. The stated purpose is your baseline.
  - **Run it with least privilege in a sandbox.** This catches code that the Skill downloads at runtime.
  - **Use trusted sources only:** an internal registry, verified publishers, and signed releases.
  - Do not assume that the platform scans Skills for you.
  - Record a verdict: **approve, reject, or remediate**. After you remediate, audit again.

**Fairness and transparency**
- Unfair results come in through **4 injection points:**
  - The retrieval corpus.
  - The wording of the prompt.
  - The few-shot examples.
  - The routing after the model.

| Audience | Needs | What to capture |
|---|---|---|
| Affected user | A reason they can act on | The inputs that drove the decision, and the reason |
| Regulator | Proof of consistent treatment. Rebuild any decision on request. | A permanent record of inputs, outputs, and path that they can search |
| Build team | Why the decision went wrong | The full trace: prompt, retrieved content, output, routing |

- **Decision logging** uses the same tools as observability. It answers a different question: "Why did this decision happen?" It needs different retention and different queries.
- The decision log is **part of the compliance register**. Keep only the data you need, limit retention, and control access.
- Checklist:
  - Are all four injection points monitored?
  - Can you give an adverse decision with a reason the person can act on?
  - Can you show that similar cases got similar results?
  - Can you pull a full trace for any decision?
  - **One "no" is a design gap.**
- Be careful with averages. A good average can hide harm to one group.

**Human-review routing**
- **Stakes = reversibility + the cost of a wrong decision.**
- **Confidence** is useful only when it is calibrated. It estimates how likely the output is wrong. It decides *how much* volume goes to review.
- **The rule:** send decisions to review when they are **low-confidence AND (cannot be undone OR high-cost)**. Let confident, reversible, low-cost decisions go through.
- When the signals disagree, **cost and reversibility are more important than confidence**.

| Position | Gives | Costs |
|---|---|---|
| Approval before the action | Nothing irreversible happens without review | Latency. A reviewer must be available. |
| Audit after the action | Speed | The wrong action already happened. Use it only for reversible, low-cost decisions. |
| Sample review | Quality monitoring | Some bad results get through |

- Reviewers need **the inputs, the model output, and the reason for the flag**.
- **Consent fatigue:** reviewers approve everything without reading. Anthropic moves review to **higher-value checkpoints**, such as plan review or exceptions. Claude Code uses plan-level approval for this reason.
- **Diligence** (a 4D competency): keep clear human checkpoints. Notice when pressure to automate removes oversight.

**Compliance control register**
- A regulation states an **outcome**. You supply the **control, the owner, and the evidence artifact**. People forget the evidence most often.

| Obligation | Control | Evidence | Owner |
|---|---|---|---|
| HIPAA | A HIPAA-ready Enterprise plan or first-party API with a **signed BAA**. HIPAA setting on. Eligible features only. | The signed BAA, the admin setting, and the list of eligible features | Security lead |
| FedRAMP | An authorized route at the required impact level | The authorization record and proof that the workload runs only there | Platform owner |
| Data residency | Processing and storage in the approved region. Check that **logs, caches, monitoring, and retention** stay inside it. | The residency setting and a **data-flow record** | Data owner |
| Transparency | Decision logging that you keep and can search | **A rebuilt decision** from the live log | Architect |

- **Training use and retention are different.** Data that is not used for training can still be kept for logging, abuse prevention, legal reasons, or audits.
- Check the register again on a fixed schedule. Settings change over time.

### ⚠️ Watch Outs
- **Trained refusals mistaken for domain policy:** A user asked for a record from another business unit. The request looked normal, so Claude answered it. The rule did not exist in any layer.
- **A single output filter:** `issue_refund` ran *before* any check. Then the output filter passed the text. **Output screening checks text, not actions.**
- **Fairness given to the vendor:** The unfair results came from the retrieval corpus. With no decision log, the team could not prove or disprove the cause.
- **Everything sent to review:** A reviewer had 400 items a day and saw only the output and an approve button. Review became automatic approval. **Two separate failures:** too much volume *and* no context. If you fix only one, review still fails.
- **A compliant route is not compliance:** A logging change wrote metadata to a second region. There was no owner and no data-flow record. The audit found the problem.

### Practice checks

<details><summary>1. Trained behavior or application layer? (A: weapon synthesis · B: another tenant's data · C: hateful content · D: advice outside the approved script · E: approval before a refund)</summary>

Trained: A, C. Application: B (authorization), D (domain policy), E (action authorization).
</details>

<details><summary>2. A support agent with knowledge-base retrieval, a refund tool, and a request log. Name the risks and mitigations.</summary>

Indirect injection from the knowledge base: treat retrieved text as untrusted and screen it. Abuse of the refund tool: **deterministic authorization before the tool runs**. Token exhaustion from large documents: chunking, input limits, and budget monitoring. Data exposure in logs: **remove sensitive data on the server** before logging.
</details>

<details><summary>3. Put each control on the grid: A jailbreak and injection screen · B banned-word blocklist · C toxicity judge · D refund policy check</summary>

A: input, model-based. B: input, deterministic. C: output, model-based. D: **action authorization, deterministic**.
</details>

<details><summary>4. Which parts of the decision-logging design have gaps?</summary>

Gaps: a routing step with no log. Retrieved content not captured. Output stored without its inputs. An accuracy dashboard **with no breakdown by group**. Correct: inputs, outputs, and routing logged with a session ID. A log that you can search for each decision, kept for 90 days.
</details>

<details><summary>5. Which review-routing rule is correct? What is the deciding control?</summary>

**B:** low-confidence AND (cannot be undone OR high-cost) goes to approval before the action. The deciding controls are **reversibility and cost**, not confidence.
</details>

<details><summary>6. HIPAA: which control and reason are valid evidence?</summary>

**A:** a HIPAA-ready plan or first-party API with a signed BAA. The reason: *a reviewer can inspect the signed agreement and the enabled setting.* "The model is told to be careful" is not evidence. A content filter is not evidence.
</details>

<details><summary>7. A public-sector benefits assistant (FedRAMP; denied applicants must get a reason). What are the five decisions?</summary>

The eligibility rules go in the application layer. Use three controls that **fail closed**. Monitor the 4 injection points. One decision log serves the applicant, the regulator, the team, and the register. **A low-confidence denial that is hard to undo goes to approval before the action.** Map each FedRAMP obligation to a control, an owner, and evidence.
</details>

---

## M4. Stakeholder Engagement, Lifecycle and GTM

**Objectives:**
- Run structured discovery. Turn it into requirements and documented assumptions.
- Present trade-offs (cost, risk, reversal) so that executives can decide.
- Run a feedback loop: triggers, SLA breaches, when to change and when to redesign, and governance checkpoints.
- Choose entry points across platforms. Write an outcome document.

**Lifecycle: discovery, design, handoff, monitoring, iteration.**
- Discovery and trade-offs cover discovery and design.
- The feedback loop covers monitoring and iteration.
- Documentation covers handoff.
- Entry-point selection and the outcome document close the loop.
- Know which phase each decision belongs to. Then you know when a phase is ready to move on.

### Core frameworks

**Discovery is a structured interview**
- Three steps: **listen, translate, write down.** Write each item down before the discussion moves on.
- **Translate preferences into constraints.** Words like "seamless," "fast," "simple," or "intuitive" hide constraints. Ask three questions:
  - What would break the experience?
  - What must the user never notice?
  - What must still be true when something fails?
- Example: "seamless" can mean five constraints:
  - a p95 latency target
  - no typing the same data twice
  - a quiet handoff to a human
  - a safe failure state
  - one app for the whole task
- **Four questions:**
  - **Must do:** business outcomes. Split them between Claude, systems, and humans.
  - **Must not do:** people rarely say these, so ask.
  - **Must cost:** latency, cost per interaction, and volume.
  - **Must prove:** evidence and regulatory obligations.
- **Translation table** columns: what the stakeholder said, the constraint behind it, the architecture decision, and the assumption to confirm. Examples:
  - "Just read it and route it": routing stays in the rule engine.
  - "Clinicians will review it anyway": a **required human authorization gate**.
  - "We are in healthcare": an audit trail and data handling from the first day.
- **Requirement or assumption?** A requirement comes from something the stakeholder said. An assumption has no source. An assumption with no source is the most dangerous kind.

**Trade-off framing**
- Ask four questions:
  - What do we gain?
  - What do we give up?
  - What does it cost to reverse this later?
  - In regulated work: what does it do to compliance?
- Present a **package**: the options, the criteria, your recommendation, and the risks that remain. The stakeholder must be able to defend the decision to their own managers.
- **Description** (a 4D competency) with stakeholders:
  - Start with the business outcome.
  - State the limits honestly.
  - Give them the proof they need for their peers.

| Decision | Gain | Give up | Reversal cost |
|---|---|---|---|
| Large context or retrieval | Simpler design. The full document is in view. | Higher cost and latency per call at volume. **Check caching first.** | Rework after a cost spike, and lost trust |
| Less logging for lower latency | Faster experience | Less visibility | **A compliance gap** in regulated work |
| One route or many platforms | Less complexity. One authentication and logging setup. | Less flexibility for regions, compliance, and procurement | A late residency requirement can block go-live |

**Feedback loop and SLA**
- A live system drifts slowly and quietly.
- The feedback loop is a **decision layer on top of observability**. It has five steps: **Signals, Triage, Decide, Act, Review.**
- **An SLA states three things:** what you measure, what counts as a breach, and what happens after a breach.
- Each threshold must come from a real source:
  - Latency comes from the user experience target.
  - Availability comes from how critical the system is to the business.
  - Quality comes from the eval acceptance criteria.
  - A threshold with no source is arbitrary.
- **Cost** is the expectation that fails most often after launch. Production volume is often 10 to 100 times the pilot. Prevent surprises:
  - Give a usage forecast at production volume.
  - State the cost controls: caching, model tiers, and budget alerts.
  - Explain the model tiers *before* the first invoice.
- **Regulated checks run on a schedule**, even when all metrics are normal. Examples: periodic output audits and residency checks.
- **Governance table** (it must exist before launch):

| Signal | Trigger | Architect action | Regulated check |
|---|---|---|---|
| Eval score | Below the eval-suite threshold | Find the cause: prompt, data, or model drift. Then decide: **change it or redesign it.** | Output audit on a schedule |
| p95 latency | Above the user experience budget | Tune it. If the budget is wrong, ask for a stakeholder review. | Usually none |
| Cost per interaction | Above the agreed budget | Find the cause. Take the trade-off to the stakeholder. | Usually none |
| Residency setting | On a schedule | Confirm it, record it, and flag any change | On a schedule |

**Documents for three readers**
- **The next owner** needs the decisions, the **options you rejected**, and the reasons.
- **The compliance reviewer** needs each obligation with its control, owner, and **evidence**. This is the control register, kept up to date.
- **The returning Architect** needs dated decisions, **assumptions marked as assumptions**, and open items with owners.
- **Completeness test:** can a competent Architect who was not in the meetings make a safe change after reading the document?
- Checklist fields: decision (with date), rejected options, the trade-off, the owner, the evidence artifact, and audit-ready status.

**Entry points with the full production view, and outcomes**
- Problems with many platforms:
  - Model IDs are different on each route.
  - Cloud routes get features later.
  - **You must set regions explicitly.** A **default global endpoint breaks residency.**
- Write an **entry-point-responsibility map** before you write integration code. It states which entry point owns which task, and why. This stops one entry point from slowly taking over another task.

| Platform | Latency | Compliance | Choose it when |
|---|---|---|---|
| Direct API | New features first. The fewest network steps. | A strong default. Check each setup. | The default, unless procurement or residency points elsewhere |
| Bedrock | You can set the region. Features can come later. | Fits AWS procurement and region rules, if you set them explicitly | The partner uses AWS and needs a fixed region |
| Vertex | You can set the region. Features can come later. | Fits GCP procurement and region rules | The partner uses GCP |
| Foundry | Depends on the hosting form | **Check it. Do not assume from the name.** | Procurement or residency requires it |

- **The outcome document has five fields:**
  - The use case and its scope limit.
  - **The metric before.**
  - **The metric after** (with the same definition).
  - **The control in place.** It makes the comparison auditable.
  - **The measurement owner.**
- Without a "before" number, there is no story. Without a control, the "after" number is only a claim.

### ⚠️ Watch Outs
- **Discovery became a design session:** The stakeholder said "just a quick check." It was actually a **required authorization by a licensed clinician**. PHI went into the context with no special handling. Two states had different retention rules. Ask all four question types before you propose a design.
- **Approval without an informed choice:** The CTO approved "4 cents a call." Nobody stated the five-figure monthly bill or the cost to reverse the design. The CTO wrote: *"I approved a direction, not a number."*
- **Observability replaced the feedback loop:** The eval score dropped from week 4 to week 7. The error rate stayed flat, so no alert fired. The week-12 quarterly review found the problem.
- **The reasons stayed in the Architect's head:** The next Architect changed the context strategy to fix performance. This broke the residency rule.
- **The outcome document measured the wrong things:** It showed 40,000 requests, under 2 seconds, and under 0.5% errors. The CFO asked: "What did it change?" The answer needed claims-processing time before and after.

### Practice checks

<details><summary>1. Which requirement is the assumption with no source? (1: a human sends the email · 2: a two-second budget · 3: refunds above the limit go to a human · 4: transcripts kept for 60 days)</summary>

**Item 4 (D).** **No stakeholder statement supports it (D).** Retention is a "must prove" question. Ask it directly.
</details>

<details><summary>2. An insurer with an audit-trail obligation. Which option do you recommend? What is missing from Option B?</summary>

**Option A** (logging built in). Option B is missing the **reversal cost** (**C**): the cost to add logging back after the design depends on the faster responses.
</details>

<details><summary>3. Sort 9 signals into internal monitoring, Architect review, stakeholder review, or noise.</summary>

Internal: 1 (p99 up 40 ms, still in budget), 8 (more tokens during a known seasonal peak). Architect: 2 (eval score down for 3 weeks). **Stakeholder: 3 (residency check due), 5 (cost above budget), 7 (quarterly audit due).** Noise: 4 (one bad request from a known bad client), 6 (a retry that worked), 9 (a new template with a flat error rate).
</details>

<details><summary>4. Put the documents on the grid (next owner or compliance × intention or evidence).</summary>

Next owner, intention: architecture diagram, decision log, assumption register. Next owner, evidence: deployment runbook. Compliance, evidence: control register with evidence links, test-result summary.
</details>

<details><summary>5. AWS, a strict obligation, and a residency rule. Which platform and outcome fields?</summary>

**Bedrock with an explicit region.** Set the region in the client. Do not use the default endpoint. Use the direct API as the second platform for work that is not regulated. Fields: **control in place and measurement owner**. Other cases: a moderate obligation needs the metric before and after. No constraint means the direct API. A cost focus means the direct API with caching and model tiers.
</details>

<details><summary>6. Healthcare case, decision 7. At week 4, is the gate for expansion satisfied?</summary>

**No.** The baseline exists. The "after" metric needs more time in production. Name the measurement owner. Confirm that the control (the clinician authorization log) records data. Schedule the outcome document for a fixed date after launch.
</details>

---

## M5. Team Enablement and Operational Productivity

**Objectives:**
- Set up team tools: shared configuration, rollout, Skills distribution, and spend controls.
- Improve developer workflows and keep AI output trustworthy.
- Support operations: connect symptoms to causes and make the team independent.

### Core frameworks

**Team setup: four decisions for the Architect**
1. **The environment is a shared configuration.** It includes a project CLAUDE.md, agreed tools and MCP servers, and permission settings. You keep versions of it and review it once for everyone.
2. **Rollout: one champion per department, then small groups.**
   - The champion gets access first, tests the workflow, and becomes the first person to ask for help.
   - Example: a 200-person company picks 4 champions. Each one gets 2 weeks to convert a real workflow. Then each one runs a 45-minute session for 5 colleagues.
   - One email to everyone causes confused first prompts, and people go back to old habits.
3. **Skills distribution** has four methods:

| Method | Use it when | Control and rollback |
|---|---|---|
| **Org-provisioned Skill** (Organization settings › Skills) | Everyone needs it | The owner controls it. Users can turn it off but cannot remove it. **No version pinning and no built-in rollback.** |
| **Plugin for a group or the whole org** | Specific teams need it, or you need a **controlled rollout** | Group targeting. Install settings (required, installed by default, available, not available). **Updates from a repository with versions, and rollback.** The strongest control. |
| **Claude Code project Skill** (`.claude/skills/`) | One team uses it across its projects | Versions and rollback come **with the repository** |
| **API Skill** (Messages API container) | The partner's products call it from code | The calling system controls it. **Explicit version pinning.** |

   *Server-managed settings* arrive when users log in and refresh every hour. They are a **settings** channel, not a way to distribute Skills.

4. **Set spend controls before the first bill:** default models, allowed models, effort guidance, and limits on spend, rate, and **each user**.

**Developer workflows**
- Put AI **inside the current workflow**: the editor, code review, and the test loop. Do not use a separate chat window. Store team conventions as Skills and project configuration.

| Stage | Claude helps with | Review still needed |
|---|---|---|
| Writing code | Boilerplate, tests, and first drafts from a spec | Correctness and security. **The author must understand the code.** |
| Reviewing code | Summaries of changes, likely issues, explanations | **A human decides. AI flags are input, not a verdict.** |
| Debugging | Ideas from symptoms and traces | **Check the idea against evidence before you act.** |

- Two failure modes:
  - **Uneven adoption:** a few people use AI a lot and the rest do not. The practice never becomes standard. Fix: champions and small groups.
  - **Stuck at basic chat:** the team never uses tools, repository-aware help, or Skills. *Access is not adoption.*
- **Diligence:** take responsibility to verify and stand behind AI output. Hold AI code to the same standards as other code. Watch for **loss of judgment**: people accept code that they do not understand because it looks correct.
- **Verification checklist** (four dimensions):
  - **Correctness:** tests exist and pass. Behavior matches the requirement, including edge cases.
  - **Security:** no secrets in the code. Inputs are validated. Tools use least privilege.
  - **Maintainability:** the code is clear, follows team conventions, and has no unexplained complexity.
  - **Human understanding:** the author can explain what the code does and why. This includes inputs that nobody tested.
- **Automate checks where possible**, with regression tests and eval sets.

**Operational support: translation and independence**

| Symptom | Likely cause | First action |
|---|---|---|
| Quality got slowly worse, with no code change | A model or prompt change, or **retrieval drift as the corpus grew** | Compare with the eval set. Check what changed in the model, prompt, or corpus. |
| Latency increased | Context got larger, a tool got slow, or the cache stopped hitting | Use traces. Find the slowest step, the tokens per request, and the cache behavior. |
| Tools fail sometimes | Authorization, rate limits, or an error path with no handling | Check the tool's authorization and limits. Trace one failed call from start to end. |
| Cost increased, but usage did not | The model tier went up, or caching stopped working | Check the model tier and cache hit rate for each request against the budget model. |

- A **runbook** lists known paths from symptom to cause to action.
- An **escalation path** states who handles what, and when an issue leaves the team.
- Goal: the team needs you only for *new* problems.

### ⚠️ Watch Outs
- **A Skill with no way back:** A team sent a release-notes Skill as a plain bundle to 40 engineers. One edit broke the output format for everyone, and there was no rollback. Shared assets need **versions, group targeting, rollback, and an owner**. Use a **plugin**.
- **A change that nobody could explain:** Tests passed and review passed. The code leaked data through an input that it did not validate. The author could not explain the code.
- **Drift found only at the quarterly review:** Dashboards stayed green while quality went down. The corpus grew faster than the index. The runbook had no entry for "slow decline with no code change."

### Practice checks

<details><summary>1. Choose a distribution method: (A) a compliance procedure that all departments run the same way, with central updates and rollback · (B) a Skill for everyone, with no need for versions · (C) a coding convention and tool set for every engineering project · (D) a capability that several products call from code</summary>

A: a **plugin** (for the whole org or all groups). B: an **org-provisioned Skill**. C: a **Claude Code project Skill**. D: an **API Skill**.
</details>

<details><summary>2. Module quiz: (1) uneven rollout in 4 departments · (2) a procedure that must be identical and that you can remove from one place · (3) AI code shipped faster, but a security issue got through · (4) the author cannot explain the code, but tests pass · (5) quality fell over 2 months with no code change</summary>

(1) **B:** champions first, then small groups. (2) **B:** a plugin managed by the organization, with targeting, versions, and rollback. (3) **C:** a verification checklist with a security dimension. (4) **B:** hold the change until the author can explain it. (5) **B:** a model or prompt change, or retrieval drift.
</details>

---

## Last-15-minutes cheat sheet

**Decision order for an architect:**

1. Split the work between Claude, existing systems, and humans.
2. Pick the pattern: augmented call, workflow, or agent.
3. Pick the reference architecture.
4. Pick the model, the context strategy, and the prompt design.
5. Pick the entry point, the build-time interface, and the delivery route.

**Compliance rules remove options first.** Look at cost and preference only after that.

| # | Rule | Module |
|---|---|---|
| 1 | Ask: "Where do the **four properties** show that Claude is better than the current system?" Do not ask: "Where can Claude help?" | M1 |
| 2 | Keep a **deterministic rule** in a rule engine or SQL. Claude extracts the data. The system makes the decision. | M1 |
| 3 | **Use retrieval for stable knowledge. Use tool calls for live data.** A better chunker or a faster refresh does not fix RAG on live data. | M1 |
| 4 | Use an **agent only when you cannot list the steps in advance**, and errors are acceptable and recoverable. "The task feels open" is not a reason. | M1 |
| 5 | Check the five pattern factors in this order: **predictability, error cost, observability, latency, cost**. The first factor that removes a pattern decides. | M1 |
| 6 | To fix poor results, go in this order: **prompt, then tools or retrieval, then a stronger pattern, then fine-tuning**. | M1 |
| 7 | **Start with Sonnet.** Move to Opus or Haiku only when an eval tells you to. **If you do not choose a model, you get the most expensive one.** | M1 |
| 8 | **Treat each model change as a release.** You need a test set, a grading method, and a pass threshold. **Set the threshold before** you run the test. | M1, M2 |
| 9 | Extended thinking adds cost and latency. Turn it on only when you **measure an accuracy gap** that prompt changes cannot close. | M1 |
| 10 | **Prompt caching: put fixed content first and changing content last.** If changing content comes first, the cache never hits. Do not turn on caching by default. | M1, M2 |
| 11 | **The user and the work decide the entry point.** Claude Code is for developers only. **Use MCP only when two or more clients share the tools.** | M1 |
| 12 | **The partner's cloud contract decides the delivery route.** AWS: Bedrock. GCP: Vertex. Azure: Foundry. No contract: the direct API. Cloud routes get new features later. | M1 |
| 13 | **Write evals before code.** Grade with code first. Use a calibrated LLM judge (a different model) next. Use humans last. Many simple tests are better than a few perfect ones. | M2 |
| 14 | An old eval suite is worse than no suite, because it gives **false confidence**. Update the test data each time you change the prompt. | M2 |
| 15 | Calculate cost from the **token distribution, not the average**. Long requests can use 80% of the cost. Design for **p95** latency, not the median. | M2 |
| 16 | Put **retries with backoff next to the API call**. Put the **circuit breaker at the service boundary**. Put the **fallback chain in the orchestration layer**. | M2 |
| 17 | Use one of three feasibility verdicts: **feasible as scoped, feasible with constraints, or not feasible**. Always name the **deciding constraint**. | M2 |
| 18 | **Your server adds the user's identity to the system prompt.** Never trust what the user says about their role. Send **only the data the task needs**. | M2 |
| 19 | In a system with many customers, give **each customer (tenant) its own API key**. This lets you see who uses what and keeps tenants apart. | M2 |
| 20 | Before an A/B test, set **one main metric and the sample size**. 50 sessions against 50 sessions is noise. Use **shadow testing** when one bad output is not acceptable. | M2 |
| 21 | **Training stops general harm. Your application must enforce your own rules.** Claude cannot enforce a rule that nobody gave it. | M3 |
| 22 | Use **three control points**: input screening, output screening, and tool-call authorization. **Authorization is always deterministic.** One output filter is not enough. | M3 |
| 23 | Guardrails that your team builds must **fail closed**. A guardrail that fails open looks safe but gives no protection. | M3 |
| 24 | Also screen **retrieved content and tool outputs**. Indirect prompt injection is the most common attack in RAG and agent systems. | M3 |
| 25 | Unfair results come in through four points: **corpus, prompt wording, few-shot examples, and routing**. You must monitor them. The model vendor does not. | M3 |
| 26 | Send decisions to human review **by stakes, not by volume**. Stakes come from reversibility and cost. Confidence only decides how much volume to send. Show reviewers the **inputs, the output, and the flag reason**. | M3 |
| 27 | For compliance, map each **obligation to a control, an owner, and an evidence artifact**. A compliant route is a first step. It is not proof. | M3 |
| 28 | Discovery has three steps: **listen, translate, write down**. Use four questions: **must do, must not do, must cost, must prove**. | M4 |
| 29 | Each trade-off has three parts: **what you gain, what you give up, and the reversal cost**. Add compliance impact in regulated work. People forget the **reversal cost** most often. | M4 |
| 30 | **Monitoring is not a feedback loop.** Connect each signal to a trigger, an owner, and an action. Include slow drift and scheduled compliance checks. | M4 |
| 31 | Write documents for **three readers**: the next owner, the auditor, and the returning Architect. Record the **options you rejected** and why. | M4 |
| 32 | An outcome document needs a **business metric before and after**, an **auditable control**, and a **measurement owner**. Volume, latency, and error rate are not enough. | M4 |
| 33 | Roll out to a team with **one champion per department, then small groups**. Put Skills that need rollback in a **plugin**. | M5 |
| 34 | AI-generated code must pass a **verification checklist**: correctness, security, maintainability, and **human understanding**. The author must be able to explain the code. | M5 |
| 35 | Operational support means two things. **Connect the symptom to its cause in the architecture. Give the team runbooks and escalation paths.** Do not just fix each problem yourself. | M5 |

---

## Common traps

These patterns appear in many modules. They make good wrong answers on the exam.

| Wrong answer | Why it is wrong | Correct answer |
|---|---|---|
| "Let Claude apply the business rule. It is simpler." | The model is probabilistic. The rule must be exact. Audits find the errors. | Claude extracts. The rule engine or SQL decides. Test it. |
| "Use RAG for order, stock, or ticket status." | The index is an old copy. Similarity is not truth. | A tool call to the system of record |
| "Use an agent for flexibility." | You pay for flexibility that you do not use, and you lose the audit trail. | A workflow (router and chains), unless you really cannot list the steps |
| "Use the best model (Opus) on every call." | 7 times the cost, and latency targets fail | Sonnet by default. A different tier for each step, based on evals. |
| "Turn on extended thinking. It cannot hurt." | It adds cost and latency to every call. | Only after you measure an accuracy gap |
| "Fine-tune it to fix reliability." | It locks the model version. The problem is usually the prompt. | Prompt, then tools or RAG, then evaluator-optimizer, then fine-tuning |
| "Use MCP for every integration." | Extra work with no reuse benefit | MCP only when two or more clients share the tools |
| "Use Claude Code for this workflow (not for developers)." | Wrong audience and wrong shape. Not a back end for many users. | A custom app on the API or SDK, a claude.ai Project, or Cowork |
| "Claude.ai Enterprise satisfies privilege." | The firm does not own the audit trail. | API or SDK behind the firm's gateway |
| "Bedrock satisfies HIPAA because it is in a US region." | HIPAA depends on **BAA coverage of the setup** | Name BAA coverage as the deciding factor |
| "Use the direct API with `inference_geo` for EU residency." | It supports only "us" and "global." | A cloud route fixed to an EU region |
| "Claude refuses harmful prompts, so our data policy is safe." | Training is not domain policy. | An authorization control in the application layer |
| "One output filter protects the system." | It checks text, not actions. The side effect already happened. | Input screening, output screening, and **deterministic tool authorization** |
| "If the guardrail errors, let traffic through." | Fail open gives false protection. | Fail closed (for guardrails your team builds) |
| "Send everything to human review to be safe." | Consent fatigue. Review becomes automatic approval. | Route by stakes. Show the inputs and the flag reason. |
| "We chose a compliant route, so we are compliant." | A route is a first step, not proof. | A control, an owner, and a **current evidence artifact** |
| "Fairness is the model vendor's job." | Bias comes from your corpus, prompts, examples, and routing. | Monitor the 4 injection points. Log decisions. |
| "We have dashboards, so feedback is covered." | Monitoring does not make decisions. Slow drift fires no alert. | A governance table: signal, trigger, owner, action |
| "The new prompt won 68% against 62% in 50 sessions." | The sample is too small. The metric was chosen after the test. | Set the metric and the sample size before the test |
| "Our POC cost $X a day, so production costs $X × scale." | Wrong volume, average tokens, and no reliability tests | A cost model based on the distribution, at production volume, with sensitivity |
| "The user said they are a manager." | Users can write anything. | Your server adds the identity |
| "Outcome document: volume, latency, error rate." | It shows that the system runs, not what it changed. | A business metric before and after, a control, and an owner |
| "We presented the recommendation, and they approved it." | Without the reversal cost, it is not an informed choice. | Gain, give up, **reversal cost** (and compliance) |
| "A diagram is enough for handoff." | It loses the reasons. | A decision log with rejected options and reasons |
| "Send the shared Skill as a bundle." | No versions and no rollback | A plugin with versions and an owner |
| "The tests pass, so merge it." | Loss of judgment | The human-understanding check in the verification checklist |

**One theme appears in every module: the most dangerous failures are silent.** Examples:
- Drift with no error.
- A confident summary over missing tasks.
- Old retrieval results with normal latency.
- A guardrail that fails open.
- A control with no owner that stops working.

The answer is the same each time: **design the check, the log, and the owner before launch.**

---

## The four AI Fluency competencies (4D)

| Competency | Meaning in this course | Where it appears |
|---|---|---|
| **Delegation** | Decide what Claude can own (reversibility, stakes, accountability) | M1 decomposition. How much freedom each pattern gives. |
| **Description** | Tell the model (or a stakeholder) the exact scope, format, and constraints | M1 prompt design. M4 stakeholder framing. |
| **Discernment** | Judge outputs: acceptable, needs changes, or needs override | M2 observability. M3 fairness review. |
| **Diligence** | Take responsibility: human checkpoints, and verify and stand behind the output | M3 human review. M5 verification checklist. |

---

*Source: my notes on the Claude Certified Architect Professional course, modules M1 to M5. This is an unofficial educational summary. Check product facts against Anthropic's documentation.*
