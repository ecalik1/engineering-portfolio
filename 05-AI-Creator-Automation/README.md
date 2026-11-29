# AI Creator Automation

## Project Overview

**A cost-controlled media production and publishing studio that coordinates multiple image/video providers, preserves character and scene continuity, applies technical and safety review, and schedules approved content across creator platforms.**

## Problem & Solution

Generative media production becomes expensive and unreliable when long videos require multiple provider calls, retries duplicate charges, visual continuity breaks between clips, and publishing/compliance are managed manually. This project models the workflow from brief through generation, review, approval, scheduling, and analytics.

## Key Features

1. Provider adapters for Xavira, Spicy Animate/Seedance, Api18, Fanvue, and Upload-Post, plus a fully local mock mode.
2. Long-video planning that splits duration into provider-sized scenes, processes scenes independently, and concatenates successful clips with FFmpeg.
3. Scene continuity through previous-generation IDs or extracted last frames, with separate identity references and composition references.
4. Budget estimates, monthly limits, provider-aware planning, approval-required states, recorded actual costs, and target replanning.
5. Idempotency keys, bounded polling, `Retry-After` handling, per-scene retry, and no automatic retry where duplicate publication could occur.
6. Technical QC with FFprobe/FFmpeg, black/freeze detection, resolution checks, similarity support, apparent-age review, nudity signals, and manual-review states.
7. Human-gated publishing with platform compliance, AI-content labeling, signed webhooks, scheduling, analytics snapshots, and encrypted Fanvue OAuth tokens.
8. Reference-video analysis that samples frames and audio characteristics, then converts reusable camera, lighting, setting, and pacing information into a production plan.

## Technical Architecture

```mermaid
flowchart LR
    Operator[Operator workspace] --> Web[Next.js application]
    Web --> Workflow[Media workflow orchestrator]
    Workflow --> Adapters[Provider adapters]
    Adapters --> Image[Image generation services]
    Adapters --> Video[Video generation services]
    Workflow --> Jobs[(Job metadata)]
    Adapters --> Webhooks[Async status callbacks]
    Webhooks --> Jobs
    Jobs --> Review[Review and delivery queue]
```

Provider-specific behavior is contained behind adapters while long-running media jobs are tracked asynchronously. This keeps the operator workflow stable when generation services differ in request and callback models.

## Engineering Highlights

- **Failure-isolated scene pipeline:** completed scenes are retained, only failed scenes retry, and continuity metadata passes from one scene to the next before final concatenation.
- **Billing-safe execution model:** deterministic idempotency keys, provider-reported costs, budget approval states, capped polling, and explicit no-retry cases reduce duplicate generation or publication charges.
- **Layered release gate:** generated assets pass technical QC, safety/age checks, platform compliance, and human approval before scheduled publishing is allowed.

## Technology Stack

TypeScript, Hono, React, Vite, SQLite (`node:sqlite`), FFmpeg/FFprobe, Xavira API, SpicyAPI/Seedance, Api18, Fanvue OAuth/API, Upload-Post API, TensorFlow.js/NSFWJS, Tailwind CSS, Recharts, Vitest.

## Project Status

**MVP Candidate**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
