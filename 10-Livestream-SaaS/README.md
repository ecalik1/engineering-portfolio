# Livestream SaaS

## Project Overview

**A security-focused multi-tenant foundation for interactive livestream products, with tenant-isolated authentication, typed event contracts, scalable realtime delivery, and workload-separated command queues.**

## Problem & Solution

Interactive livestream systems must ingest platform events, isolate creators, coordinate overlays and automation, and scale realtime traffic without allowing one tenant to access another tenant's data. This project establishes that backend foundation before platform-specific product features are added.

## Key Features

1. Tenant signup/login with Argon2 passwords, JWT access/refresh flow, role model, and TOTP two-factor enrollment.
2. PostgreSQL row-level security driven by transaction-scoped tenant and platform-admin session variables.
3. Socket.IO realtime gateway with JWT handshake validation, tenant-namespaced rooms, and Redis pub/sub adapter.
4. Typed canonical schemas for gifts, likes, follows, subscriptions, comments, viewers, goals, and action commands.
5. BullMQ worker topology with separate queues for animation, TTS, OBS, webhooks, and game events so slow workloads do not block each other.
6. Monorepo boundaries for API, web console, overlay, gateway, worker, schemas, event contracts, adapters, SDK, UI kit, and AI-provider abstraction.

## Technical Architecture

```mermaid
flowchart LR
    Creator[Creator client] --> Web[Next.js application]
    Viewer[Viewer client] --> Web
    Web --> Tenant[Tenant context]
    Web --> Realtime[Socket.IO signaling]
    Realtime --> Rooms[Realtime room state]
    Rooms --> Media[WebRTC media interfaces]
    Tenant --> Providers[Provider interfaces and stubs]
    Tenant --> Data[(Platform state)]
```

The implemented foundation separates tenant context, signaling, room state, and media-provider interfaces. Provider integrations remain interfaces or stubs where the underlying service is not yet implemented.

## Engineering Highlights

- **Defense-in-depth tenant isolation:** every scoped database operation runs inside a transaction that sets RLS context; application filters are not the only boundary.
- **Horizontal realtime design:** authenticated sockets join tenant rooms and Redis coordinates Socket.IO instances, allowing the gateway to scale independently.
- **Workload-separated contracts:** validated events and command schemas decouple ingestion from animation, speech, OBS, webhook, and game processors.

## Technology Stack

TypeScript monorepo, NestJS, Next.js, PostgreSQL, Drizzle ORM, Row Level Security, JWT, Passport, Argon2, TOTP, Socket.IO, Redis, BullMQ, Zod, React, Vite, Turbo/pnpm.

## Project Status

**Early Infrastructure Prototype**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
