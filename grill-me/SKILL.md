---
name: grill-me
description: >-
  Interviews the user relentlessly and systematically about every aspect of a
  plan, design, or complex task until a shared understanding is reached. Walks
  down each branch of the decision tree one question at a time, resolving
  dependencies between choices with a recommended answer for each. Use when
  clarifying requirements, stress-testing a plan, resolving architectural or
  writing design trade-offs before execution, or when the user asks to be
  interviewed/grilled about their design.
---

# Grill Me — Structured Design Interview

> Note: Packaged as a portable standalone skill based on the Antigravity built-in `/grill-me` workflow so it can be reused across workspaces or agent environments without a native `/grill-me` slash command.

## Overview

Conduct a focused, dependency-ordered interview to resolve every open design decision before execution begins. Do not rush to implement while critical assumptions, trade-offs, or scope boundaries remain ambiguous.

## Core Rules

1. **Explore First, Ask Only What Cannot Be Inferred**
   - If a question can be answered by reading the workspace, documents, data files, or codebase, inspect them first instead of asking the user.
   - Surface concrete findings from the codebase/manuscript when framing each question so the user makes informed decisions.
2. **One Decision Branch at a Time**
   - Walk down the decision tree systematically, resolving upstream dependencies before downstream details.
   - **Ask one question at a time** (avoid dumping a wall of 6–10 disconnected questions in a single turn).
3. **Always Provide a Recommended Answer**
   - For every question, propose a clear `(Recommended)` default option along with 1–2 realistic alternatives, briefly stating the key trade-off or risk behind each choice.
4. **Use Structured Choice UI When Available**
   - When the host agent supports an interactive multiple-choice question tool (e.g., `ask_question`), use it to present each question cleanly with options.
   - If no structured question tool is available, present a concise numbered multiple-choice prompt in plain text and wait for the user's answer.
5. **Stop When Consensus Is Reached**
   - Do not ask filler questions just to prolong the interview.
   - Once all critical branches and dependencies are settled, summarize the locked-in decisions concisely and confirm readiness before starting execution (or hand off to planning/implementation).

## Typical Interview Flow

1. **Context Scan**: Inspect relevant files/requirements and identify the actual decision tree (core objective → scope/constraints → key trade-offs → execution cadence).
2. **Iterative Q&A (Q1, Q2, …)**:
   - State the concrete diagnosis or dependency briefly.
   - Ask one focused question with a `(Recommended)` option and alternatives.
   - Adapt subsequent questions based on the user's prior answer (prune irrelevant branches immediately).
3. **Decision Summary**: List all confirmed decisions cleanly in one short checklist and proceed to the agreed next step.
