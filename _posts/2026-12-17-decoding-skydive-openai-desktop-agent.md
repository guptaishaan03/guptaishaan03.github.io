---
layout: post
title: "Decoding Skydive: How OpenAI Taught ChatGPT to Drive Your Mac"
date: 2026-12-17
categories: agents
thumbnail: /assets/thumbnails/skydive.svg
image: /assets/thumbnails/skydive.svg
---

*By Ishaan Gupta — an AI engineer's breakdown of the product, the system, and the harness underneath it.*

Skydive did not arrive out of nowhere. **It is what you get when five separate lines of AI research all mature in the same decade:** language models that can *see* (GPT-4V, 2023), models that can *call tools* instead of just talking (function calling, 2023), models that can *fetch knowledge* instead of hallucinating it (RAG, 2020), models that can *remember* across a session (long context + memory, 2024), and — the newest piece — **harness engineering**: the discipline of building the loop, the tools, the permissions and the verification around a model so it can act in the real world without breaking things. Add reinforcement learning on real computer tasks, and the pieces finally fit.

So on **December 14, 2026**, OpenAI shipped the result: **Skydive**, a mode inside the ChatGPT app for Mac where you talk — out loud, hands off the keyboard — and ChatGPT does the clicking and typing while you watch. In OpenAI's demos it drafts email in Gmail, works in **Adobe Illustrator and Premiere Pro**, and plays a browser game in Chrome. Translate that to business: *"Take this footage, cut a 30-second product animation, add the captions, export it"* — or *"Model this part in Blender from the reference image and render three angles"* — becomes a sentence you say, not an afternoon you spend. **That is the shift: the computer's interface is no longer the app. It's the conversation.**

## The road here, in numbers

| Year | Milestone | Why it mattered |
|---|---|---|
| 2020 | RAG paper (Lewis et al.) | Models could look things up instead of guessing |
| 2022 | ReAct | Reasoning and acting interleaved in one loop |
| 2023 | Function calling + GPT-4V | Tool use became an API; models gained eyes |
| 2024 | Anthropic Computer Use | First mainstream "model drives the GUI" demo |
| Jan 2025 | OpenAI Operator / CUA | **38.1%** on OSWorld (humans: 72.4%), **87%** on WebVoyager |
| Jul 2025 | ChatGPT agent | Operator folded into ChatGPT, with a virtual computer |
| Oct 2025 | OpenAI acquires **Sky** | The Workflow/Shortcuts team's Mac interface joins OpenAI |
| Dec 2026 | **Skydive** | Streaming perception + voice + harness, in the ChatGPT Mac app |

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

**1. Streaming perception.** Every earlier computer-use agent worked from screenshots: act, wait, screenshot, repeat. Skydive replaces that with continuous video — *"Skydive instead sends a live video feed of the entire desktop so the model can see the screen continuously, including while actions are running."* That single change is most of the 17–26× speedup: no dead time between frames, and the model sees animations, loading states and its own cursor moving.

**2. Streaming voice + speculative start.** Your voice arrives as a stream, not a finished recording — so the agent begins step 1 on a partial instruction, the way a good human assistant starts moving when they hear *"open the Q3 deck and—"*. Risky if unchecked; powerful because most first steps (open the app, find the file) are reversible.

**3. The planner.** GPT-6.1 Terra reads the stream plus your instruction and decides the *next* action — not a 40-step script written in advance. Planning one step at a time is what lets it survive the reality that apps are slow, dialogs appear, and screens never match the plan.

**4. Action tools.** A deliberately small toolset: **click, type, key, scroll**, plus the **overlay** (draw, circle, annotate). Small tool surfaces are a design choice, not a limitation — every tool is a thing that must be verified, permissioned and made safe.

**5. The overlay / guide mode.** The most underrated component. Skydive can point instead of press — circle the setting you asked about, annotate the screen, then take the cursor only when you say *"do it for me."* **Teaching and doing are the same system at two trust levels.**

**6. Safety gates.** Skydive pauses before irreversible actions — sending a message, permanently deleting a file — and stops instantly on Esc Esc or a mouse grab. Its two permissions (see everything, click anywhere) are total, so the gates are not decoration. Prompt injection — instructions hidden in a web page, now with a cursor attached — is the open problem here.

**7. Context + memory.** What's on screen, what you asked, what's already done. Without a maintained task state, a streaming agent is a goldfish with a mouse.

## The real subject: the harness

![The perceive-plan-act-verify loop at Skydive's core](/assets/diagrams/skydive-loop.svg)

Strip the launch video down and Skydive is a loop: **perceive → plan → act → verify**, repeated, with gates. The model only fills two of the four steps. Everything else — streaming, tools, retries, permissions, verification, the kill switch — is **harness**: the engineered system around the model. This is the same lesson ML platforms learned a decade ago, twice over:

> "Many applications today are data-intensive, as opposed to compute-intensive."
> — Martin Kleppmann, *Designing Data-Intensive Applications* (2017). Skydive is the agent version: the bottleneck is no longer the model's intelligence, it's the **data path** — how fast and how faithfully the screen reaches the model.

> "Hidden technical debt in machine learning systems" is everything *around* the model — Sculley et al. (Google, 2015) showed the ML code is a small fraction of a real ML system. **For agents, the fraction is smaller still.** The model is the engine; the harness is the car.

> "We're building a future where ChatGPT doesn't just respond to your prompts, it helps you get things done."
> — Nick Turley, Head of ChatGPT, on the Sky acquisition (Oct 2025). The getting-things-done part is interface and harness work, not a bigger model.

**System-design lessons Skydive makes concrete:**

| Lesson | In Skydive | Source |
|---|---|---|
| Optimize the data path, not just the model | Screenshots → live stream = 17–26× | Kleppmann, DDIA |
| The system around the model is the product | Same Terra model, new harness | Sculley et al., 2015 |
| Design for failure, verify every step | Perceive-after-act loop, retries | Chip Huyen, *Designing ML Systems* |
| Least privilege + human gates on irreversibles | Pause before send/delete, Esc Esc | Every safety system ever shipped |
| Small, sharp tool surfaces beat general ones | Click/type/key/scroll + overlay | Unix philosophy, applied to agents |

## Where this goes next — my predictions

Product history says the pattern is: research preview → folded into the flagship → becomes the default interface. Operator took 6 months to become ChatGPT agent; Sky took 14 months to become Skydive. So: **(1)** Skydive-class control arrives on Windows and inside every major OS within a year — the OS *is* the final app store for agents. **(2)** The next fight is not model quality, it's **harness quality**: verification, permissions, and audit trails — enterprises will buy the harness with the best brakes, not the fastest engine. **(3)** Voice-first, guide-first interaction becomes the onboarding layer for complex professional software — the manual becomes a conversation. **(4)** Specialist harnesses follow: one tuned for creative suites, one for finance ops, one for engineering — each with its own tools and gates, all renting the same models.

## My own build: skydive-harness

I didn't just want to write about this — I've been building my own version to learn where the hard parts actually are. [**skydive-harness**](https://github.com/guptaishaan03/skydive-harness) is a model-agnostic, voice-first desktop harness: change-triggered perception, click/type/key/scroll action tools, a **verify-every-step loop**, safety gates that default-deny send/delete/pay/submit, and speculative execution on partial speech — routed through my own [LLM gateway](https://github.com/guptaishaan03/llm-gateway), and measured on a fixed 10-task benchmark that includes a fully hands-free accessibility scenario. Building it taught me the same lesson Skydive's architecture teaches: **the loop and the gates are the product; the model is a component.** Current state, honestly: the perceive-act-verify loop is proven end to end (5/5 on the benchmark's first task, fault-injection caught by verification and passed on retry, 100+ tests, CI green) — real-desktop grounding is the frontier I'm on now.

## Read next

- OpenAI — [Computer-Using Agent](https://openai.com/index/computer-using-agent/) (the CUA research post behind Operator)
- OpenAI — [acquires Software Applications Inc., maker of Sky](https://openai.com/index/openai-acquires-software-applications-incorporated/)
- [ChatGPT Can Now Drive Your Mac](https://loopandstack.tech/posts/chatgpt-can-now-drive-your-mac/) — a careful technical read of what streaming changes
- Kleppmann — *Designing Data-Intensive Applications*; Huyen — *Designing Machine Learning Systems*; Sculley et al. — *Hidden Technical Debt in Machine Learning Systems* (2015)
- And the platform prequel to this story: my breakdown of [Uber's Michelangelo](/decoding-michelangelo-uber-ml-platform/)

---

**Sources:** OpenAI's Skydive launch coverage and GPT-6.1 Terra system card appendix (Dec 2026), OpenAI's CUA post and Operator system card (Jan 2025), OpenAI's Sky acquisition post (Oct 2025). Speed figures are OpenAI's own published comparisons.
