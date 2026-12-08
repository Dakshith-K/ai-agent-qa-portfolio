# Case Study 03: DOT - Voice Assistant Architecture & Telemetry QA Audit

**Project Type:** Voice-First Windows Assistant Prototype  
**My Role:** AI-assisted product and systems orchestration with hands-on QA. I defined the product goals, architectural constraints, and acceptance criteria; directed my coding agent for code edits; ran live voice tests; audited raw telemetry logs against agent reports; and tagged unresolved defects.  
**Honest Live Status:** Synchronous voice path runs end-to-end, though total failover latency remains high (55.5s to 111.4s on multi-error runs), Edge-TTS drops intermittently (`NoAudioReceived`), and async sentence streaming (`enable_async_streaming=false`) has not yet passed a live end-to-end test.

---

## 1. Core Architecture & Data Flow

```mermaid
flowchart LR
    A[Voice or text input] --> B[main.py]
    A --> C[ears.py: mic capture]
    C --> D[Local faster-whisper STT]
    D --> B
    B --> E[brain.py: prompt, context, Gemini cascade]
    F[state.json + SQLite journal] --> E
    E --> G{Model requests a tool?}
    G -->|Yes| H[Python tool functions + mutating latch]
    H --> E
    G -->|No| I[Response]
    I --> J[SQLite turn log + performance.jsonl]
    I --> K[mouth.py: Edge-TTS]
    K --> L[sounddevice playback]
