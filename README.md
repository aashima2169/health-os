### What is Flarewise?

Flarewise is a personal health intelligence platform designed for people living with chronic conditions. It brings together daily lifestyle data, symptoms, blood reports, photos, medications, supplements, periods, and other health events into one timeline, helping users uncover meaningful patterns that are difficult to identify in isolation.

The platform does not aim to diagnose or cure disease. Instead, it helps users and their healthcare providers make better-informed decisions by organizing health data, identifying correlations, tracking adherence to care plans, and generating transparent AI-powered insights based on longitudinal evidence.

### Why are we building it?

People with chronic conditions generate years of fragmented health data — blood reports, symptom diaries, medications, food logs, photos, and consultations — but very little of it is connected.

Flarewise exists to transform this scattered information into a structured, explainable timeline that helps answer questions like:

- What keeps happening?
- What may be triggering my symptoms?
- Which interventions actually helped?
- What should I discuss with my doctor next?

The goal is to improve long-term disease management through evidence, not guesswork.

### **Core Modules**

- Daily Check-in (diet , sleep , exercise , mental state etc)
- Blood Report Extraction & Trend Analysis
- Health Events & Flare Tracking
- Weekly Photo Timeline
- Period Tracking
- **Insights** — the multi-agent specialist board; analyzes logged data and produces cross-specialty synthesis
- **Signals** — the hypothesis engine; correlates flare occurrences against the full data picture to surface ranked, personalized triggers

## The core pivot: one generalist agent → a board of specialists

**Initial architecture:** A single "Health Intelligence Agent" ingested everything at once — blood markers, meals, sleep, mental state, exercise, cycle data — and tried to reason across all of it in one prompt.

**Problems this caused:**

- Reasoning was shallow across every domain at once rather than deep in any one. A prompt trying to be a physician, psychologist, and nutritionist simultaneously produced generic, hedge-everything output.
- No clear separation of concerns meant a bug in how one data type was handled (e.g., exercise logs) was hard to isolate — it was buried inside one monolithic prompt trying to do six jobs.
- The output didn't reflect how real multidisciplinary care actually works: a physician, a dermatologist, and a psychologist don't merge into one voice — they each form an independent opinion, then a case conference synthesizes across them.

**The redesign:** Replaced the single agent with **six independent specialist agents** (Physician, Dermatologist, Psychologist, Gut Microbiome Doctor, Nutritionist, TCM Practitioner), each scoped to only the data relevant to their domain, run in parallel. A seventh **consolidator agent** then reads all six independent outputs — without them having seen each other's reasoning — and produces the cross-specialty synthesis: where specialists' reads reinforced each other, where they diverged, and what patterns only became visible by looking across all six at once

## Infrastructure & reliability issues (event-driven regeneration + serverless)

**Problem:** Initially, agents were invoked live on every page load — slow, redundant, and quickly ran into free-tier Gemini rate limits when six specialist calls fired in parallel.

**Fix — event-driven architecture:** Regeneration is now triggered by actual data changes (a new blood report, a new check-in), not by page visits. The Insights page reads a persisted result from the database; if nothing's cached yet, generation kicks off in the background and the page polls until it's ready.

**Partial failure handling.** With 6 parallel specialist calls, treating the board as all-or-nothing meant one transient API failure forced re-running all six — wasteful and slow.

Fix - Each specialist's result is persisted to the database the instant it completes — success or failure — independently. On retry, only specialists that didn't succeed get re-run; the rest are read from cache.

**Progressive UI rendering.** Users saw a blank/loading screen until the *entire* board plus consolidator finished, even though individual specialists often finished much earlier.

Fix - Restructured the frontend polling logic so specialist results render into the UI as soon as each one completes, independent of whether the consolidator has started.

**Output consistency across six different "personas."** Early on, each specialist had bespoke, prose-heavy output shapes — nested objects, unbounded question counts, inconsistent formatting — producing unreadable, hard-to-scan results.

Fix - Designed and enforced one shared output envelope (`summary`, `data_reviewed`, `key_findings`, `action_items`, `questions`, `confidence`) applied identically across every specialist, so the user learns one format instead of six.

## Current status

**Insights** (the specialist board — all six agents + consolidator) is built and functional, running on 15–20 days of self-logged personal data. **Signals** (the hypothesis engine) — which correlates flare occurrences against the full data picture to surface personalized, non-obvious triggers (e.g., an environmental factor like humidity rather than diet) — is in active development, targeted for completion imminently.
