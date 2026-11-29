# Talk App

## Project Overview

**A two-device, browser-based conversation room that translates live speech in both directions with low-latency audio transport, speech gating, subtitles, and transparent latency and cost feedback.**

## Problem & Solution

Conventional translation tools interrupt natural conversation and often require users to pass one device back and forth. Talk App creates a room that two people can join by link or QR code, sends raw speech peer-to-peer, and translates each side into the listener's language.

## Key Features

1. Room creation and QR/link joining with WebSocket signaling and WebRTC peer audio.
2. Two translation backends: Gemini Live Translate over bidirectional WebSocket and OpenAI Realtime translation over WebRTC.
3. Browser AudioWorklet capture/playback with 16 kHz uplink PCM and buffered 24 kHz translated audio playback.
4. Hybrid noise gate combining an adaptive level threshold with Silero VAD v5 executed through ONNX Runtime.
5. Persistent audio queue with bounded WebSocket backpressure, preserving speech during temporary network stalls while dropping stale silence first.
6. Browser-local WebRTC playback loop that lets phone echo cancellation recognize translated output, with direct Web Audio fallback.
7. Live subtitles, audio meters, translation latency measurement, elapsed-time/cost estimate, multilingual UI, microphone control, and Wake Lock/PWA support.

## Technical Architecture

```mermaid
flowchart LR
    Host[Host browser] <-->|WebRTC audio| Guest[Guest browser]
    Host --> Signal[WebSocket signaling]
    Guest --> Signal
    Host --> Audio[AudioWorklet and VAD]
    Guest --> Audio
    Audio --> STT[Speech-to-text]
    STT --> Translate[Translation pipeline]
    Translate --> TTS[Text-to-speech]
    TTS --> Host
    TTS --> Guest
```

Peer audio, room signaling, and AI speech processing are separated into distinct paths. AudioWorklet and voice activity detection reduce unnecessary processing before transcription and translation.

## Engineering Highlights

- **Dual realtime translation architecture:** a common UI can switch between Gemini's constrained live token/WebSocket protocol and OpenAI's ephemeral Realtime WebRTC sessions.
- **Speech-preserving network recovery:** captured PCM is queued across short outages, inflight audio is bounded, and silence can be discarded before speech to avoid losing meaningful content.
- **Client-side acoustic control:** resampling, Silero VAD, adaptive gating, ducking/mixing, echo-cancellation-aware playback, and fallback paths are implemented in the browser rather than delegated to a media server.

## Technology Stack

JavaScript, Node.js, Express, WebSocket, WebRTC, Web Audio API, AudioWorklet, Gemini Live API, OpenAI Realtime API, Silero VAD, ONNX Runtime Web, QR generation, PWA APIs, Cloudflare quick tunnels.

## Project Status

**Advanced Prototype — Real-device Tested**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
