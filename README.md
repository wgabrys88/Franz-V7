

```markdown
# Panel — Dumb Router for VLM Brain Swarms

A minimal routing infrastructure for orchestrating vision-language model (VLM) agents that observe, reason about, and interact with a live screen. Panel is **pure plumbing** — it routes messages between brains, services, and a UI with zero domain knowledge.

## Architecture

### Before: Monolithic Pipeline

The original `panel.py` was an intelligent middleware — it inspected message content, inferred intent, captured screens, annotated images, forwarded to VLM, parsed responses, dispatched actions, and distributed results. All in one 400-line HTTP handler.

```mermaid
flowchart LR
    Brain -->|"POST /v1/chat/completions<br/>(messages with mixed content)"| Panel
    Panel -->|"inspect content<br/>infer has_forwardable<br/>extract actions<br/>collect overlays<br/>capture screen<br/>swap image URLs"| Panel
    Panel -->|"SSE annotate"| Chrome[panel.html]
    Chrome -->|"POST /result"| Panel
    Panel -->|"POST OpenAI format"| VLM
    VLM -->|"response"| Panel
    Panel -->|"parse response actions<br/>dispatch physical<br/>re-annotate<br/>distribute"| Panel
    Panel -->|"SSE vlm_done"| Chrome
    Panel -->|"SSE routed_response"| Brain2[Other Brain]
    Panel -->|"subprocess"| Win32[win32.py]
```

**Problems:**
- Content inspection to guess intent (`has_forwardable` inference)
- Signal short-circuit was an emergent side-effect, not a declared concept
- Brains sending text accidentally defeated the short-circuit, causing wasted VLM calls
- Fixed pipeline order baked into panel — brains could not customize the sequence
- Action dispatch, overlay collection, image swapping all entangled in one function
- 38-line `_process_content_parts` + 24-line `_process_response_actions` + 80-line monolithic handler
- UI was hardcoded to `annotate` and `vlm_done` event types
- Two separate SSE systems (`/events` for UI, `/agent-events` for brains)

### After: Pure Message Router

```mermaid
flowchart LR
    Brain -->|"POST /route<br/>{recipients: [&quot;capture&quot;]}"| Panel
    Panel -->|"subprocess"| Win32[win32.py]
    Win32 -->|"image bytes"| Panel
    Panel -->|"image_b64"| Brain

    Brain -->|"POST /route<br/>{recipients: [&quot;annotate&quot;]}"| Panel
    Panel -->|"SSE annotate → ui channel"| HTML[panel.html]
    HTML -->|"POST /result"| Panel
    Panel -->|"annotated image_b64"| Brain

    Brain -->|"POST /route<br/>{recipients: [&quot;vlm&quot;]}"| Panel
    Panel -->|"POST"| VLM
    VLM -->|"response"| Panel
    Panel -->|"VLM response JSON"| Brain

    Brain -->|"POST /route<br/>{recipients: [&quot;screen&quot;]}"| Panel
    Panel -->|"subprocess"| Win32

    Brain -->|"POST /route<br/>{recipients: [&quot;ui&quot;, &quot;swarm&quot;]}"| Panel
    Panel -->|"SSE message"| HTML
    Panel -->|"SSE message"| Brain2[swarm]
```

**Panel does exactly one thing:** read `recipients`, deliver to each. No content inspection. No intent inference. No pipeline orchestration.

## Components

| File | Role | Touches content? |
|---|---|---|
| `panel.py` | Message router | **No** — reads only `agent` and `recipients` |
| `panel.html` | UI display + annotation service | Renders what brains push to it |
| `win32.py` | Screen capture + input automation | Unchanged CLI tool |
| `brain_util.py` | Brain-side routing helpers | Convenience wrappers around `POST /route` |
| `observer.py` | Board analysis brain | Captures → annotates → VLM → distributes |
| `swarm.py` | Move selection brain | Specialists → executor → drag |

## Recipient Types

| Recipient | Transport | Behavior |
|---|---|---|
| `capture` | Sync — subprocess | Returns `{image_b64}` |
| `annotate` | Sync — Chrome round-trip | Returns `{image_b64}` |
| `vlm` | Sync — HTTP POST | Returns VLM response JSON |
| `screen` | Sync — subprocess | Executes actions, returns `{ok}` |
| Any other string | Async — SSE push | Fire-and-forget to `/agent-events?agent=<name>` |

**Rule:** At most one sync recipient per request. Any number of async recipients.

## Protocol

### Route Request

```
POST /route
Content-Type: application/json

{
  "agent": "observer",
  "recipients": ["capture"],
  "region": "100,100,900,900",
  "capture_size": [640, 640]
}
```

### Route Response

For sync recipients — the service result:
```json
{"request_id": "uuid", "image_b64": "..."}
```

For async-only — acknowledgment:
```json
{"request_id": "uuid", "ok": true}
```

### SSE Events

All agents (including `ui`) listen on:
```
GET /agent-events?agent=<name>
```

Event types:
- `connected` — SSE connection established
- `message` — brain-to-brain or brain-to-ui message
- `annotate` — annotation request (ui channel only, internal to annotate service)

### Annotation Flow

1. Brain sends `recipients: ["annotate"]` with `image_b64` + `overlays`
2. Panel pushes `annotate` event to `ui` agent channel
3. `panel.html` renders overlays on OffscreenCanvas
4. `panel.html` POSTs result to `/result` with `{request_id, image_b64}`
5. Panel unblocks and returns annotated image to brain

### UI Protocol

Brains push to `recipients: ["ui"]` with optional fields:

| Field | Effect |
|---|---|
| `event_type` | `pending` / `done` / `error` / any custom string |
| `text` | Displayed in text pane |
| `image_b64` | Displayed in image pane |
| `status` | Displayed next to agent pill |
| `error` | If truthy, chip shows red dot |

## What Changed — Quantified

| Metric | Before | After |
|---|---|---|
| `panel.py` routing logic | ~200 lines of pipeline/inference | ~30 lines of routing |
| Content inspection functions | 2 (`_process_content_parts`, `_process_response_actions`) | 0 |
| `has_forwardable` inference | Yes — scanned every message part | Deleted |
| Signal mechanism | Emergent side-effect | Not needed — brain-to-brain messaging is native |
| SSE systems | 2 (`/events` + `/agent-events`) | 1 (`/agent-events` for all) |
| UI event types hardcoded | `annotate`, `vlm_done` | Generic `message` — brain controls display |
| Pipeline order | Fixed in panel | Brain-controlled — any sequence of route calls |
| `_envelope` builder | 12-parameter function | Deleted — body IS the envelope |
| Brain-to-brain communication | Hack via fake VLM prompts | First-class `recipients: ["agent_name"]` |

## Chess Brain Flow

```mermaid
sequenceDiagram
    participant O as Observer
    participant P as Panel
    participant UI as panel.html (ui)
    participant V as VLM
    participant S as Swarm
    participant SC as Screen (win32)

    O->>P: route → [capture]
    P->>O: image_b64

    O->>P: route → [annotate] (image + grid)
    P->>UI: SSE annotate
    UI->>P: POST /result
    P->>O: annotated image_b64

    O->>P: route → [vlm] (image + prompt)
    P->>V: POST
    V->>P: analysis text
    P->>O: response

    O->>P: route → [ui] (image + text + done)
    P->>UI: SSE message
    O->>P: route → [swarm] (analysis text)
    P->>S: SSE message

    par 8 specialists
        S->>P: route → [vlm] (text prompt)
        P->>V: POST
        V->>P: move text
        P->>S: response
    end

    alt multiple proposals
        S->>P: route → [capture]
        P->>S: image_b64
        S->>P: route → [annotate] (image + arrows)
        P->>UI: SSE annotate
        UI->>P: POST /result
        P->>S: annotated image_b64
        S->>P: route → [vlm] (image + "pick best arrow")
        P->>V: POST
        V->>P: picked move
        P->>S: response
    end

    S->>P: route → [screen] (drag action)
    P->>SC: subprocess drag
    S->>P: route → [ui] (result + done)
    P->>UI: SSE message
    S->>P: route → [observer] (cycle_done)
    P->>O: SSE message
```

---

## Code Review Prompt for Claude

The following prompt is designed for a fresh conversation with no history. It enables comprehensive review of any single component or the full system.

````
You are reviewing a project called "Panel" — a message routing system for VLM (vision-language model) brain swarms. Read all provided files silently and wait for explicit instructions before producing output.

## Project Architecture

Panel is pure dumb plumbing. It routes messages between brains (Python agents), services (VLM, screen capture, annotation), and a browser-based UI. It has ZERO domain knowledge. It never inspects message content to decide routing.

### Components

- `panel.py` — HTTP server exposing `POST /route` and `GET /agent-events?agent=<name>`. Routes messages to named recipients.
- `panel.html` — Browser UI that connects as agent named `ui` via SSE. Also provides annotation rendering service (OffscreenCanvas overlay compositing).
- `win32.py` — CLI tool for Windows screen capture, mouse/keyboard input, region selection. Standalone, no network dependencies.
- `brain_util.py` — Brain-side convenience wrappers around `POST /route`.
- `observer.py` — Brain that captures the screen, annotates with grid, sends to VLM for analysis, distributes results.
- `swarm.py` — Brain that receives analysis, runs parallel VLM specialist queries, picks best move, executes it via drag.

### Routing Protocol

Every brain-to-panel interaction is `POST /route` with:
```json
{
  "agent": "<sender_name>",
  "recipients": ["<target1>", "<target2>", ...],
  ...arbitrary payload fields...
}
```

Recipient types:
- `capture` (sync) — subprocess to win32.py, returns `{image_b64}`
- `annotate` (sync) — Chrome round-trip via SSE to `ui` agent, returns `{image_b64}`
- `vlm` (sync) — HTTP POST to VLM endpoint, forwards `vlm_request` field as-is, returns VLM response
- `screen` (sync) — subprocess to win32.py, executes `actions` array
- Any other string (async) — SSE push to `/agent-events?agent=<name>`

Rule: at most one sync recipient per request. Any number of async.

### SSE Protocol

All agents (including `ui` for panel.html) connect to `GET /agent-events?agent=<name>`.

Event types received:
- `connected` — connection established
- `message` — brain-to-brain or brain-to-ui payload (body is the full route request + `request_id` + `sender`)
- `annotate` — annotation request to ui agent (internal to annotate sync handler)

### Annotation Flow

1. Brain sends `recipients: ["annotate"]` with `image_b64` + `overlays` (array of polygon overlay objects)
2. Panel pushes `annotate` SSE event to `ui` agent channel
3. `panel.html` renders overlays on OffscreenCanvas, POSTs result to `/result` with `{request_id, image_b64}`
4. Panel unblocks waiting thread, returns annotated `image_b64` to brain

### UI Update Protocol

Brains push `recipients: ["ui"]` with:
- `event_type`: `pending`, `done`, `error`, or custom
- `text`: displayed in text pane
- `image_b64`: displayed in image pane
- `status`: displayed next to agent name
- `sender`: auto-added by panel, used to create/update the correct pane

### Overlay Format

```json
{
  "type": "overlay",
  "points": [[x1, y1], [x2, y2], ...],
  "closed": false,
  "stroke": "rgba(0,255,200,0.95)",
  "stroke_width": 4,
  "fill": null
}
```
Coordinates are in normalized 0-1000 space (NORM=1000).

### Screen Action Format

```json
{
  "type": "drag|click|double_click|right_click|type_text|press_key|hotkey|scroll_up|scroll_down|cursor_pos",
  ...action-specific fields (x, y, x1, y1, x2, y2, text, key, keys, clicks)...
}
```
Coordinates in normalized 0-1000 space relative to the region.

### Key Constants

- `SENTINEL = "NONE"` — used for absent/empty string fields throughout the system
- `NORM = 1000` — coordinate normalization base
- VLM endpoint: `http://127.0.0.1:1235/v1/chat/completions` (OpenAI-compatible)
- Panel endpoint: `http://127.0.0.1:1236`

### Design Principles

1. Panel is dumb plumbing — it never inspects content to decide routing
2. Brains are smart — they orchestrate their own pipelines by chaining route calls
3. No legacy fallbacks, no magic values inline, no comments
4. Python 3.13, strict typing, frozen dataclasses for config
5. Maximum code reduction — every line must earn its place

## File Handling

- HTML files will be sent base64-encoded. Decode mentally, do not output decoded content.
- Log files (panel.txt) use format: `YYYY-MM-DDTHH:MM:SS.mmm | event_name | key=value | key=value`
- Read all files silently. Wait for explicit instructions.

## Review Tasks (when instructed)

When asked to review, analyze for:
1. Protocol compliance — does the component use `/route` correctly with proper recipient types?
2. Dead code — any logic that duplicates what panel should not do (content inspection, intent inference)?
3. Error handling — are sync failures handled? Are SSE reconnections robust?
4. Typing strictness — all variables annotated? Frozen dataclasses?
5. Uniformity — does every brain use the same routing patterns?
6. Simplification opportunities — can any code be removed without losing behavior?

When asked about log files, correlate `request_id` across events to trace full request lifecycles. Identify timing anomalies, error patterns, and routing misconfigurations.
````

---

## Running

```bash
python panel.py observer.py swarm.py
```

Panel selects a screen region interactively, launches brains, and begins the observe-analyze-act loop.

## License

MIT
```