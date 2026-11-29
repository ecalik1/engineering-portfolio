# RouteFlow

## Project Overview

**A field-tested delivery operations platform that turns photographed or dispatcher-supplied addresses into optimized courier routes, while giving administrators controlled visibility over drivers, usage, and routing costs.**

## Problem & Solution

Small delivery teams often build routes manually from inconsistent address lists, cannot safely insert late orders, and have no practical way to balance route quality against paid mapping costs. RouteFlow combines an Android courier application, a scoped web administration panel, and a Supabase backend into one operational workflow.

## Key Features

1. OCR-derived address intake with normalization, fuzzy deduplication, geocoding states, and explicit failure handling.
2. Local route optimization using Haversine distances, nearest-neighbor construction, and 2-opt refinement, with an optional fixed return point.
3. Per-company switching between a free local routing tier and paid real-road Google Routes optimization.
4. Dispatcher map with on-demand courier location requests, address autocomplete, late-address insertion, and full pre-ordered route push.
5. Courier-side polling that consumes pending addresses or independently pushed routes without overwriting an already active route.
6. Multi-company authorization with email/device binding, quotas, expiry dates, scoped RLS policies, and rapid revocation of active access.
7. Route-session history, delivery progress snapshots, and per-service API usage telemetry for cost monitoring.

## Technical Architecture

```mermaid
flowchart LR
    Dispatcher[Dispatcher dashboard] --> Platform[RouteFlow platform]
    Driver[Mobile driver app] --> Platform
    Platform --> Auth[Authentication]
    Platform --> Operations[(Operational database)]
    Platform --> Realtime[Realtime coordination]
    Platform --> Optimizer[Route optimization engine]
    Optimizer --> Maps[Mapping and geocoding services]
    Operations --> Reporting[Delivery reporting]
```

Mobile execution and dispatcher control operate on the same delivery state. Route optimization and mapping are isolated from operational records so planning can evolve without coupling it to field workflows.

## Engineering Highlights

- **Hybrid optimization engine:** the app can construct routes locally with deterministic heuristics, then selectively request a real-road matrix only for companies assigned the paid routing tier.
- **Operationally safe dispatch model:** a late address can be appended to an active route, while a complete dispatcher route is stored and claimed as a separate session, preventing accidental disruption of work already in progress.
- **Server-enforced tenancy and licensing:** company scope, active authorization, expiry, quota, and device binding are checked in database functions rather than trusted to the clients.

## Technology Stack

Kotlin, Android, Room, Ktor, ML Kit/OCR-oriented address processing, Supabase/PostgreSQL, SQL RLS and RPC functions, TypeScript, Vite, Leaflet, Cloudflare Pages/Workers tooling, Google Routes API, Nominatim/OpenStreetMap.

## Project Status

**Previously Used Beta — Currently Suspended**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
