# Salon Business Suite

## Project Overview

**A live multilingual salon platform that combines a conversion-focused booking website, a realtime owner PWA, configurable brand sites, push notifications, and disposable hands-on product demos.**

## Problem & Solution

Independent salons often stitch together a generic website, manual appointment book, messaging, and expensive SaaS subscriptions. This product provides one lightweight system for online booking, daily operations, team schedules, business visibility, and salon-specific presentation.

## Key Features

1. Customer booking flow with service/staff selection, timezone-aware availability, cancellation tokens, idempotent creation, and database-level overlap prevention.
2. Owner PWA with realtime booking updates, polling fallback, offline cache, sound alerts, push subscriptions, and service-worker installation.
3. Today and week operations views with staff lanes, current/next appointment, occupancy, free-slot suggestions, status changes, revenue indicators, and no-show/completion tracking.
4. Team operations for staff activation, service assignment, prices, descriptions, working hours, leave periods, contact details, and utilization calculations.
5. Live site editor with eight visual looks, palettes, logo/accent, hero photo/video, gallery, multilingual copy, reviews, before/after pairs, and same-origin iframe preview.
6. Multi-tenant Supabase design with RLS, tenant-integrity constraints, scoped member access, Storage policies, and SQL RPCs for availability and booking.
7. Anonymous trial flow that clones a permanent demo into a private 24-hour editable salon, followed by hourly cleanup of expired database and Storage data.
8. Multilingual FR/NL/EN/TR presentation, multiple seeded salon concepts, QR-assisted sales demos, social/promo media, and dynamic metadata support.

## Technical Architecture

```mermaid
flowchart LR
    Visitor[Public website] --> Booking[Booking experience]
    Staff[Staff workspace] --> App[React application]
    Admin[Admin workspace] --> App
    Booking --> App
    App --> Auth[Supabase Auth]
    App --> Data[(PostgreSQL)]
    App --> Realtime[Realtime updates]
    App --> Functions[Database functions]
    Deploy[Netlify deployment] --> App
```

The public website, booking flow, and role-specific operations share one application layer while authentication, transactional data, realtime updates, and database functions remain centralized in Supabase.

## Engineering Highlights

- **Database-enforced scheduling correctness:** generated slots account for staff skills, working hours, time off, lead time, booking overlap, and tenant consistency; idempotency and exclusion constraints handle races.
- **Realtime with resilient fallback:** Supabase Realtime events merge with periodic snapshots using touched-record tracking, while offline cache keeps the panel readable and duplicate announcements are suppressed.
- **Self-expiring product demo infrastructure:** anonymous users receive a deep-cloned, editable tenant with copied staff, services, schedules, and site content; protected cleanup functions remove expired copies automatically.

## Technology Stack

Vanilla JavaScript modules, HTML/CSS, PWA/Service Worker, Supabase/PostgreSQL, PL/pgSQL, Row Level Security, Supabase Realtime, Storage, Edge Functions, Web Push/VAPID, Netlify Edge Functions, QR generation, Puppeteer-based capture tooling.

## Project Status

**Live Beta**

## Screenshots & Demo

[Open the live demo](https://maison-lumiere-demo-3jks.netlify.app/demo/)

The demo uses seeded presentation data and is the only live project linked from this repository.

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
