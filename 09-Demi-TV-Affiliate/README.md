# Demi TV Affiliate

## Project Overview

**A lightweight affiliate operations dashboard that consolidates product links, manual revenue records, CSV imports, and automated YouTube Analytics income synchronization in one account-scoped workspace.**

## Problem & Solution

Affiliate operators often track links and earnings across unrelated platforms and spreadsheets. This panel centralizes searchable product links, connection status, periodic earnings, and channel-level reporting without requiring every platform to provide an API.

## Key Features

1. User registration/login with bcrypt password hashing and signed cookie sessions.
2. Platform connector model supporting both API-backed and manual affiliate accounts.
3. Searchable/filterable product-link catalog with original and affiliate URLs grouped by platform.
4. Manual earnings entry and constrained in-memory CSV import with per-user data ownership.
5. YouTube OAuth flow with encrypted refresh-token storage and read-only Analytics scopes.
6. Daily YouTube revenue synchronization into normalized earnings records.
7. Dashboard totals, platform breakdown, connection count, recent links, and chart-ready summaries.

## Technical Architecture

```mermaid
flowchart LR
    Sources[Affiliate data sources] --> Ingest[Data ingestion]
    Ingest --> Normalize[Normalization and validation]
    Normalize --> Ledger[(Affiliate ledger)]
    Ledger --> Rules[Revenue calculation rules]
    Rules --> Dashboard[Operations dashboard]
    Dashboard --> Admin[Administrative workflows]
    Rules --> Reports[Revenue reports]
```

External affiliate records are normalized before they reach the internal ledger. Revenue calculations and administrative actions operate on structured records rather than provider-specific payloads.

## Engineering Highlights

- **Hybrid integration model:** platforms without stable APIs remain useful through manual credentials/reports and CSV import, while YouTube uses a dedicated OAuth connector.
- **Credential protection:** platform credentials and OAuth refresh tokens are encrypted before SQLite storage; session-gated routes scope every query to the active user.
- **Normalized earnings pipeline:** API and manual/CSV records share one model, enabling a single dashboard regardless of source.

## Technology Stack

Node.js, Express, SQLite (`node:sqlite`), Google APIs/YouTube Analytics, OAuth 2.0, AES-GCM-style authenticated encryption utilities, bcrypt, cookie-session, node-cron, Multer, vanilla HTML/CSS/JavaScript.

## Project Status

**Advanced Prototype**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
