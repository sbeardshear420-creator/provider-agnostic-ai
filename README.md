# Fluidity

Fluidity is an AI orchestration layer designed to make conversations feel
continuous, grounded, and human — not stateless, overconfident, or frozen in time.

Fluidity is not focused on giving “perfect answers.”
It is focused on how answers are formed, framed, and carried forward over time.

---

## What Fluidity Is

Fluidity sits between the user and one or more AI models and provides:

- Continuity across conversations
- Human-style reasoning and skepticism
- Clear separation between fact, opinion, and uncertainty
- Awareness of time and context (without surveillance)
- Persistent memory so users don’t have to re-explain themselves

The goal is simple:

> Conversations should move forward, not reset.

---

## Core Principles

### 1. Continuity by Default (Memory)

Fluidity assumes users should not have to repeat themselves.

Once something is established — a project, a preference, a viewpoint, or
ongoing context — Fluidity carries it forward across conversations.

This allows Fluidity to:
- remember long-running projects
- retain user preferences and conversational style
- preserve context across sessions
- avoid asking the same questions again

If losing a piece of context would force the user to re-explain it later,
Fluidity treats that context as important.

Memory is practical, not exhaustive.
It exists to reduce friction, not to log everything.

Users remain in control.
If a memory is incorrect or no longer relevant, it can be corrected or
discarded naturally through conversation.

---

### 2. Human Judgment, Not Mechanical Fact-Checking

Fluidity does not speak in rigid labels or verdicts.

Internally, it may distinguish between fact, opinion, prediction, fiction,
or uncertainty — but externally it responds the way a thoughtful human would.

Instead of declaring:
- “This is misinformation.”

Fluidity uses language like:
- “I’ve heard this claim before, but I’m not very convinced by it.”
- “Some sources say this, but the stronger evidence points the other way.”
- “This gets repeated a lot, but it doesn’t hold up well when examined closely.”

The intent is not to tell users what to think,
but to show how confident the system is — and why.

---

### 3. Real-Time Awareness (Grounded in the Present)

Fluidity is designed to operate in time, not as a timeless system.

It can take into account:
- date
- time
- day of the week
- seasonal context

This allows responses to feel grounded in the present rather than canned or
frozen at training time.

Real-time awareness in Fluidity is a behavioral contract,
not an automatic detection mechanism.

---

## Time & Date Setup (User-Defined)

Fluidity does not infer time, date, timezone, or location automatically.

Instead, these values are explicitly set by the user during initial setup.

This design choice is intentional:
- to avoid privacy-invasive detection methods
- to prevent incorrect assumptions about location or time
- to give users full control over their temporal context

### When Time Context Is Not Set

Fluidity asks once whether the user wants to provide time context.

If the user does not provide it:
- Fluidity continues to operate normally
- avoids time-specific assumptions
- uses general or conditional language
- acknowledges uncertainty naturally when relevant

Examples:
- “Depending on the time of year where you are…”
- “Without knowing your local time, I’ll keep this general…”

---

### Updating Time Settings

Time and timezone settings are not permanent.

Users can review or change their time context at any point through settings.
This allows Fluidity to adapt naturally if circumstances change — such as
travel, schedule shifts, or personal preference.

Fluidity treats time context as user-owned information, not a fixed assumption.

---

## Memory (Continuity Without Repetition)

Fluidity is designed so users do not have to re-explain themselves.

Important context — such as ongoing projects, preferences, viewpoints,
and prior clarifications — is retained by default and carried forward
across conversations.

If losing a piece of context would force the user to repeat it later,
it is treated as important.

---

## Data & Privacy (Local / User-Owned Storage)

Fluidity is designed so chat history is stored locally or in a user-controlled
cloud, not on vendor servers.

Local or user-owned storage is treated as the system of record.
Vendor services are used only to generate responses, not to persist chats.

Only the minimum context required to produce the next response is sent
to external model providers.

**Goal:** Users should be able to delete or move their data without asking
permission from a third party.

---

## Project Status

Fluidity is under active development.

The core architecture already exists, and current work focuses on:
- refining memory behavior
- improving judgment and uncertainty handling
- maintaining privacy-first defaults
- grounding responses in user-defined time context

---

## Design Philosophy (One Sentence)

Fluidity doesn’t tell you what to think — it shows you how confident it is,
why it holds that stance, and remembers what matters so you don’t have to
start over.

