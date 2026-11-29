# LYDIA

## Project Overview

**A voice-first, animated desktop interface that runs Claude Code as an agent runtime, exposes local and remote MCP tools under explicit safety policies, and bridges browser, Telegram, files, and speech into persistent conversations.**

## Problem & Solution

Powerful coding agents and MCP tools are usually trapped behind terminal-oriented interfaces. LYDIA provides a conversational visual layer while preserving access to local tools and adding safeguards for actions that are unsafe to authorize through voice alone.

## Key Features

1. Claude Agent SDK bridge with persistent WebSocket sessions and Claude Code authentication/config reuse.
2. Dynamic discovery of MCP servers from Claude Code configuration, including local stdio tools unavailable to a browser-only client.
3. Tool permission policy that separates read/generative operations from write, payment, publishing, deployment, and device-control actions.
4. Direct bridge to the Claude Chrome extension through native messaging pipes/sockets, with stale-connection recovery and serialized tool calls.
5. Continuous voice state machine with wake/guard modes, tool fillers, interruption handling, speech-state animation, and browser/ElevenLabs/Kokoro voice choices.
6. Telegram long-poll channel with allowed-chat filtering, voice-note transcription, file intake, persistent conversations, and outbound message/file tools.
7. A React/Three.js animated interface that exposes listening, thinking, tooling, and speaking states rather than hiding agent progress.

## Technical Architecture

```mermaid
flowchart LR
    User[Voice or text input] --> Renderer[Electron renderer]
    Renderer --> IPC[Typed IPC boundary]
    IPC --> Main[Electron main process]
    Main --> Orchestrator[Agent orchestration]
    Orchestrator --> Models[LLM providers]
    Orchestrator --> MCP[MCP tools]
    Orchestrator --> Local[Local desktop tools]
    Main --> Voice[Speech pipeline]
    Voice --> Renderer
```

A typed IPC boundary separates the desktop interface from privileged execution. The orchestration layer selects model, MCP, voice, and local-tool capabilities without exposing them directly to the renderer.

## Engineering Highlights

- **Policy-aware MCP orchestration:** permissions are derived from server/tool identity with allowlists, verb-based vetoes, and narrowly scoped exceptions instead of granting every configured tool equal authority.
- **Private browser bridge integration:** the project speaks the Chrome extension's native-host protocol locally, queues requests, normalizes MCP image results, and reconnects after browser restarts.
- **Multichannel conversation continuity:** browser voice and Telegram messages feed the same agent-oriented conversation model while maintaining per-channel session state and access controls.

## Technology Stack

TypeScript, React, Vite, Three.js/React Three Fiber, Zustand, WebSocket, Anthropic Claude Agent SDK, Anthropic SDK, MCP, Chrome Native Messaging bridge, Telegram Bot API, ElevenLabs speech-to-text/TTS, Kokoro local TTS, Picovoice Porcupine, MediaPipe, Zod.

## Project Status

**Advanced Prototype**

---

This repository contains portfolio documentation only. Source code, credentials, operational data, and private infrastructure details are intentionally excluded.
