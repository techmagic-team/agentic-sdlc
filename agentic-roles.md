# Agentic SDLC: The New Roles

*How the software development lifecycle works in the AI-native era — role by role*

---

## Agentic Product Owner

### Old way
Two separate roles — Project Manager chasing status updates and Gantt charts; BA/PO writing specs in Word and running backlog grooming meetings. Both spent most of their time on coordination, not decisions.

### New way
One person owns the client relationship, the product direction, and the money. Agents handle status reports, draft requirements from workshop recordings, and groom the backlog. The human focuses on trust, judgment, and the calls only a person can make.

### Responsibilities
- Own the client relationship — one person the client trusts
- Turn client language into specs clear enough for coding and QA agents to act on without going back and forth
- Own the backlog — priorities, scope, and what counts as a change order
- Protect margin — burn rate, invoicing, contracts, SOWs
- Curate client-specific domain knowledge so agents give relevant answers
- Check features against business intent, not just the letter of the spec
- Handle escalations and the decisions the client does not want to make
- Run demos that build trust

### Typical day
Check agent-generated dashboards. Run a 15-minute client standup. Fix 2 of 8 AI-drafted stories from yesterday's workshop. Answer 3 clarifying questions from coding agents. Catch a QA agent misreading a business rule. Negotiate a scope change. Run a client demo.

### Tools
Linear or Jira with AI, Notion or Confluence for client docs, Claude or Gemini for long-context synthesis, Otter or Fireflies for workshops, Miro with AI, Power BI for margin.

### Coverage
1 FTE per pod. Client-facing every day.

### What agents cannot do
Read client mood on a call. Rebuild trust after a slip. Negotiate a contract. Judge whether a feature is right for the business, not just correct against the spec.

---

## Agentic Designer

### Old way
Figma from scratch. User flows in Whimsical. Design system kept by hand. Hand-offs with redlines. Two-week iteration cycles. User research once a quarter.

### New way
Creative director for the agents. Generates variants, picks the best, refines it. The design system lives as code-readable tokens that agents apply on their own.

### Responsibilities
- Generate 3–5 UI variants per feature from a prompt; pick and refine
- Keep the design system as tokens (colors, type, spacing) agents can read
- Own brand integrity — the thing agents get wrong most often
- Own accessibility — another area agents miss
- Design agent-UX patterns: activity indicators, undo logs, consent prompts
- Map user intent to what the agent can actually do
- Prototype straight in code instead of waiting for engineering

### Typical day
Generate variants for a new flow. Refine the chosen one in Figma. Add a new pattern to the design system. Design an activity indicator for a feature where the agent acts on behalf of the user. Pair with the PO/BA on a flow that needs explicit consent.

### Tools
Claude Design, Figma with AI, v0, Lovable for quick prototypes, Cursor (designers write code now), accessibility scanners, design-system-as-skill repos.

### Coverage
0.3–0.5 FTE shared across pods.

---

## Agentic Tech Lead

### Old way
Architecture docs in Confluence. Design reviews. Code review as the gatekeeper. Mentoring juniors on patterns. Integration planning in spreadsheets.

### New way
Orchestrates agents and sets the rules they follow. Makes sure agent output stays coherent across the codebase. Final human gate before merge.

### Responsibilities
- Write and maintain `CLAUDE.md` / `AGENTS.md` / `.cursorrules` — the rules agents read on every task
- Make architecture decisions: service boundaries, data models, integration patterns
- Review PRs, especially agent-generated ones (they need the most scrutiny)
- Review specs before coding starts — this is where quality is won or lost
- Decide what agents can handle and what must stay human
- Manage integration risk — agents optimize locally, someone has to think globally
- Onboard juniors on problems that help them grow

### Typical day
Review 5–8 agent PRs. Write a spec for next sprint. Update the coding rules after catching a repeat mistake. Architecture session with the PO/BA on a new module. Pair with a mid-level engineer on a problem agents cannot handle yet.

### Tools
Claude Code, Cursor, GitHub, architecture diagrams, RFC templates, `.cursorrules` and `CLAUDE.md` in version control.

### Coverage
1 FTE per pod.

### The hardest problem
Preventing quiet failure — code that looks fine but is subtly wrong. The tech lead owns the review culture that catches it.

---

## Agentic Engineer

### Old way
Pick up a Jira ticket. Write code in the IDE. Run tests locally. Push a PR. Wait for review. Address comments. Merge. Measured by commits and story points.

### New way
Runs several agents at once on parallel subtasks. Writes specs, reviews agent output, steps in when agents drift off course. Measured by features shipped and quality over time.

### Responsibilities
- Write clear specs — this is the single highest-leverage thing you do, because it decides how good the agent output will be
- Spawn parallel agents on independent subtasks (one on the API, one on the migration, one on tests)
- Review agent PRs with the same care as a colleague's code
- Make architecture calls: which patterns, how it scales, how it maintains
- Step in early when an agent is going the wrong way, not after
- Own your modules — the code is yours even if an agent wrote it
- Feed back into the agency's shared rules and prompt libraries

### Typical day
Standup to review 5–10 parallel tickets. Write specs for 2 new features. Spawn 3 agents on subtasks. Do deep work on the one problem agents cannot handle. Review 4–5 agent PRs. Add a new rule to `CLAUDE.md`. Pair with a junior.

### Tools
Claude Code, Cursor, Codex, GitHub Copilot, Devin for async work, Playwright MCP for testing, feature flags.

### Coverage
1–2 per pod.

### Profile — what a good Agentic Engineer looks like

Not a faster typist. Someone who can think like a tech lead for their own work, because the agents do the typing.

**Mindset:**
- Thinks in systems, not lines of code
- Treats the agent like a junior teammate: gives clear instructions, reviews carefully, does not trust blindly
- Comfortable with ambiguity — you often start with a rough goal and have to shape it
- Patient with review — catching a subtle bug early saves a week later
- Curious about the business, not just the code — the best specs come from people who understand why a feature exists

**Strong foundation (still matters):**
- Solid grasp of one main language and one main framework — you need to read code fluently even if you do not write most of it
- Data structures, algorithms, and complexity — to spot when agent code is wasteful
- Databases and SQL — agents often write slow or unsafe queries
- HTTP, APIs, and async programming — core to everything
- Git fluency — branches, rebases, cherry-picks, conflict resolution
- Basic security — auth, input validation, secrets handling; agents miss these
- Testing fundamentals — unit, integration, end-to-end; enough to judge what an agent wrote

**New skills to learn:**
- Spec writing — how to describe a task so an agent can execute it cleanly
- Prompt design for code tasks — context, constraints, examples, acceptance criteria
- `CLAUDE.md` / `AGENTS.md` / `.cursorrules` — how to write rules agents actually follow
- Running parallel agents — splitting work so agents do not step on each other
- Reviewing AI code — spotting plausible-looking but wrong code (the main failure mode)
- MCP servers — understanding how agents talk to tools, and building your own when needed
- Evaluation — how to test non-deterministic output with LLM-as-judge, regression suites, and scoring
- Cost awareness — a single agent loop can burn $400 of tokens if you are not careful

**How to get good (a practical path):**
- Use Claude Code or Cursor on your own real project for 2–3 months — not toy examples
- Build one non-trivial feature start-to-finish by orchestrating agents; write a retrospective on what went wrong
- Read other people's `CLAUDE.md` files in open-source repos; notice what rules matter
- Pair with a senior on agent-driven work once a week; watch how they write specs and steer
- Keep a "failures log" — every time an agent did something wrong, write down the rule you needed
- Learn Playwright MCP — it will teach you how agents interact with real systems
- Read Anthropic's engineering blog and the Pragmatic Engineer writeups on Claude Code
- Pick one specialty: agent orchestration, evaluation, or platform work — go deep

**Signs you are getting good:**
- You spend more time on specs and review than on typing
- You know when to stop an agent and restart vs. when to guide it
- You write rules that prevent whole classes of bugs, not one-off fixes
- Your PRs get merged faster because the output is cleaner
- Juniors ask you how to structure their agent workflows
- You can estimate a feature in terms of agent hours plus human hours, not story points

**Red flags to avoid:**
- Accepting agent output without reading it carefully
- Thinking "the agent will figure it out" — it will not, and you will pay later
- Skipping fundamentals because the agent handles it — juniors who do this plateau fast
- Adding more tests just because the agent offered them — extra tests can hurt, not help
- Not updating the rules when the agent makes the same mistake three times

---

## Agentic QA

### Old way
Manual test cases in TestRail. Selenium scripts that break on every UI change. Regression suites run by hand. Bugs filed in Jira. The bottleneck before every release.

### New way
Quality strategist. Defines what correctness means. Calibrates test-generation agents. Owns the exploratory testing agents cannot do.

### Responsibilities
- Set acceptance criteria alongside the PO/BA before code is written
- Configure and calibrate the planner → generator → healer agent loop
- Review agent-written Playwright tests for coverage gaps
- Exploratory testing — finding what agents cannot imagine
- Keep evaluation rubrics for AI-powered features (LLM-as-judge, semantic similarity)
- Triage escalations when the healer agent cannot auto-fix
- Produce compliance artifacts — agent traces as audit evidence

### Typical day
Review overnight agent runs (140 tests, 3 failures, 2 auto-fixed). Write acceptance criteria for a new feature. Run an exploratory session on the app. Update an LLM-judge rubric that is being too lenient. Pair with a dev whose PR broke production.

### Tools
Playwright with MCP, QA Wolf, Katalon, Mabl, LLM-as-judge frameworks (Braintrust, LangSmith), TestRail.

### Coverage
0.5–1 FTE, often shared across 2 pods.

---

## Agentic DevOps / Platform

### Old way
CI/CD pipelines. Kubernetes clusters. 3 AM incident response. Infrastructure-as-code in Terraform. Deployment metrics in Grafana.

### New way
Owns the agent platform all pods deploy onto. Security, cost, and visibility for a growing fleet of agents.

### Responsibilities
- Agent identity and permissions — scoped credentials per agent, repo, and environment
- Cost control — token budgets, model routing, caching, rate limits
- Observability for agent runs — traces, tool calls, latency, cost, safety events
- AIOps — anomaly detection and log correlation
- Eval pipelines — prompts and models as first-class build artifacts
- Release management for non-deterministic systems — canaries and feature flags
- Incident response for agent misbehavior — prompt injection, tool misuse, loops

### Typical day
Investigate a cost anomaly from a recursive agent loop. Deploy a new model version behind a 5% canary. Patch an MCP server permission policy. Review the weekly security report. Update "paved road" templates so new pods onboard faster.

### Tools
LangSmith, Helicone, Braintrust for observability. Temporal for durable workflows. Kubernetes and Terraform. LaunchDarkly. AIOps platforms.

### Coverage
0.2–0.3 FTE per pod, usually centralized as a platform team for the whole agency.

---

## The Pod at a Glance

| Role | FTE per pod | Client-facing |
|---|---|---|
| Product Owner | 1 | Yes (daily) |
| Designer | 0.3–0.5 | Occasional |
| Tech Lead | 1 | Occasional |
| Engineers | 0–2 | Rare |
| QA | 0.5–1 | Rare |
| DevOps | 0.2–0.3 | No |

Total: 3–5 humans per pod, doing what used to take 12–15 people. This is why hourly pricing is dying at agencies — the math does not work anymore, and clients know it. The shift is toward outcome-based and fixed-price-per-feature engagements.
