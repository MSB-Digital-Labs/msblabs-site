# # MSB Digital Labs & Consulting — Landing Page Copy

## 1. Hero Section

**Value Proposition (1 sentence):**
We

_Started 2026-06-01 09:03 UTC_

---

## User

Act as an elite, minimal B2B copywriter for deep-tech companies. I am building a landing page for my boutique firm, "MSB Digital Labs & Consulting". We architect low-latency AI systems, multi-agent orchestration platforms, and enterprise Knowledge Graphs. 

The goal is absolute technical authority. Strict anti-slop rules:
- BAN these words/phrases: "Revolutionize", "Delve", "In today's digital landscape", "Empower", "Synergy", "Next-gen", "Cutting-edge".
- Speak in direct, plain English about complex tech. Understate rather than overstate.
- The target audience is CTOs, technical founders, and enterprise heads who instantly spot fluff.

Generate the copy structure for the following sections:
1. Hero Section: A 1-sentence sharp value proposition and a 1-sentence sub-headline.
2. Core Capabilities: 3 distinct pillars focusing on:
   - Agentic AI & Orchestration (Production MLOps, low-latency APIs).
   - Knowledge Graphs & Data Intelligence (Structured ingestion pipelines).
   - Systems Architecture (Cost-optimized LLM routing, high-throughput engines).
3. The Sandbox / Proof of Work: Introduction copy for a section where we will show videos and links of real, shipped systems (e.g., automated document intelligence tools, voice AI assistants, compliance engines). Keep it focused on "proof over promises."
4. Contact/Engagement: A hyper-minimal call to action for high-value consulting.

## Assistant

_[tool: questions_v2]_

Here's the copy. I've written it to read like it was set by someone who ships systems, not someone selling them — short declaratives, no hedging, every claim load-bearing.

---

## 1. Hero

**Value proposition**
We build the AI systems that survive production — long after the demo is over.

**Sub-headline**
Multi-agent orchestration, enterprise knowledge graphs, and low-latency inference, architected to run under real load.

*(Alt value-prop, if you want it flatter still: "We architect AI systems that hold up after the pilot ends.")*

---

## 2. Core Capabilities

**Agentic AI & Orchestration**
Multi-agent systems with the operational scaffolding most never get: versioned MLOps pipelines, end-to-end observability, and inference APIs that answer in milliseconds, not seconds. Agents you can put on a critical path.

**Knowledge Graphs & Data Intelligence**
Structured ingestion that turns scattered documents and databases into a graph you can actually query. Entities resolved, relationships explicit, provenance intact — so retrieval is grounded in fact, not approximation.

**Systems Architecture**
Cost-optimized LLM routing and high-throughput serving engines. We pick the smallest model that clears the bar, route accordingly, and engineer the runtime so unit economics hold as volume grows.

---

## 3. The Sandbox — Proof of Work

**Section intro**
Proof over promises. Below are systems we've shipped and run — automated document intelligence, voice AI assistants, compliance engines — not slideware. Watch them work, then read how they were built.

*(Alt, one line: "Everything here is in production or has been. Watch it run.")*

---

## 4. Contact / Engagement

**Heading**
Have a hard problem?

**Body (one line)**
We take a small number of engagements at a time. Tell us what's breaking.

**CTA button**
Start a conversation

---

That's the copy. I'd like to build this into the actual landing page next — but a few decisions shape the design heavily, so let me get them from you first.

## User

Questions timed out; go with defaults

## Assistant

_[tool: list_files]_

Got it — proceeding with strong defaults. Let me first explore the design system (binding for visual style), then build.

_[tool: list_files]_

_[tool: read_file]_

_[tool: read_file]_

_[tool: update_todos]_

_[tool: copy_files]_

_[tool: copy_starter_component]_

This is a perfect match — the Alfred system is **dark-only, Manrope + JetBrains Mono, single teal accent (#1CC8A0), dense and data-first, with an explicit "no fluff, no hype, like a senior engineer" voice.** That's exactly the deep-tech authority MSB wants. I'll build on it directly.

My system:
- **Surface:** near-black `#0F1112`, layered surfaces, hairline borders — contrast does the work, minimal shadow
- **Type:** Manrope for display/body, JetBrains Mono for eyebrows, data, and section indices (the "terminal-adjacent" texture)
- **Accent:** the teal `#1CC8A0`, used sparingly as a signal color
- **Device:** a live-telemetry motif (p50/p99 latency, throughput) that *proves* "low-latency" rather than decorating
- **Motion:** restrained scroll reveals + hover states

Let me set up and copy what I need.

_[tool: write_file]_

Design system absorbed. Now building the page. I'll write it at project root (required for the image-slot persistence) as a single, carefully-structured file.

_[tool: update_todos]_

_[tool: done]_

_[tool: update_todos]_

_[tool: fork_verifier_agent]_

Built and live. Both the copy and the page are done.

**The page** — a dark, deep-tech landing built directly on your design system (Manrope + JetBrains Mono, the teal signal accent, hairline-border surfaces). It leads with the value prop set against a **live telemetry panel** — p50/p99 latency and throughput tick subtly — so the hero *demonstrates* "low-latency" instead of asserting it. Then the three capability pillars, the Sandbox as a clean case-study list, and a one-line contact CTA. Restrained scroll reveals, no gradient slop, no banned words.

A few things to know:
- **Sandbox posters are drop targets** — drag a screenshot or video poster frame onto any of the three slots and it sticks. The "Watch / Read" links and `build@msblabs.io` are placeholders pointing nowhere yet.
- The wordmark is a simple type lockup with an "M" mark I drew — swap in a real logo whenever you have one.

Worth deciding next: real demo assets + links for the Sandbox, the actual contact email, and whether you want a short "How we work" / process strip between Capabilities and Sandbox. Happy to wire any of those in, or explore an alternate hero direction (e.g. an animated knowledge-graph motif instead of telemetry).

## User

Verifier agent check completed

## Assistant

_[tool: str_replace_edit]_

Good catch — the reveal elements never un-hide because the observer isn't firing in the preview. Let me add a robust fallback and a no-JS guard.

_[tool: str_replace_edit]_

Let me wire up the no-JS guard properly so the `.no-js` rule actually applies when scripts are off.

_[tool: done]_

_[tool: fork_verifier_agent]_

Fixed — the reveal animations now have a guaranteed fallback (and a no-JS guard), so content always paints whether or not the scroll observer fires. The page is live in your tab.

Everything from before still stands: the Sandbox posters are drop targets, and the email/links are placeholders. Let me know if you want the "How we work" strip, real assets wired in, or an alternate hero direction.

