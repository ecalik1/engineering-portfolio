# VideoStock

## Project Overview

**A local-first inventory capture system that converts product videos or guided phone photos into barcode, price, quantity, and exception records using CPU vision, confidence rules, and human review.**

## Problem & Solution

Retail inventory counting is slow when each physical item must be entered manually and price labels are inconsistent or hard to read. VideoStock lets an operator film products or use a guided phone workflow, then automatically extracts evidence while routing uncertain or contradictory results to review rather than inventing data.

## Key Features

1. Video frame sampling with OpenCV primary decoding and FFmpeg fallback, bounded resolution, temporal buckets, and sharpness-based OCR frame selection.
2. Multi-scale barcode recognition with ZXing/OpenCV variants, UPC/EAN normalization, checksum validation, and OCR-assisted digit recovery.
3. Local RapidOCR/ONNX price reading with price-tag heuristics, unit-price rejection, confidence scoring, and multi-frame voting.
4. Inventory rules that treat each recording as one physical item, preserve the first verified product price, count duplicates safely, and create explicit price-mismatch cases.
5. Guided mobile workflow for barcode then price capture, server-side fallback recognition, camera selection, audio/haptic feedback, and QR-protected access.
6. Offline backup camera that stores captures in IndexedDB and flushes them in order when the computer is reachable.
7. FastAPI operations panel with background processing, progress, stop/reanalyse controls, manual review, mismatch resolution, and CSV exports.
8. AI-assisted review preparation that crops only uncertain barcode/price regions into compact contact sheets, caches reviewed items, and applies structured answers after human verification.

## Technical Architecture

```mermaid
flowchart LR
    Camera[Camera or video input] --> Frames[Frame extraction]
    Frames --> Vision[OCR and plate recognition]
    Vision --> Match[Inventory matching engine]
    Match --> Inventory[(Inventory records)]
    Match --> Exceptions[Exception queue]
    Exceptions --> Review[Human review dashboard]
    Inventory --> Reporting[Operational reporting]
```

Video evidence is converted into structured recognition events, then matched against inventory records. Uncertain or conflicting results are routed to a review queue instead of being treated as final automatically.

## Engineering Highlights

- **Evidence-first confidence pipeline:** barcode and price candidates are aggregated across frames, low-confidence or contradictory cases enter review, and missing evidence never becomes a fabricated barcode.
- **Efficient local vision:** only sampled, resized, high-value frames reach OCR; barcode readers use progressively more expensive variants only when needed.
- **Resilient field capture:** the phone UI can fall back from browser barcode support to server vision, while a separate IndexedDB queue preserves photos through network loss.

## Technology Stack

Python, FastAPI, SQLite, OpenCV, FFmpeg, NumPy, RapidOCR/ONNX Runtime, ZXing-C++, Pillow, Jinja2, browser camera APIs, IndexedDB, QR codes, CSV.

## Project Status

**Advanced Operational Prototype**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
