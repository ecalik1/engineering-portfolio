# FloorPlan 3D

## Project Overview

**A browser-based geometry engine that converts imperfect architectural DXF drawings into navigable, furnished 3D interiors with editable materials and GPU path-traced presentation images.**

## Problem & Solution

Floor plans are often delivered as inconsistent CAD layers and linework rather than clean BIM models. Manual reconstruction for client visualization is slow. This tool infers architectural structure directly from DXF entities and produces an explorable scene without a modeling application.

## Key Features

1. DXF parsing for lines, polylines, arcs, text, nested blocks, transforms, layers, unit conversion, and legacy Turkish text encoding.
2. Heuristic wall-band detection, collinear segment joining, opening inference, and door/window separation from noisy CAD geometry.
3. Room extraction, localized room-type classification, area calculation, confidence scoring, and warnings for incomplete plans.
4. Height-sliced wall geometry with door/window openings, room-specific floors, ceilings, wall finishes, glazing, and continuous real-world UV scaling.
5. Procedural furniture placement by room type with doorway/window clearance, collision tests, fallback sizes, and generated furniture geometry.
6. First-person and model-view navigation with wall/furniture collision, sliding response, safe teleport targets, and room selection.
7. Material catalog with Poly Haven textures, normal/roughness maps, runtime room finish changes, lighting, shadows, and environment handling.
8. GPU path-traced photo mode with temporary emissive ceiling fill, room-sized area lighting, context-loss protection, progressive sampling, and black-frame prevention.

## Technical Architecture

```mermaid
flowchart LR
    DXF[DXF floor plan] --> Parser[Geometry parser]
    Parser --> Normalize[Geometry normalization]
    Normalize --> Scene[Scene model]
    Catalog[Object catalog] --> Scene
    Scene --> Stream[WebSocket state channel]
    Stream --> Viewer[Three.js viewer]
    Viewer --> Interaction[Interactive layout editing]
```

The geometry pipeline converts CAD-oriented input into a browser-friendly scene model. Rendering and interaction remain in Three.js while normalized geometry and object state are produced outside the renderer.

## Engineering Highlights

- **CAD-to-semantics reconstruction:** raw DXF primitives are rasterized/interpreted into walls, openings, rooms, and confidence-ranked architectural data without requiring BIM metadata.
- **Constraint-aware procedural furnishing:** furniture is selected and positioned according to room semantics, usable wall edges, clearances, doors, windows, and previously placed objects.
- **Dual rendering strategy:** responsive raster navigation and a separate path-traced photo mode share the same generated scene while applying photography-specific lighting and material corrections.

## Technology Stack

TypeScript, Three.js, three-gpu-pathtracer, three-mesh-bvh, dxf-parser, polygon-clipping, Vite, Vitest, WebGL, GLTF assets, Poly Haven textures.

## Project Status

**Advanced Prototype**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
