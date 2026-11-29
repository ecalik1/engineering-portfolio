# Marketplace Platform

## Project Overview

**A full-stack European classifieds marketplace with category-specific listing data, review workflows, private buyer–seller messaging, and granular administration permissions.**

## Problem & Solution

Generic listing forms cannot represent vehicles, property, jobs, and other categories cleanly, while unmoderated publication creates trust and compliance problems. This platform provides structured category attributes, controlled publication, user ownership, and operational admin tools in one application.

## Key Features

1. Registration/login with bcrypt passwords, signed HTTP-only session cookies, account status checks, and server-side session validation.
2. Hierarchical categories with category-specific JSON attribute schemas and validated dynamic listing forms.
3. Multi-image listing creation/editing, ownership checks, location fields, country enablement, draft/review/published/rejected/expired/removed states, and featured listings.
4. Admin moderation with approve/reject reasons and automatic re-review after seller edits.
5. Buyer–seller threads unique per listing/participant pair, replies, read timestamps, unread counts, and participant-only access.
6. Master-admin/admin/user roles with granular permissions for listings, categories, users, and administrator management.
7. User suspension, country activation, category administration, and auditable admin actions.
8. Server-rendered category/home pages with expiry filters, featured/latest sections, placeholders, and owner listing management.

## Technical Architecture

```mermaid
flowchart LR
    Buyer[Buyer experience] --> App[Marketplace application]
    Seller[Seller workspace] --> App
    Moderator[Moderation workspace] --> App
    App --> Auth[Authentication and roles]
    App --> Listings[(Listings database)]
    App --> Storage[Media storage]
    App --> Moderation[Moderation workflow]
    Moderation --> Listings
    Listings --> Search[Search and discovery]
```

Buyer, seller, and moderator journeys share one listing domain while role checks, media handling, and moderation remain explicit. Publication state is controlled by workflow rather than direct listing visibility.

## Engineering Highlights

- **Fresh authorization on every admin request:** permissions are read from the database rather than trusted solely from stale session role claims, so revoked access takes effect promptly.
- **Schema-driven listing diversity:** category attribute definitions produce structured JSON data without forcing every vertical into one rigid table layout.
- **Moderation-preserving edit flow:** edits are ownership-checked, removed listings cannot be changed, and modified listings return to `PENDING_REVIEW` with prior rejection state cleared.

## Technology Stack

Next.js 16, React 19, TypeScript, PostgreSQL, Prisma, Zod, JOSE, bcrypt, Tailwind CSS, server actions/API routes.

## Project Status

**MVP Candidate**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
