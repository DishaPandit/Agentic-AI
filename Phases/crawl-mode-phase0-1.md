# Crawl Mode: Phase 0 + Phase 1

**Rule for this document: no session is too short.** If you have 10 minutes, read one subsection. If you have 0 minutes for a week, nothing breaks. There is no calendar attached to this. Check things off when true, not when scheduled.

---

## Phase 0 — Mindset Shift (~20 min total)

### The four levels, and where you're going

**1. ChatGPT usage** — You ask a question, you get an answer, you copy-paste it somewhere. No project memory, no structure. This is what most people mean by "using AI."

**2. Vibe coding** — You tell Cursor "build me a login page" and accept whatever it generates without a spec, without review discipline, without understanding the output. It works until it doesn't, and when it breaks you can't debug it because you never understood it in the first place. This is the trap your mentor is warning you away from — not because AI-generated code is bad, but because *ungoverned* AI generation produces code you don't own.

**3. Professional AI-assisted software engineering** — You still write specs, still design architecture, still review every diff line by line before merging — you just use AI as a very fast, very well-read junior engineer to draft implementation against *your* spec. The engineering judgment stays human. The typing gets faster.

**4. Agentic workflows** — Multiple AI "agents" with defined roles (planner, coder, tester, reviewer) hand work to each other with a human approving at defined checkpoints, instead of one long unstructured chat. This is Phase 3–4 territory — don't worry about it yet.

**Where you are right now:** solidly capable at level 1, dabbling in level 2 without realizing it (using Cursor without rules/skills = vibe coding even if the code looks fine). The entire point of this roadmap is to move you deliberately from level 2 to level 3, then eventually to level 4.

### Self-check
You should be able to say, in your own words, to Ranvijay or Rupesh:
> "Asking Cursor to write code without a spec is vibe coding — it works short-term but I can't maintain or explain the output. I'm learning to give AI structured context (rules, specs, checkpoints) so the output stays reviewable and I stay the engineer, not the code's stranger."

If you can say that sentence and mean it, Phase 0 is done. No further reading required.

---

## Phase 1 — AI Foundations (mandatory subset only)

Everything below is **mandatory now**. RAG, evals, observability, and orchestration theory are explicitly **parked** — you'll hit them naturally in Phase 6, don't spend energy on them now.

Each topic: what it is, why it matters for *you specifically*, one resource, one checkpoint. Don't chase more resources — one good source beats five skimmed ones on a low-energy week.

---

### 1. LLM Basics
**What:** An LLM predicts the next token based on everything in its context. It has no persistent memory between separate conversations unless something (a tool, a file, a system) re-feeds it context.

**Why it matters to you:** This single fact explains almost every weird AI behavior you'll hit in Cursor — why it "forgets" something from an hour ago, why giving it the right files matters more than giving it a clever prompt.

**Resource:** [3Blue1Brown — "But what is a GPT?"](https://www.youtube.com/watch?v=wjZofJX0v4M) (~27 min, visual, no math background assumed beyond what you already have as an engineer)

**Checkpoint:** Explain to yourself why an LLM "hallucinates" in terms of next-token prediction, not in terms of "the AI is lying" or "the AI doesn't know."

---

### 2. Tokens & Context Windows
**What:** Text gets chopped into tokens (roughly ¾ of a word each). The model can only "see" a fixed number of tokens at once — the context window. Everything outside that window doesn't exist to the model at that moment.

**Why it matters to you:** This is *the* reason Cursor rules/skills exist — they're a way of deciding what gets pulled into that limited window at the right time, instead of dumping your whole codebase in and hoping.

**Resource:** [Anthropic docs — "Context windows"](https://docs.claude.com/en/docs/build-with-claude/context-windows) (short, official, directly relevant since you use Claude models in Cursor)

**Checkpoint:** Explain why "just paste the whole repo into the chat" is a bad default strategy, in terms of context window limits — not just "it's slow."

---

### 3. Prompt Engineering
**What:** Structuring your instructions — being explicit, giving examples, specifying format, asking for step-by-step reasoning — measurably changes output quality. It's a skill, not luck.

**Why it matters to you:** This is the fastest-ROI skill on this whole list. Better prompts = better Cursor output *today*, with zero new tooling.

**Resource:** [Anthropic — Prompt Engineering Overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) (official docs, matches the models you already use daily)

**Checkpoint:** Take one prompt you gave Cursor recently that gave a mediocre result. Rewrite it using at least 2 techniques from the doc (e.g., explicit examples, requesting step-by-step reasoning). Notice the difference in output.

---

### 4. Tool Calling
**What:** An LLM can be given "tools" (functions) it's allowed to call — search the web, run a command, read a file. The model decides *when* to call a tool based on the conversation; it doesn't execute anything itself, it just requests the call.

**Why it matters to you:** Every "agentic" thing you've heard about — Cursor editing files, an agent checking Jira, an agent running tests — is tool calling under the hood. Once this clicks, agents stop feeling magical.

**Resource:** [Anthropic — Tool Use Overview](https://docs.claude.com/en/docs/build-with-claude/tool-use/overview) (official, concise, uses the same mental model Cursor is built on)

**Checkpoint:** Name three tools Cursor is likely calling behind the scenes when you ask it to "fix the failing test." (Hint: read file, run test command, write file.)

---

### 5. MCP (Model Context Protocol) — conceptual only, no implementation
**What:** MCP is a standard way for an AI tool (like Claude or Cursor) to connect to external systems (GitHub, databases, Jira, your file system) without every app needing a custom one-off integration. Think of it as a universal adapter.

**Why it matters to you:** You'll see "MCP servers" mentioned constantly in Cursor/agent contexts. You don't need to build one yet — you just need to stop being confused when the term comes up.

**Resource:** [Anthropic — What is MCP?](https://docs.claude.com/en/docs/mcp) (skim the intro and diagram only — do not go into building an MCP server yet, that's explicitly parked)

**Checkpoint:** Explain MCP to a non-technical friend in one sentence: "It's a standard plug so AI tools can talk to apps like GitHub or Slack without custom code for each one."

---

## What happens when you finish this phase

You don't "graduate" into the full 6-month roadmap automatically — we re-check your bandwidth first, because the next phase (Cursor Mastery: Rules, Skills, Agents) is where things stop being reading and start being *building*, and building needs contiguous focus time in a way reading doesn't.

Concretely, here's the sequence:

1. **You finish the 5 checkpoints above** (in any order, any pace).
2. **You come back and tell me.** Don't wait for a "perfect moment" — just tell me when you're through Phase 1, even if it took 3 weeks or 3 months.
3. **We reassess bandwidth at that point, not now.** If your dad's care has found a rhythm by then, we move into Phase 2 (Cursor Mastery) properly — rules, skills, agent modes, how to structure a real Cursor project. If care is still consuming most of your hours, we stay in crawl mode and I'll scope a similarly small Phase 2 slice instead of handing you the full curriculum.
4. **Only after Phase 2 do we touch the Life OS project itself.** Writing Vision.md, Architecture.md etc. is genuinely fun work, but it's also the first place where "I have 15 minutes" stops being enough — so we don't start it until there's real room.

The full 6-month roadmap you originally asked for still exists conceptually — Phase 0 through Phase 6, weekly plans, mini-projects, portfolio strategy — none of it is cancelled. It's just sequenced *after* your bandwidth is confirmed, not before. Crawling toward it counts as progress on it.
