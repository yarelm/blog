---
title: "Rethinking the AI SDLC: From Writing Code to Gardening Systems"
description: "The principles behind our AI-native SDLC, and the exact five-phase workflow we use to ship"
date: 2026-12-23
draft: false
images: ["/images/ai-sdlc/preview.png"]
---

Building with AI agents has made generating code almost effortless. The bottleneck is no longer coding. It’s knowing *what* to build, keeping the codebase healthy over time, and verifying that changes actually work, without turning humans into rubber stamps.

Over the past year, I’ve been building and iterating on our own AI-native Software Development Lifecycle (SDLC) at Backline.ai. Here are the principles behind it, and the exact workflow we use to ship.

> **TL;DR**
>
> - Human attention is the new bottleneck. Spend it only on judgment, context and taste.
> - You’ll want to reach a point where most AI-generated code isn’t reviewed by a human. Save review for changes that are risky or hard to undo.
> - End-to-end verification is what makes that safe. Tests prove the parts work; only E2E proves the system does.
> - Keep the codebase healthy by gardening it: guardrails, review agents, frequent refactoring.
> - Keep the decisions and intent, not the design. Code tells you *how*, but not *why*.
> - Build in small, verified slices, riskiest first, so wrong assumptions fail early and cheaply.

One caveat before we start: this workflow changes constantly. It’s the result of about a year of experiments, dogfooding and trial and error, and it reached a stable point we’re happy with. People use it every day, and internal feedback keeps trending up. It won’t stop changing here.

The same goes for the principles below. Some of them may turn out to be wrong at some point, and that’s fine. Things move fast, so we have to keep an open mind and let go of old habits and old assumptions, including the ones in this post.

## Core principles

Eight ideas shape the workflow. They rest on three pillars.

### Pillar 1: Spend human attention wisely

#### Human attention is the bottleneck

If coding is no longer the constraint, something else is. For us, it’s attention. An agent can produce a week’s worth of plans, questions and code in an afternoon, and all of it lands on a person who has other work to do.

That changes what a good process looks like. The old question was “how do we produce more?” The new one is “where do we spend the limited hours a person can really think?” Every time an agent pulls a human in, it spends from that budget. So it had better be for something only a human can give: judgment, context, taste.

I design everything around that. Agents should figure out what they can on their own and come to us only with real decisions. When they do, the decision should be small and clear enough that we can give it real thought.

The failure mode is easy to slip into: a process full of checkpoints where people approve things they haven’t really read.

![Funnel: agents turn out plans, questions, code, PRs and docs and work through them, and only real decisions reach you.](/images/ai-sdlc/attention-funnel.png)

Agents handle what they can on their own; only the real decisions reach a person.

#### Not all code is created equal

I believe most AI-generated code **shouldn’t** be reviewed by a human. That doesn’t mean all code is equal, though.

It also doesn’t mean we own it any less. We don’t read every line or know every small detail, but **we still own the outcome**. Every engineer who ships a PR needs to feel comfortable with the result, even if they never looked at the code. When something breaks, “it’s Claude’s fault” is not a good excuse.

Instead of reviewing everything (or nothing), we explicitly define changes that are **high risk** and genuinely benefit from a human pair of eyes, like:

- **Stateful schema changes** (database schemas, Temporal contracts)
- **APIs**
- **Agent prompts, skills and tools**
- **High-risk critical paths**: high business-risk migrations, authentication flows and so on

These are the changes that are painful to unwind. Changing a public API or migrating production data once you have real users can be a real pain, so it makes sense to review those up front.

Everywhere else, the engineer’s attention moves from the code to the design. We review designs more often than we used to, and on PRs eligible for human review, we mostly ask questions: why this approach, what happens when it fails, how was it verified? We look at the code occasionally, but mostly skim it for the high-level picture and the component structure. Close, line-by-line reading is mostly for the high-risk areas.

![Two-by-two of how hard a change is to undo against its blast radius. Schema changes, public APIs, agent prompts and auth get human review; routine tasks, refactors and tests ship with agents.](/images/ai-sdlc/risk-map.png)

#### You can outsource the building, not the thinking

It’s so easy to build nowadays that many people skip the thinking entirely.

An AI SDLC should center on understanding problems deeply and turning them into simple, maintainable, reliable solutions. How much engineering judgment you need sits on a spectrum, and it depends heavily on what you’re building.

Take agentic flows, which is mostly what we build. You might be surprised to hear this, but **LLMs are actually pretty bad at AI engineering.** There are two reasons. First, AI engineering practices shift monthly, while LLMs are mostly trained on past knowledge. Second, a quick patch is riskier in an agent than in regular code. Agents are non-deterministic, and it’s easy to overfit: the patch fixes the case you tested and breaks others.

On the other hand, plenty of standard backend tasks need far less human judgment. Some of them we can automate end to end, like a “factory”.

As a rule of thumb, I think good signs of areas that may still require more careful judgment are:

- Areas that require specific expertise/domain knowledge/taste that LLM knowledge lacks
- Critical areas that an issue there can mean high risk for the business, like payments logic.

The good news is, that for many of these cases, you don’t necessarily need to keep a human involved over time. You can still climb the hill and reduce human involvement by crafting skills and domain guidance into the codebase. For example - if you’re building an agentic harness, or building a system to analyze your data, build a proper eval, and define your north stars as a skill, don’t rely on the LLM to make the smart calls.

![Curve showing human judgment rising with missing expertise, from standard backend tasks, some of which can run without a human, to agentic flows, and with business risk: critical areas like payments sit above the curve. Skills, evals and domain guidance lower it.](/images/ai-sdlc/judgment-curve.png)

### Pillar 2: Keep the garden healthy

#### From programmer to software gardener

Even if humans aren’t reviewing every line, keeping the codebase maintainable still matters, maybe more than ever. I’ve watched agents become noticeably less effective the moment a codebase gets bloated. Benchmarks like [SlopCodeBench](https://www.scbench.ai/) back this up: agents still struggle to keep code quality up over time.

We aim for code that is:

1. **Validated:** it works, it’s tested end to end, and there are no obvious bugs.
2. **Simple:** no unnecessary complexity or over-engineering.
3. **Well modularized:** cleanly split into domains and components with clear responsibilities and ownership, so when the agent makes a change, it will be focused.

We keep it that way by shifting from writing every line to gardening the system:

- **Building the trellis:** keeping Claude rules, linters and skills up to date so agents follow our standards.
- **Pruning:** dedicated review agents that check other agents follow the rules.
- **Weeding:** we accept that tech debt will pile up, and we map and clean it regularly. Refactoring is fast and cheap now. Doing it often is just part of being a code owner.

#### Layers of verification

Each layer of verification adds more confidence to merge and deploy with less human involvement, and removes a bottleneck along the way:

- **Layered tests:** The wider the net, the higher the confidence. This is a golden age for testing: agents can now write all the tests you never had time for.
- **End-to-end (E2E) verification:** an agent spins up a replica of the system, uses it like a real user, watches how it behaves and returns evidence that it works.

E2E verification skill is the one capability I think every dev team should work toward. Tests may prove the parts work. Only E2E proves the system does what it was meant to do and it actually works.

We use [Tilt](https://tilt.dev) to bring up our system in remote cloud workspaces. Within minutes, the agent has a running system with the changes, plus access to APIs, the DB, observability and everything else it needs to verify.

### Pillar 3: Capture knowledge, not documents

#### Design emerges while you build

We started with up-front design: a design phase where an engineer spent most of their time planning, brainstorming and writing a spec. That worked for straightforward tasks. For complex ones it often didn’t, because complex tasks are full of unknown unknowns, and often can’t be planned properly in a single agentic session.

Design for complex tasks is an evolution. It emerges through writing code, prototyping, researching and getting engineering feedback. The odds of nailing the final design or spec before touching the code are low. So we start with a brainstorm that leads to a **non-binding, high-level approach doc** (more in Phase 2), not a rigid spec.

We still want engineers aligned on the high-level architecture, even if they can’t follow every change. So we generate HTML design artifacts they can review, mostly by asking Claude targeted questions about how things fit together.

#### Keep the decisions and intent, not the design

Design docs really contain two things:

1. *How* the solution works.
2. *Decisions* we made, and *why*.

Solutions change constantly. If you want to know how something works, ask Claude to read the code and explain it. No need to keep a stale design doc. The code is the source of truth.

Decisions are a different beast. Code rarely tells you *why* a choice was made. Two months from now, when someone touches that area, you want them to know the context before they undo it. Without it, it’s like hiring a brand-new engineer every single day: capable, but with zero context about the system or the business.

So our agents create and update **ADRs (Architectural Decision Records)** throughout the process. ADRs might not be the perfect medium, but capturing the *why* has already proven hugely valuable.

![A design doc splits in two: how it works is not kept because the code is the source of truth; why, the decisions and intent, is kept as ADRs.](/images/ai-sdlc/how-vs-why.png)

#### The SDLC evolves as models improve

I’ve made significant changes to the workflow every time a new model dropped. With Opus 5.0, the skills needed heavy guidance on communication style. By Opus 5.5, the model mostly figured it out on its own, so I stripped most of that out. At some point I even stripped almost half of the skill contents.

The trend is clear: our skills get smaller and leaner over time. We spend less effort policing model quirks and more time refining the actual procedures.

## The SDLC phases

The workflow moves through five phases. Each phase is a dedicated skill with a clear purpose, and every skill saves its state in files kept in a shared git repo. Some phases are tailored to specific personas (PMs, engineers, UX designers), so a feature might start with a PM shaping the product intent before handing off to an engineer.

{{< video src="videos/one-feature.mp4" label="One feature moving through the five SDLC phases, showing the five moments where a person is involved" >}}

`Intent (Product / UX / Engineering) → Approach → Delivery → Ship → Conclude`

By design, **this is not a waterfall.** Real development rarely moves in a straight line, so the workflow lets you loop back whenever new information turns up.

In practice, it’s very dynamic. A product question can come up halfway through the process, and we challenge it against the product intent before moving on. Sometimes we even add a slice or change the design in the middle of delivery. We accept that as part of the process.

![The five phases, Intent, Approach, Delivery, Ship and Conclude, with PR feedback looping from Ship back to Delivery.](/images/ai-sdlc/phases.png)

### 1. Intent

- **What:** Frame the problem and the desired outcome before anyone proposes a solution.
- **Who:** A PM, a UX designer or an engineer, depending on the change.
- **Output:** An **Intent Brief**.
- **Why:** When building is cheap, the costly mistake is solving the wrong problem.

#### Product Intent

The agent interviews the PM about the problem, how the customer experiences it, and the desired outcome. Given customer transcripts, requests and testimonials, it can also sum up what the change solves for them.

**Example:** say we’re building an LLM customer support agent, the feature in the video above. The PM starts with “we need a support bot”. The interview gets to the real problem: customers wait too long for answers to simple questions. The Intent Brief captures that problem and the outcome we want: customers get quick answers they can trust. It doesn’t say how to build it.

> **Why an Intent Brief and not a PRD?**
>
> I wrote about it [here](https://www.yarelm.com/product-intent-over-prds/). Short version: we tried PRDs, and their strict requirements overfit the whole process. They pinned it to the first product exploration, before any engineering perspective, and we ended up with overcomplicated solutions.

#### UX Intent

We recently added a skill for our UX designer, focused on UX exploration, brainstorming and prototyping. It builds on the Product Intent and connects to Figma, a mocked front end and Storybook.

#### Engineering Intent

Some changes don’t touch the UI but still affect the system: breaking up a monolith component, moving a workflow to Temporal, fixing high backend latency, or fixing bugs. For these, a short intent step keeps engineers focused on the problem first, before heading toward a solution.

### 2. Approach

- **What:** Brainstorm and outline an initial technical approach.
- **Who:** An engineer, using the Intent Brief as input.
- **Output:** A **non-binding approach doc**
- **Why:** Sometimes you understand the problem but see no clear path to build it: the architecture is unfamiliar, the solution is full of unknown unknowns, or it may not even be feasible. This phase meets the intent with technical reality and lands on a “good enough” starting approach.

**How it works:**

1. The agent explores the codebase with subagents, broadly at first, then zooming in.
2. It generates a list of **brainstorm threads**. Some are discussions that need engineering judgment, some are research (online, production logs, Slack), and some are quick prototypes or spikes. Each thread is a fork that narrows the path.
3. Once the engineer and agent work through the threads, the agent drafts an approach, runs a subagent pass to try to simplify it, and presents it for review.
4. The engineer challenges, questions and approves it. The approach doc is expected to change during delivery and is never treated as a source of truth.

**Example:** for the support agent, the threads could be a discussion (one agent or several?), some research (how should it get customer data: existing APIs or a new service?) and a quick prototype (can one prompt answer them well?). The approach doc lands on one agent with a few internal data tools, and names answer quality as the biggest unknown.

### 3. Delivery

- **What:** Plan the work, build the solution, and verify it works end to end.
- **Who:** An engineer, starting from the approach doc.
- **Output:** The **implementation**, verified end to end.
- **Why:** A large task planned in one go hides its unknowns and its assumptions. Small, verified slices surface them early, while they’re still cheap to fix.

#### Why we work in slices

Delivery starts with a **Slice Map** where we divide the work into slices. A *slice* is a self-contained unit of planning and execution that ends with verification. We slice for two reasons:

1. **Context management:** asking an LLM to plan and build a massive task in one session drives up cost and lowers quality. Details get forgotten and mistakes creep in. If you’ve worked in one long session through a few rounds of compaction, you’ve felt it.
2. **Vertical slicing:** building and verifying a thin end-to-end piece early gives you real insight to steer the next slice.

The slice method mirrors how seasoned engineers worked before AI: you uncover obstacles by building, not by predicting every edge case on paper.

#### Slices are ordered by what they teach us

A slice map can look like a to-do list, but the order is the point. The biggest unknown goes first, cut down to the smallest real thing that can answer it.

Every plan rests on assumptions: the model can do this task, the data we need exists, the library behaves the way the docs say. Most are fine. One or two are wrong, and you can’t tell which by reading. So each early slice is an experiment: it says what we expect to see, and what changes in the plan if we don’t.

When an assumption fails in slice one, it costs an hour and we replan. When it fails after everything else was built on top of it, it costs the whole project, and you may end up starting from scratch.

Back to the support agent. The riskiest assumption is that the core prompt can answer support questions well at all, so that goes first:

| Slice | What we build | How we verify |
| --- | --- | --- |
| 1 | A basic agent that answers support questions | Real LLM calls against an eval dataset, responses graded |
| 2 | Integrate the agent with internal data tools | Tool-calling accuracy on real queries |
| 3 | Expose the agent via backend APIs and persist state in the DB | Integration and API contract tests |

If slice 1 fails, you lose an hour, not a night of tokens spent building the full architecture.

![Two timelines. With the riskiest work last, the experiment fails after everything is built. With it first, it fails in slice 1, the plan changes and the rest is built.](/images/ai-sdlc/slice-order.png)

#### The slice loop

Each slice runs a tight loop. Only two of its eight steps need a human:

1. Start with a fresh LLM context.
2. Explore the codebase and draft a plan.
3. Ask the engineer any critical judgment questions, usually a few. (**human**)
4. Walk the engineer through the plan for pushback and approval. In the background, a plan-reviewer subagent looks for conceptual issues and simplifications. (**human**)
5. Create or update ADRs from the decisions made.
6. Build, following our coding guidelines and rules, and run the tests.
7. Run lean simplification subagents to catch code smells and complex code. Fixes that don’t change the agreed behavior are applied automatically.
8. Verify end to end via Tilt, where relevant.

After approval in step 4, the build and verification run completely on their own.

![The eight-step slice loop. Only step 3, key questions, and step 4, plan review, need a human.](/images/ai-sdlc/slice-loop.png)

> **What’s in a slice plan?**
>
> - Build steps: what and why, and the files expected to change
> - A Mermaid diagram of the change, when it helps
> - High-risk items to review up front: skill or prompt changes, DB schema changes, public APIs
> - How the slice verifies itself, usually tests plus E2E via Tilt
>
> It’s not a complete implementation plan. It leaves room for the build, but defines what “done” means and settles the high-risk parts up front.
>
> The goal is a plan you can read and understand in under 5 minutes.

#### Types of slices

The slice map changes as you learn. You can add slices mid-delivery, or go from an E2E slice back to a build slice.

| Slice | When it’s used | Added |
| --- | --- | --- |
| **Build** | The classic: explore, plan, build, test, using the loop above | By the slice map |
| **Think-Through** | You hit an unexpected obstacle mid-delivery and need to research or brainstorm it properly first | By hand, when needed |
| **Readiness** | Subagents review the work through separate lenses (security, deployment, testing), rank issues by impact and risk, and suggest fixes | Automatically, near the end |
| **E2E Verify** | Spin up the whole system with Tilt and verify the work against the product intent and the slice decisions | Automatically, last |

The E2E Verify slice is arguably the one that matters most. Because it knows the product intent and every slice decision, it can build a verification plan that checks the right things and returns feedback you can act on, as well as visuals like screenshots or videos.

### 4. Ship

- **What:** Get the verified work merged and deployed.
- **Who:** The engineer, with the agent doing the legwork.
- **Output:** The change, **merged, deployed and confirmed working** in production.
- **Why:** Code isn’t done when it’s written. It’s done when it runs in production and behaves as intended.

Once every slice is verified, the agent takes the change from PR to production:

1. **Pick the PR structure.** The agent suggests a single PR or stacked PRs. Stacking mostly helps when a change spans several layers or services.
2. **Open the PR** with a title and notes that follow our conventions.
3. **Keep it green.** The agent monitors CI, fixes failures, rebases on main and resolves conflicts automatically.
4. **Review.** CI code review bots, running on a different LLM model, review the PR with our custom rules and guidance. Humans do a focused review too, when needed.
5. **Triage reviewer comments.** When a human or bot leaves a PR comment, the agent reads it, investigates the code, and builds a structured breakdown:
   - **TL;DR** of the comment
   - **Is it real?** Yes or no, backed by evidence from the code
   - **Impact:** what happens if it occurs
   - **Probability:** a rare edge case or a common path
   - **Suggested fix:** apply it on the spot, or start a new Delivery slice if it’s substantial
6. **Verify after deploy.** Once the PR is merged and deployed, the agent verifies the deployment went well, then triggers the flow and watches it through logs, Temporal and traces. If something breaks, it’s handled with a fix.

At any point in Ship, feedback can start a new Delivery slice and loop right back.

**Example:** on the support agent’s PR, an engineer asks what happens when a data tool times out. The agent checks the code and finds that it would answer without the data. That’s real, high impact and likely enough, so it becomes a new slice with its own verification.

![Ship flow: open PR, CI checks, review triage, merge and deploy, post-deploy. Substantial fixes and hotfixes go back through a Delivery slice and a new PR.](/images/ai-sdlc/ship-flow.png)

### 5. Conclude

Once the PR is merged and deployed, the agent reviews every artifact from the ticket, writes a short summary of how development went, pushes the artifacts to our shared SDLC repo, and closes the ticket.

## Can the factory be faster and more autonomous?

It depends on the system’s complexity, the risk of failure, and the task at hand.

For trivial tasks, like adding an API that fetches data from the DB, we run a fast pass through the process, and it needs little human time. For a new agentic flow that needs research, back and forth and discovering unknowns, we stay much more involved. But even so, we ship faster and the quality of our solutions is evident.

![A deep pass for a new agentic flow uses all five phases in full. A fast pass for a simple API keeps Delivery and Ship and makes the other phases light.](/images/ai-sdlc/fast-vs-deep.png)

Both tasks go through the same phases; the fast pass spends human time only where the work is.

## Things we tried and dropped

- **PRDs.** Strict requirements overfit the process and led to overcomplicated solutions. We moved to Intent Briefs.
- **Up-front design.** A long design phase before any code worked for simple tasks and broke on complex ones. We moved to a brainstorm and a non-binding approach doc.
- **Design docs as living artifacts.** The *how* went stale as fast as the code changed. We kept only the decisions, as ADRs.

## Build your own SDLC or buy a “software factory”?

This debate is everywhere right now, so here’s where I stand.

I started building our in-house SDLC about a year ago. Back then there were no mature SDLC products, and the open-source frameworks I tried didn’t fit our needs. It’s never been a full-time job: I spend about 20 to 30% of my time building and maintaining it, and use it daily for the rest of my work.

Since then I’ve changed the flow countless times. Some changes came from models improving and needing less guidance. Others came from tailoring it to **us**, through feedback and daily use. That second kind, an SDLC shaped around **your** team, is the part I doubt any product can give you.

I’ve worked on dev tools before, and I know how hard it is to build one that is both powerful and generic. Every org and project differs in reliability needs, compliance, tech stack and conventions.

Best practice shifts monthly, and nobody knows where it will land. An in-house SDLC lets you adapt **very quickly**; a product ties you to someone else’s roadmap.

There’s no right answer, and either way someone has to define and maintain your process. For now, I think building in-house is worth far more, if you can commit the time and the right people: senior engineers with strong engineering and AI intuition, an open mind to keep challenging the process, and the soft skills to bring others along.

## What’s next

As models improve, our harnesses will get leaner. We’ll relax more guardrails and checkpoints as we build the trust to give agents more autonomy.

Next on our roadmap: making the process more efficient while keeping it safe. That starts with **running entire SDLC sessions in the cloud**: agents work on their own, design and PR review focus on what matters, and engineers get a Slack ping only when human judgment is actually needed.

We also want to go deeper into the edges of the process: **product and production**. Agents will distill insights from both and feed them back into the process, so a human can prioritize and pick what we work on next.

The AI SDLC has become less about technical tricks and much more about **process and workflow**. AI will probably never read our minds. Our role as humans stays centered on defining and shaping intent and goals for our specific needs. The job is finding the right balance between when to take control and when to let go.

*How is your team handling the human attention problem? I’d love to hear.*
