# d3Pilot — Build-Ready Engineering Spec (v1.0)

**An AI copilot for Disguise media servers. Read-only telemetry + natural-language diagnosis, built to run at FOH.**

---

## 0. How to use this document

This is a build brief for **Claude Code**. Drop this file in an empty repo as `SPEC.md`, then start the session with:

> "Read `SPEC.md` in full. Build the overnight MVP defined in Section 1 and the build order in Section 12. Work top-to-bottom, committing after each phase. Use the mock server (Section 10) so everything is testable without a real Disguise server attached. Stop and summarize at each acceptance checkpoint."

**Critical instruction for the implementer:** Some Disguise endpoint paths and payload schemas are *confirmed* in this doc; others are marked **[RESOLVE]**. For anything marked **[RESOLVE]**, fetch the live OpenAPI spec and the linked doc pages at build time (Section 5.1) and generate the typed client from the real schema. Do **not** invent endpoint paths.

**Scope discipline:** This MVP is **read-only**. No write/mutation endpoints are wired in. The write pipeline is Phase 2 (Section 15) and must stay disabled.

---

## 1. Scope

### Overnight MVP (build this)
1. **Connect** to a Disguise Designer instance (manual IP + DNS-SD discovery).
2. **Telemetry dashboard** — live health: genlock, transport state, machine/system health, RenderStream node status, SMC thermals/PSU.
3. **Doctor mode** — natural-language Q&A over current telemetry + project structure -> structured diagnosis (likely cause, evidence, suggested fix). **Diagnosis only — never executes anything.**
4. **Pre-flight audit** — one-click read-only checklist run against live state.
5. **Auto-doc export** — generate a Markdown "server book" snapshot of the connected project.
6. **Mock mode** — full app runs against canned fixtures with no hardware.

### Explicitly deferred (do NOT build tonight)
- Build mode / any write or mutation to the show file (Phase 2, Section 15).
- Multi-server understudy reasoning.
- Voice input.
- Local-model routing (architecture must allow it; don't implement).

---

## 2. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Shell | **Tauri 2** | Native desktop, small footprint, your existing stack |
| Backend | **Rust** (tokio, reqwest, serde, axum for mock) | Owns all network + the Anthropic key; webview never sees secrets |
| Frontend | **React 18 + TypeScript + Tailwind** | Your stack; fast dark FOH UI |
| State | Zustand (or React Context) | Lightweight |
| LLM | **Anthropic Messages API** via Rust | Sonnet default; key stays server-side |
| Disguise | Direct **HTTP/JSON** to Designer API | No Python sidecar needed for read-only |

**Rationale for no Python sidecar in MVP:** the `designer-plugin` SDK is a Python convenience wrapper. For read-only telemetry we hit documented HTTP endpoints directly from Rust. For the few cases needing the richer `d3` object model, Rust POSTs a Python 2.7 string to the execute endpoint (Section 5.3). The Python SDK becomes relevant only in Phase 2 for write operations.

---

## 3. System architecture

```
Tauri Webview (React + TS + Tailwind)
  Connection / Dashboard / Doctor / Preflight
        | Tauri IPC (commands + events)
Rust core
  DisguiseClient (reqwest)   AnthropicClient (reqwest)
  TelemetrySource trait      Grounding store (stubs+docs)
    Real | Mock
        | HTTP :80                 | HTTPS
  Disguise Designer            api.anthropic.com
  /api/service/...
  /api/session/...
  /api/smc/...
```

Key design rule: `TelemetrySource` is a Rust trait with two impls (`RealDisguise`, `MockDisguise`). The whole app builds and runs on `MockDisguise`; flipping to real is a config change.

---

## 4. Repo structure

```
d3pilot/
  SPEC.md                      <- this file
  README.md
  .env.example
  src-tauri/
    Cargo.toml
    tauri.conf.json
    src/
      main.rs                  <- Tauri setup, command registration
      commands.rs              <- #[tauri::command] handlers (IPC surface)
      disguise/
        mod.rs
        client.rs              <- reqwest client, base URL, port 80
        discovery.rs           <- DNS-SD (_disguise._tcp or [RESOLVE])
        telemetry.rs           <- TelemetrySource trait + Real impl
        mock.rs                <- Mock impl + fixtures loader
        python.rs              <- POST helper for /api/session/python/execute
        types.rs               <- serde structs for telemetry model
      anthropic/
        mod.rs
        client.rs              <- Messages API call, key from env
        prompts.rs             <- system prompts (Section 7.2)
        schema.rs              <- Diagnosis output structs
      grounding/
        mod.rs
        store.rs               <- loads d3.pyi + cached docs, builds context
      doctor.rs                <- orchestrates telemetry+grounding->Anthropic
      preflight.rs             <- rule set + LLM summary
      serverbook.rs            <- Markdown export
      safety.rs                <- read-only guard + show-mode lockout
  fixtures/                    <- canned JSON telemetry for mock mode
    healthy.json
    genlock_drift.json
    node_down.json
  assets/grounding/
    d3.pyi                     <- downloaded type stubs
    docs/                      <- cached MD of key doc pages
  src/                         <- React app
    main.tsx
    App.tsx
    api.ts                     <- typed wrappers over Tauri invoke()
    types.ts                   <- mirrors Rust telemetry/diagnosis types
    store.ts
    theme.css
    components/
      ConnectionBar.tsx
      Dashboard.tsx
      StatusTile.tsx
      DoctorPanel.tsx
      PreflightReport.tsx
      ServerBookExport.tsx
```

---

## 5. Disguise API integration

Base: HTTP over **port 80**. Service APIs = always available when Disguise installed. Session APIs = only when Designer running. SMC reached via the `api/smc` forwarding route.

### 5.1 Build Step 0 — self-ground from OpenAPI (do this first)
Before writing the client, fetch and read these to get exact paths/schemas:
- OpenAPI / API index: `https://developer.disguise.one/api/openapi`
- Status: `https://developer.disguise.one/api/session/status`
- Live Update: `https://developer.disguise.one/api/session/liveupdate`
- Sequencing: `https://developer.disguise.one/api/session/sequencing`
- Transport: `https://developer.disguise.one/api/session/transport`
- RenderStream: `https://developer.disguise.one/api/session/renderstream`
- Service System: `https://developer.disguise.one/api/service/system`
- Service Project: `https://developer.disguise.one/api/service/project`
- SMC: `https://developer.disguise.one/smc/introduction`
- Python API: `https://developer.disguise.one/python-api/introduction` + type stubs `https://developer.disguise.one/assets/d3.pyi`

If a real server is reachable, also pull its own OpenAPI JSON (served by the server; in d3Manager: Help -> Open API Documentation). Generate Rust serde types from the real schema where practical.

### 5.2 Confirmed endpoints (safe to hard-code)
| Purpose | Method | Path | Notes |
|---|---|---|---|
| Detect machines on network | GET | `/api/service/system/detectsystems` | Returns `data.result` list. Use as connection sanity check. |
| Execute Python in session | POST | `/api/session/python/execute` | Body carries Python **2.7** source. Returns result/output. |
| SMC forwarding | (any) | `/api/smc/<smc-route>` | e.g. `/api/smc/ledstrip` -> SMC's `api/ledstrip`. |

### 5.3 [RESOLVE] endpoints (get exact path/schema from OpenAPI in 5.1)
- **Status / health** -> genlock state, errors, warnings (Status API).
- **Transport state** -> playing/stopped + timecode (drives Show-mode lockout, Section 8).
- **RenderStream** -> node/cluster health.
- **Project / session structure** -> screens, layers, tracks, mappings (for Doctor context + server book).
- **Live Update subscription** -> real-time push. **Transport unknown to this spec.** Implement behind the `TelemetrySource` trait; if the wire protocol isn't trivially implementable tonight, ship **REST polling of Status at 1.5s** as the MVP source and leave a `// TODO Live Update` seam. (Polling is discouraged by Disguise for production but is acceptable for a read-only MVP dashboard.)

### 5.4 Python read-only query templates (Py 2.7-safe)
Send via `/api/session/python/execute`. Always return a plain serializable value (string/number/JSON), never a `d3` object — those only live in the runtime.

```python
# Project name + screen inventory (return JSON string)
import json
screens = []
for s in resourceManager.allOfType(Screen2):
    screens.append({"name": str(s.name), "uid": str(s.uid)})
print(json.dumps({"screens": screens}))
```

> The implementer must verify class/accessor names (`Screen2`, `resourceManager`, etc.) against the downloaded `d3.pyi`. Treat the snippet above as a pattern, not gospel.

### 5.5 Connection flow
1. User enters IP (or picks a discovered host).
2. Rust GETs `/api/service/system/detectsystems` -> confirms reachability.
3. Probe Status [RESOLVE] -> confirm a Session is live (Designer running).
4. Pull project structure once (REST or Python) -> cache as grounding context.
5. Start telemetry source (poll or Live Update).
6. Emit `connection_status` event to UI.

---

## 6. Telemetry model

Single normalized snapshot the UI and Doctor both consume. Rust (`disguise/types.rs`) and TS (`src/types.ts`) must stay in sync.

```rust
#[derive(Serialize, Clone)]
pub struct Telemetry {
    pub captured_at: String,           // ISO8601
    pub connection: ConnState,         // Disconnected|Connecting|Connected|Error
    pub session_live: bool,            // Designer session present
    pub transport: Transport,          // drives show-mode lockout
    pub genlock: GenlockState,         // Locked|Free|Drifting|Unknown
    pub health: HealthState,           // Ok|Warning|Error + messages[]
    pub nodes: Vec<RenderNode>,        // RenderStream nodes
    pub smc: SmcState,                 // temps, psu, fans (Option fields)
    pub project: ProjectSummary,       // name, screens[], layer/track counts
    pub warnings: Vec<Warning>,        // normalized notifications
}

#[derive(Serialize, Clone)]
pub struct Transport { pub playing: bool, pub timecode: Option<String>, pub fps: Option<f32> }

#[derive(Serialize, Clone)]
pub struct RenderNode { pub name: String, pub online: bool, pub fps: Option<f32>, pub gpu_temp_c: Option<f32> }
```

Mock fixtures (`fixtures/*.json`) must match this shape exactly. Provide at least: `healthy`, `genlock_drift`, `node_down`.

---

## 7. Claude (Anthropic) integration

### 7.1 Client (Rust, key server-side only)
- Endpoint: `POST https://api.anthropic.com/v1/messages`
- Headers: `x-api-key: <env ANTHROPIC_API_KEY>`, `anthropic-version: 2023-06-01`, `content-type: application/json`
- Default model: `claude-sonnet-4-6`. Triage/classification: `claude-haiku-4-5`. (Allow override via env `D3PILOT_MODEL`. Verify current model IDs/pricing at https://www.anthropic.com/pricing.)
- `max_tokens`: 2000 for diagnosis.
- **Prompt caching:** put the grounding block (d3.pyi excerpt + cached docs) in the system field with `cache_control: {type: "ephemeral"}` so it's not re-billed every turn.
- The key must never be exposed to the webview. All Anthropic calls originate in Rust.

### 7.2 Doctor system prompt (use verbatim, fill braces)
```
You are d3Pilot, a diagnostic copilot for Disguise (d3) media servers at a live event.
You are STRICTLY READ-ONLY. You never execute, mutate, or instruct automatic changes.
You explain and recommend; a human performs any action.

Ground truth you may rely on:
- d3 object model type stubs and docs: {GROUNDING}
- Current live telemetry snapshot (JSON): {TELEMETRY}
- Current project structure (JSON): {PROJECT}

Rules:
- Reason only from the telemetry and grounding provided. If data is missing, say what to check, don't guess.
- Live-event tone: concise, decisive, no fluff. Lead with the most likely cause.
- If transport is playing, prefix any suggested fix with "AFTER this song/cue:" unless it is safe mid-show.
- Output ONLY valid JSON matching the Diagnosis schema. No prose outside JSON.
```

### 7.3 Diagnosis output schema (force JSON)
```rust
#[derive(Deserialize, Serialize)]
pub struct Diagnosis {
    pub summary: String,                 // one-line answer
    pub likely_cause: String,
    pub confidence: String,              // High|Medium|Low
    pub evidence: Vec<String>,           // telemetry facts cited
    pub suggested_checks: Vec<String>,   // ordered, human-performed
    pub suggested_fix: Option<String>,   // description only, never executed
    pub safe_during_show: bool,
}
```
Parse defensively: strip code fences before deserializing; on parse failure, surface raw text in a fallback card.

### 7.4 Cost guardrails
- Cache grounding (~90% off cached input).
- Send telemetry as compact JSON, not pretty-printed.
- Haiku for "is this a question or a command?" routing; Sonnet for the diagnosis.
- Target: a full show day of interactive use in low single-digit USD.

---

## 8. Safety model (enforce in `safety.rs`)
1. **No write endpoints exist in the MVP build.** The Disguise client exposes only GET + the read-only Python execute path. There is no code path that POSTs mutations.
2. **Show-mode lockout:** when `telemetry.transport.playing == true`, the UI shows a red "SHOW MODE — read-only" banner.
3. **Python execute is allowlisted:** only run server-side template strings from `python.rs`; never forward arbitrary user text to the execute endpoint in the MVP.
4. **API key isolation:** Anthropic key only in Rust env; assert at startup it isn't bundled into frontend assets.
5. **Diagnosis is advice:** UI labels every fix "Suggested — perform manually."

---

## 9. UI spec

**Theme:** dark, FOH-readable. Near-black bg (#0B0E12), high-contrast text, status colors green #2ECC71 / amber #F5A623 / red #E74C3C. Large status dots, generous tap targets, monospace for timecode/UIDs. No clutter.

**Layout:** persistent top `ConnectionBar`; left = `Dashboard` tiles; right = `DoctorPanel`. Tabs for Preflight and Server Book.

- **ConnectionBar** — host input, discover button, connection dot, session-live indicator, Show-mode banner.
- **Dashboard** — `StatusTile` grid: Genlock, Transport (+timecode), Health, RenderStream nodes (list w/ online/fps/temp), SMC thermals/PSU. Tiles flip green/amber/red from telemetry. Auto-refresh.
- **DoctorPanel** — chat input + history. Each answer renders the `Diagnosis` as a card: summary headline, confidence pill, evidence list, ordered checks, suggested fix (muted, "manual"), safe-during-show badge.
- **PreflightReport** — "Run Pre-flight" button -> ranked list (severity icon, item, detail). Export to MD.
- **ServerBookExport** — "Generate" -> preview + "Save .md".

Wire all data through `src/api.ts` (typed `invoke()` wrappers). No business logic in components.

---

## 10. Mock / dev mode (build this early — it's how everything is testable tonight)
- `MockDisguise` implements `TelemetrySource`, loads a fixture selected by env `D3PILOT_MOCK=healthy|genlock_drift|node_down`.
- Mock also stubs project structure and Python responses with canned JSON.
- Anthropic calls are **real** in mock mode (cheap), so Doctor mode is genuinely exercised against canned telemetry. Add `D3PILOT_FAKE_LLM=1` to return a static `Diagnosis` if no key is set, so the UI is fully demoable offline.
- Default dev run = mock + real Anthropic if key present.

Acceptance: `npm run tauri dev` with no Disguise server produces a fully populated dashboard and working Doctor answers.

---

## 11. Config / env (`.env.example`)
```
ANTHROPIC_API_KEY=          # required for real Doctor; optional with D3PILOT_FAKE_LLM=1
D3PILOT_MODEL=claude-sonnet-4-6
D3PILOT_DISGUISE_HOST=127.0.0.1
D3PILOT_DISGUISE_PORT=80
D3PILOT_MOCK=               # empty = real; or healthy|genlock_drift|node_down
D3PILOT_FAKE_LLM=           # 1 = static diagnosis, no API call
D3PILOT_POLL_MS=1500
```

---

## 12. Build order for Claude Code (execute sequentially)

**Phase A — skeleton + mock (must reach a running window first)**
1. Scaffold Tauri 2 + React + TS + Tailwind. App boots to empty dark shell.
2. Define telemetry types in Rust + mirror in TS.
3. Implement `TelemetrySource` trait + `MockDisguise` + 3 fixtures.
4. Tauri command `get_telemetry()` + 1.5s polling event -> UI.
5. Build Dashboard + StatusTile rendering mock telemetry.
   - CHECKPOINT A: dashboard shows live-updating mock tiles, no server, no key.

**Phase B — Doctor mode**
6. Anthropic client in Rust (key from env, caching, fenced-JSON parse).
7. Grounding store: load `assets/grounding/d3.pyi` + cached docs into system context.
8. `ask_doctor(question)` command: telemetry + grounding + project -> Diagnosis.
9. DoctorPanel UI with Diagnosis cards; `D3PILOT_FAKE_LLM` fallback.
   - CHECKPOINT B: ask "why is screen 2 black?" against `node_down` fixture -> sensible structured diagnosis.

**Phase C — real Disguise client**
10. Step 0 self-grounding: fetch OpenAPI + doc pages (Section 5.1), record resolved paths in `disguise/types.rs` comments.
11. `RealDisguise`: detectsystems probe, Status [RESOLVE] poll, project pull (REST or Python template), normalize into `Telemetry`.
12. Connection flow + ConnectionBar wiring + DNS-SD discovery (or manual-IP only if DNS-SD is non-trivial tonight — note it as TODO).
    - CHECKPOINT C: with `D3PILOT_MOCK` empty and a host set, app populates from real endpoints (or fails gracefully with clear error).

**Phase D — preflight + server book**
13. `preflight.rs`: rule checks (unmapped screen, offline node, genlock not locked, session not live, low headroom) -> list; optional LLM summary.
14. `serverbook.rs`: render project summary + telemetry snapshot to Markdown; save dialog.
    - CHECKPOINT D: preflight returns ranked findings on fixtures; server book exports valid MD.

**Phase E — polish**
15. Show-mode banner, error toasts, reconnect, README with run instructions.
    - CHECKPOINT E (Definition of Done, Section 13).

After each phase: commit with a clear message and print a one-paragraph status.

---

## 13. Definition of Done (by morning)
- [ ] `npm run tauri dev` launches a dark desktop app.
- [ ] With **no** Disguise server and **no** API key: dashboard populates from mock; Doctor returns fallback diagnosis.
- [ ] With an API key: Doctor returns real structured diagnoses against fixtures.
- [ ] Real client compiles and is wired; pointing at a live host populates tiles or errors cleanly.
- [ ] Pre-flight + server book work on mock data.
- [ ] Zero write/mutation code paths to Disguise. Key never in frontend bundle.
- [ ] README documents env vars and how to point at a real server.

---

## 14. Morning checklist (you, at the rack)
1. Set `ANTHROPIC_API_KEY`, clear `D3PILOT_MOCK`, set `D3PILOT_DISGUISE_HOST` to a real server.
2. Confirm Designer is running and HTTP remote control is enabled (Disguise side).
3. Verify dashboard reflects real genlock/transport/nodes.
4. Sanity-check the [RESOLVE] paths against the real OpenAPI; fix any drift.
5. Run pre-flight on a real project; eyeball the findings.

---

## 15. Phase 2 (DO NOT build tonight) — Build mode write pipeline
- Add the Python sidecar using `pip install designer-plugin` (+ `designer-plugin-pystub`) for the Py3->Py2.7 conversion and chained execution.
- Pipeline: intent -> Claude generates d3 Python (grounded in stubs) -> **dry-run/preview diff** -> human approval -> commit -> snapshot/undo.
- Gate behind explicit "Design mode" toggle; hard-locked off whenever transport is playing.
- This is where natural-language *programming* lands. It stays out of the overnight build by design.

---

## 16. Reference links
- Developer portal: https://developer.disguise.one
- API overview: https://developer.disguise.one/api/introduction
- Python API: https://developer.disguise.one/python-api/introduction
- Type stubs: https://developer.disguise.one/assets/d3.pyi
- Plugin SDK: https://developer.disguise.one/plugins/designer-plugin/designer-plugin
- SMC API: https://developer.disguise.one/smc/introduction
- Anthropic Messages API: https://docs.claude.com/en/api/messages
- Anthropic pricing: https://www.anthropic.com/pricing

---
*v1.0 — overnight MVP scope. Read-only by design. Resolve all [RESOLVE] markers against the live OpenAPI before trusting paths.*
