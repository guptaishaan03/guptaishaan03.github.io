---
layout: post
title: "Decoding Skydive: How OpenAI Taught ChatGPT to Drive Your Mac"
date: 2026-12-17
categories: agents
thumbnail: /assets/thumbnails/skydive.svg
image: /assets/thumbnails/skydive.svg
---

*By Ishaan Gupta — an AI engineer's breakdown of the product, the system, and the harness underneath it.*

**Your Mac just got a driver.**

You talk. It clicks, types, and finishes the work — while you watch, hands off the keyboard.

That became possible because five things matured at the same time:

- **Eyes** — models that can see a screen
- **Hands** — models that can call tools, not just talk
- **Knowledge** — models that fetch facts instead of guessing (RAG)
- **Memory** — models that remember across a session
- **The harness** — the loop, tools, permissions and checks built *around* the model

On **December 14, 2026**, OpenAI put them together and shipped **Skydive**. In its demos, Skydive works inside **Premiere Pro** and Illustrator, drafts email, and plays a browser game. In business terms: *"cut this footage into a 30-second product animation, caption it, export it"* — or *"model this part in Blender and render three angles"* — is now **a sentence you say, not an afternoon you spend.**

**The interface is no longer the app. It's the conversation.**

> **⏱ The 30-second brief**
> **What it is:** a desktop agent inside ChatGPT for Mac — voice in, a live stream of your screen, and it clicks and types while you watch.
> **Core techniques:** *stream* perception instead of polling screenshots · speculate on half-finished instructions, prune when the full context lands · the harness owns state, verification and gates — the model is one layer of six.
> **Steal this for your system:** route models per step (cheap and fast for the loop, frontier only for hard calls) — and put a human gate plus a kill switch on anything irreversible.

## What Skydive is, in one paragraph

**Skydive is a desktop agent.** It lives in the ChatGPT desktop app on macOS, sees your entire screen as a **live video stream**, listens to streamed voice (or reads typed instructions), and operates your apps with a virtual cursor and keyboard — starting on the first step *while you are still describing the task*. It can also **guide instead of act**: drawing circles, arrows and notes on an overlay above your apps. Underneath is **GPT-6.1 Terra** — the same model behind OpenAI's existing computer use. Skydive is not a new model. **It is new software around the model. That software is the story.**

| Fact | Detail |
|---|---|
| Launched | December 14, 2026 |
| Where | ChatGPT desktop app, macOS 26+ |
| Model | GPT-6.1 Terra (unchanged — the harness is new) |
| Who gets it | Pro (outside EEA/UK/Switzerland), Business Premium |
| Permissions | Screen Recording + Accessibility (+ Microphone for voice) |
| Speed claim | **17× faster** (Default), **26× faster** (Fastest) than OpenAI's previous computer use — *OpenAI's own tests* |
| Stop control | Move the mouse to take over; **Esc Esc** kills it |
| Hard limits | No pinch/zoom, no locked Mac, no second device |

## The whole system, in one picture

![Skydive's system: user, streaming perception, planner, action tools, apps — with safety gates and context underneath](/assets/diagrams/skydive-system.svg)

Read it left to right: **you speak → the desktop streams to the model → the planner picks the next step → a tool acts → the changed screen streams back.** Two blocks sit underneath everything: **safety gates** and **context**. Remove either and the top row is a demo, not a product.

## Component by component

**1. Streaming perception.** Every earlier computer-use agent worked from screenshots: act, wait, screenshot, repeat. Skydive replaces that with continuous video — *"Skydive instead sends a live video feed of the entire desktop so the model can see the screen continuously, including while actions are running."*

![Screenshots poll and wait; a stream just flows](/assets/diagrams/streaming.svg)

That single change is most of the 17–26× speedup:

- **No blind gaps** — the model sees animations, loading spinners, its own cursor
- **No polling tax** — it never pays to ask "what changed?"; the change arrives
- **Actions overlap perception** — it watches *while* it acts, like you do

**2. Streaming voice + speculative start.** Your voice arrives as a stream, not a finished recording — so Skydive starts *thinking and moving* on a **half-finished sentence**, the way a sharp human assistant does. Say *"we need to improve this project…"* and, in the background, it is already:

- **Classifying** what you most likely mean, from the screen and your history
- **Spinning up candidate threads** — the obvious ways this project gets improved (fix the failing tests, update the docs, refactor the module)
- **Starting the most obvious one** — especially the work you *left off before*
- **Holding the rest as light prep**, not commitments

Then your sentence lands — *"…start with the tests I left failing yesterday"* — and it **prunes**: the non-plausible candidates are dropped, the confirmed one continues at full speed. Speculation buys the speed; pruning keeps it honest. A wrong guess costs a little prep work, never damage, because nothing irreversible runs on half a sentence.

![Speculative branches: start on half a sentence, prune when the full context lands](/assets/diagrams/speculation.svg)

**3. The planner.** GPT-6.1 Terra reads the stream plus your instruction and decides the *next* action — not a 40-step script written in advance. Planning one step at a time is what lets it survive the reality that apps are slow, dialogs appear, and screens never match the plan.

**4. Action tools.** A deliberately small toolset: **click, type, key, scroll**, plus the **overlay** (draw, circle, annotate). Small tool surfaces are a design choice, not a limitation — every tool is a thing that must be verified, permissioned and made safe.

**5. The overlay / guide mode.** The most underrated component. Skydive can point instead of press — circle the setting you asked about, annotate the screen, then take the cursor only when you say *"do it for me."* **Teaching and doing are the same system at two trust levels.**

**6. Safety gates.** Skydive pauses before irreversible actions — sending a message, permanently deleting a file — and stops instantly on Esc Esc or a mouse grab. Its two permissions (see everything, click anywhere) are total, so the gates are not decoration. Prompt injection — instructions hidden in a web page, now with a cursor attached — is the open problem here.

**7. Context, memory + state management.** The quiet superpower. Skydive maintains a living **task state** — what's on screen, what you asked, what's done, what's still open, and what you were doing *before this session*.

![Three state feeds into one task state — that's what makes resumption possible](/assets/diagrams/state.svg)

That's how *"improve this project"* can be a complete instruction: **state turns a vague command into a continuation.** The agent doesn't cold-start; it resumes — picks up the failing tests from yesterday, not a generic checklist. Every serious agent system ends up here: the model is stateless, so the *harness* must own the state.

## The real subject: the harness

![The perceive-plan-act-verify loop at Skydive's core](/assets/diagrams/skydive-loop.svg)

Strip the launch video down and Skydive is a loop: **perceive → plan → act → verify**, repeated, with gates. The model only fills two of the four steps. Everything else — streaming, tools, retries, permissions, verification, the kill switch — is **harness**: the engineered system around the model. Broken into parts, it looks like this:

![The harness in six layers — the model is one of them](/assets/diagrams/harness-parts.svg)

This is the same lesson ML platforms learned a decade ago, twice over:

> "Many applications today are data-intensive, as opposed to compute-intensive."
> — Martin Kleppmann, *Designing Data-Intensive Applications* (2017). Skydive is the agent version: the bottleneck is no longer the model's intelligence, it's the **data path** — how fast and how faithfully the screen reaches the model.

> "Hidden technical debt in machine learning systems" is everything *around* the model — Sculley et al. (Google, 2015) showed the ML code is a small fraction of a real ML system. **For agents, the fraction is smaller still.** The model is the engine; the harness is the car.

> "We're building a future where ChatGPT doesn't just respond to your prompts, it helps you get things done."
> — Nick Turley, Head of ChatGPT, on the Sky acquisition (Oct 2025). The getting-things-done part is interface and harness work, not a bigger model.

**System-design lessons Skydive makes concrete:**

| Lesson | In Skydive | Source |
|---|---|---|
| Optimize the data path, not just the model | Screenshots → live stream = 17–26× | Kleppmann, DDIA |
| **Stream, don't poll** | Continuous video + voice streams replace request/response at every boundary — perception, speech, even thinking runs *while* input is still arriving | Streaming systems design (Kafka-era) |
| **Route models by step, not by ego** | A fast, cheaper tier handles the high-frequency loop; heavy reasoning is spent only where a step actually needs it. Cost and latency are per-step decisions | Huyen, *AI Engineering* — model routing |
| **Speculate, then prune** | Start candidate work on partial input; drop branches the moment full context kills them — CPU branch prediction, applied to tasks | Computer architecture, by analogy |
| **The harness owns the state** | Task state (done / doing / open + your work history) is maintained outside the stateless model — that's what makes resumption and anticipation possible | Kleppmann, DDIA — state and derived data |
| The system around the model is the product | Same Terra model, new harness | Sculley et al., 2015 |
| Design for failure, verify every step | Perceive-after-act loop, retries | Chip Huyen, *Designing ML Systems* |
| Least privilege + human gates on irreversibles | Pause before send/delete, Esc Esc | Every safety system ever shipped |
| Small, sharp tool surfaces beat general ones | Click/type/key/scroll + overlay | Unix philosophy, applied to agents |

Two of these deserve emphasis, because they're the ones people miss:

- **Streaming is an architecture, not a feature.** Once perception is a stream, everything downstream changes shape: planning becomes continuous, verification is free (the result is already on screen), and "latency" stops being a model property and becomes a *pipeline* property.
- **Cheap-fast + expensive-slow is the default shape now.** A desktop agent makes hundreds of micro-decisions a minute. Running the biggest model on all of them is like hiring a surgeon to open your mail. The harness routes: fast tier for the loop, frontier tier for the hard calls.

## Where this goes next — the products that could come

Not "Skydive, but better." Based on where the technology is heading, these are the **new products** this unlocks:

- **The OS agent layer** — every operating system ships with a resident agent that sees the screen and acts across apps; "installing software" starts to mean "giving your agent a new skill"
- **Mission-control for agents** — a supervision product: ten agents working in parallel across your machines, one dashboard of what each is doing, what it's waiting on, and what it changed
- **The work-resumption assistant** — a product whose whole job is continuity: it tracks every open loop across your apps and, each morning, has the obvious next steps already prepped
- **Natural-language automation builders** — describe a workflow once ("every Friday, pull these numbers into that deck") and get a permanent, scheduled automation — Shortcuts, rebuilt by conversation
- **Creative-suite co-workers** — vertical products for video, design and 3D: an agent that lives inside Premiere or Blender, takes voice direction, and produces draft cuts and renders for review
- **Ops agents for business teams** — sales, finance and support versions that work the CRM, the spreadsheet and the inbox as one continuous task, with approval gates a manager can audit
- **Agent app stores** — a marketplace of pre-built harnesses: tools, gates and evals packaged per profession, all renting the same underlying models
- **Guide-mode tutors** — software that teaches by pointing at your actual screen and your actual file, instead of a help article about someone else's

The pattern in every one of them: **the model is rented; the product is the harness, the state, and the trust.**

## My own build: skydive-harness

I didn't just want to write about this — I've been building my own version, to learn where the hard parts actually are.

### What it is

[**skydive-harness**](https://github.com/guptaishaan03/skydive-harness) — a model-agnostic, voice-first desktop harness, inspired by the same ideas Skydive ships.

### How it's built

- **Perception** — change-triggered: the screen is only re-read when something actually changed
- **Action tools** — click · type · key · scroll, nothing more
- **Verify-every-step loop** — every action is checked against the new screen before the next one
- **Safety gates** — send / delete / pay / submit are **default-denied** until a human approves
- **Speculative execution** — starts on partial speech, prunes as the instruction completes
- **Routing** — all model calls go through my own [LLM gateway](https://github.com/guptaishaan03/llm-gateway)
- **Measurement** — a fixed 10-task benchmark, including a fully hands-free accessibility scenario

### Honest state of the build

- ✅ Perceive → act → verify loop proven end to end
- ✅ Benchmark task 1: **5/5 runs**
- ✅ Fault injection (a dropped type action) caught by verification, passed on retry
- ✅ **100+ tests, CI green**
- 🔨 Current frontier: real-desktop grounding — the loop is proven, the real screen is next

### The lesson it taught me

**The loop and the gates are the product. The model is a component.** Skydive's architecture says the same thing at a billion-dollar scale.

## Try the open-source version: Bob

Don't have Skydive access — or want to see the harness idea without the walled garden? **Bob the Notchling** is the open-source alternative, and it's a genuinely good resource:

- **What it is** — a free, MIT-licensed agent that lives in your Mac's notch and uses your Mac for you
- **Your model, your choice** — Claude, Gemini, or a local model via Ollama / LM Studio; Skydive gives you OpenAI's model only
- **Same safety shape** — it acts with its own cursor while you watch, and asks **Allow / Cancel** before anything consequential
- **Local ears** — speech recognition runs on your Mac (Apple's built-in), no audio leaves the machine
- **Honest limits** — it's early: Apple Silicon only, and the download isn't notarized yet

Get it: [github.com/Souravdey777/notchling](https://github.com/Souravdey777/notchling) · [notchling.souravdey.space](https://notchling.souravdey.space)

Bob is also the proof of this article's prediction section: Skydive shipped on a Monday, and the open-source harness clones were already appearing within days. **The model is rented. The harness is the product — and now it's a product anyone can fork.**

## Read next

- OpenAI — [Computer-Using Agent](https://openai.com/index/computer-using-agent/) (the CUA research post behind Operator)
- OpenAI — [acquires Software Applications Inc., maker of Sky](https://openai.com/index/openai-acquires-software-applications-incorporated/)
- [ChatGPT Can Now Drive Your Mac](https://loopandstack.tech/posts/chatgpt-can-now-drive-your-mac/) — a careful technical read of what streaming changes
- Kleppmann — *Designing Data-Intensive Applications*; Huyen — *Designing Machine Learning Systems*; Sculley et al. — *Hidden Technical Debt in Machine Learning Systems* (2015)
- And the platform prequel to this story: my breakdown of [Uber's Michelangelo](/decoding-michelangelo-uber-ml-platform/)

---

**Sources:** OpenAI's Skydive launch coverage and GPT-6.1 Terra system card appendix (Dec 2026), OpenAI's CUA post and Operator system card (Jan 2025), OpenAI's Sky acquisition post (Oct 2025). Speed figures are OpenAI's own published comparisons.
