# Freefall: end-to-end architecture

This document describes the architecture implemented in this repository. The protocol schema and code are authoritative where details change; platform features and maturity are not identical. This is a local desktop agent, not a hosted web application: there is no application-owned central backend or shared database in this repository. External model, speech and optional pointer services may nevertheless receive user data when configured.

## 1. System at a glance

Freefall turns a text or voice request plus a view of the desktop into proposed computer actions. A **brain** interprets the request, runs the planner and safety checks, and tracks work. A **client** owns OS access: screen capture, accessibility, user input, permission prompts and feedback. They normally run as separate processes on the same machine, communicating over a versioned WebSocket. The older/direct Python CLI can instead capture and execute within its own process.

```mermaid
flowchart LR
  U[User: text, speech, stop, consent] --> C[Native client / CLI]
  OS[OS: display, windows, accessibility] --> C
  C -->|JPEG, audio, state, results| W[WebSocket v1 session]
  W --> B[Python brain: session, tasks, planner]
  B --> P[Planner / live model]
  B --> D[Decision model and safety gate]
  B --> STT[Speech-to-text, optional]
  B --> L[(Local tasks, notes, config, logs)]
  P --> B
  D --> B
  B -->|commands, confirmation, status| W
  W --> C
  C -->|validated OS actions or overlay| OS
  OS -->|changed screen and accessibility| C
```

Model services can be local or hosted. The arrows to models represent configured integrations, not a Freefall cloud service. The direct CLI path uses Python capture/action backends rather than the WebSocket client path. MCP is another entry point into an existing brain session, not a separate action bypass.

### Main repository areas

| Area | Responsibility |
|---|---|
| `src/freefall/` | Python package: CLI, brain, providers, safety, server, persistence, audio and MCP. |
| `app/` | macOS Swift package: menu-bar app, OS client, shared Swift core, headless client and fixture app. |
| `clients/core/`, `clients/protocol/` | Shared Rust client machinery and Rust protocol types. |
| `clients/windows/`, `clients/linux/` | Native Windows and Linux clients, OS backends and packaging. |
| `clients/brain/` | Rust ports of selected brain components (protocol support, Python compatibility, safety gate and command grammar); not a replacement for the complete Python brain. |
| `protocol/freefall-protocol.v1.json` | Draft 2020-12 JSON Schema and media/mode/capability contract. |
| `tests/`, `app/Tests/`, `clients/*/tests/` | Python, Swift and Rust unit, contract and integration tests. |
| `scripts/`, `app/scripts/`, `.github/workflows/` | Build, packaging, checks and CI/release automation. |
| `docs/`, `README.md`, `BENCHMARKS.md` | Public site, user-facing operations and performance measurements. |

## 2. Entry points and process ownership

1. **macOS app:** `app/Sources/FreefallApp/main.swift` launches the SwiftUI menu-bar application. `AppState`, onboarding, settings and views manage permissions, providers, disclosure, tasks and user feedback. `FreefallClient` supplies capture, AX, execution, audio, overlays and `BrainConnection`/`BrainProcess`. `FreefallCore` holds OS-independent models, protocol and safety-related logic. The app may launch its own Python brain or connect to another one.
2. **Windows/Linux clients:** Rust binaries in `clients/windows/src/main.rs` and `clients/linux/src/main.rs` use shared `clients/core` session/transport/runner abstractions with platform backends. These clients are headless/terminal-oriented previews; consult `clients/README.md` and `clients/windows/README.md` for current support. The Windows terminal client supports experimental Drive after explicit per-run terminal consent; the Linux headless client still refuses Drive.
3. **Direct command line:** `freefall = freefall.cli:main` in `pyproject.toml`; `python -m freefall` is another entry. `freefall run` builds a local capture/brain/executor pipeline; `--live` there means enable real input rather than the separate realtime Live feature. Default CLI operation is dry-run. Other commands include `serve`, `mcp`, `doctor`, `models`, `replay`, `bench`, `notes`, `speech-model` and update commands; `freefall --help` is the definitive interface.
4. **Brain server:** `freefall serve` (`cli.py`, `server/__init__.py`) defaults to `127.0.0.1:8765`. A `Hub` accepts sessions and owns task-ID allocation and the local control interface; each WebSocket has a `Session` in `server/session.py`. The first message must be `session.create` within the server's handshake timeout.
5. **MCP:** `freefall mcp` exposes tools through `src/freefall/mcp/`. Its bridge uses the local brain control channel and an active session; it does not create its own screen capture pipeline. Stdio is supported, as is token-protected loopback HTTP. The HTTP token must be treated as access to the session's screen and actions.

When an app/launcher starts a brain with an owner token, a nonce and role-separated HMAC-SHA256 proofs authenticate both sides without sending the token. Nonces cannot be reused. An owner-token brain serves only the launcher that proves possession; a manually launched brain without a token can accept local clients, subject to its configuration. The client verifies its launched brain before sharing frames or obeying it. See `server/__init__.py` and `clients/core/src/owner.rs`.

## 3. End-to-end request lifecycle

### Startup, consent and observation

1. Configuration is loaded and validated; the client locates/starts and connects to the brain. A `session.create` describes mode, platform, capabilities and relevant consent/settings; the server answers `session.created` with negotiated state and, when applicable, owner proof. A client must not assume an optional capability is supported merely because another client implements it.
2. The client obtains the relevant OS permissions and target. Full-screen capture is the normal default; Private mode binds observation to a selected application/window. The macOS app and Windows/Linux clients disclose recipients before sharing; on Windows/Linux a run without text checks connection without sending a screen frame. See `clients/README.md` for their persisted per-recipient consent and `--yes` behavior.
3. Capture produces scaled JPEG frames with sequence/timestamp and coordinate mapping. Frame gating suppresses insignificant changes but permits heartbeat updates. Where supported, accessibility builds a bounded element table for the selected target; protected fields and descendants are excluded. Frame metadata, AX tables and client state keep the brain's interpretation tied to what the client actually observed.
4. Text arrives as `input.text.append`, or speech is recorded and transcribed. A request can match the local instant-command path (`instant.py`), which avoids a planner call but still uses normal safety and mode enforcement. Otherwise a task is queued/activated and sent to the planner.

### Planning, execution and feedback

5. `brain/loop.py` constructs a turn using the newest suitable frame, task, prompt, current target/element context and applicable per-app notes/history. It calls the configured provider through a common provider interface (`providers/base.py`). Decision backends (`decide/`) answer bounded questions such as risk or task completion; not every task requires the same calls.
6. The planner streams a line-oriented command language. `commands.py` parses completed lines as they arrive; a single ordered dispatcher lets planning and execution overlap without reordering effects. Commands can refer to frame pixels, normalized coordinates where supported, or accessibility element references. Coordinate mapping and freshness matter: a valid coordinate from an older frame is not automatically valid on a new desktop.
7. Each actionable command crosses deterministic rules, mode restrictions, target/focus and freshness checks, and, when applicable, the decision/risk and user-confirmation layers. The wire implementation is `server/dispatch.py` (`WireGate`, `WireSink`, `SessionBrain`); the direct CLI has a local executor. A denial, timeout, stale target, missing consent or uncertain result is not equivalent to successful execution.
8. For a WebSocket session, the brain sends `computer.commands`; the native client independently enforces its mode, target, permissions and OS-specific restrictions before posting input, using accessibility operations, or rendering an overlay. It returns `computer.command.results` with observations/errors. Confirmation requests use `confirm.request` / `confirm.reply`; a client without UI denies them.
9. The brain waits for the relevant acknowledgement and application reaction/fresh observation, reports task and timing updates, and decides whether to take another turn, request user input, complete, stop or fail. Limits such as turns, time and tokens bound work. Commands refused repeatedly can terminate a stuck run rather than looping indefinitely. Stop/disconnect cleanup cancels in-flight work and releases held inputs where appropriate.

```mermaid
sequenceDiagram
  actor User
  participant Client as Native client
  participant Brain as Session / brain
  participant Model as Planner / decider
  participant App as Target application
  User->>Client: Request + consent
  Client->>Brain: session.create; frame, metadata, text/AX
  Brain->>Model: Task + latest permitted context
  Model-->>Brain: Stream command lines
  Brain->>Brain: Parse, gate, optional risk check
  opt Approval required
    Brain->>Client: confirm.request
    Client->>User: Ask
    User-->>Client: Approve / deny
    Client-->>Brain: confirm.reply
  end
  Brain->>Client: computer.commands
  Client->>Client: Enforce local mode and target rules
  Client->>App: Execute or render guide
  Client-->>Brain: Results + updated observation
  Brain-->>Client: task.updated / say / clock.report
```

## 4. Client–brain wire contract

The canonical source is [`protocol/freefall-protocol.v1.json`](protocol/freefall-protocol.v1.json), with operational rules in [`protocol/README.md`](protocol/README.md). The default endpoint is `ws://127.0.0.1:8765/v1/session`. Remote brain access requires explicit opt-in; consult the server/config validation for current transport restrictions rather than exposing the loopback service casually.

* Text frames are JSON envelopes `{type, id, session, ts, data}`. The schema defines direction, payloads, examples and allowed fields; unknown payload fields are rejected by the contract. The schema, not a prose event list, defines exact required/optional fields.
* Binary media has a 13-byte big-endian `>BdI` header: kind (uint8), timestamp (float64), sequence (uint32). Kind 1 carries JPEG screen frames client-to-brain; kind 2 carries 24 kHz mono PCM16 input; kind 3 carries PCM16 voice output brain-to-client. PCM samples themselves are little-endian. `media.frame.meta` associates frame geometry and related metadata.
* Client-to-brain event families include session creation, text/audio, state, frame metadata, AX results/elements, command acknowledgements and nacks, confirmation replies, task actions, memory/routine registration, drawing events and Live control.
* Brain-to-client families include session creation response, command batches, labels and safety state, confirmations, task updates, speech, timing reports, errors, AX queries and Live state/transcripts/activity.
* Capability negotiation covers `ax.query`, `ax.elements`, `live`, `voice.out`, `draw`, `draw.visible` and `routines`. Drawing is fully implemented in macOS; do not infer it is implemented by Windows/Linux. A schema addition needs corresponding Python, Swift and Rust changes and tests. Breaking changes require a new protocol version/path.

## 5. Modes and control boundaries

| Mode | Intended behavior | Important boundary |
|---|---|---|
| Dry-run | Plan/report without posting actual input. | Protocol default; not the same as a guarantee that no data is sent to a configured model. |
| Background | Act on the chosen app without taking over the user's pointer. | Implementation depends on platform and target; Rust clients require Private mode. Actions unsupported by the OS backend are refused. |
| Drive | Real system mouse/keyboard control. | Requires explicit consent and permissions; Windows uses a per-run terminal prompt, while the Linux headless binary refuses it. |
| Guide | Explain, point and draw where supported, without acting. | Clients independently refuse input-posting lines even if the brain sends one. |

Full-screen versus Private is a **capture scope**, not an execution mode. In Private mode a client must fail closed if its target binding cannot be maintained. The protocol describes PID plus start-time binding where available; Wayland's selected-window portal is a documented exception because the portal does not identify the owning process. See `clients/README.md` for actual platform semantics.

## 6. Platform implementations

### macOS

`app/Sources/FreefallClient/` implements ScreenCaptureKit capture, display/mapping, AX enumeration and execution, event posting, input taps, microphone/speech, secure-field masking and overlays. `FreefallCore` provides reusable parsing, planning/mapping, safety and protocol types; `FreefallApp` owns the UI lifecycle. The app uses macOS permissions (notably screen recording, accessibility and microphone when needed), and saves provider keys in the login Keychain. Its process launcher supplies needed keys to the brain process as environment variables. The overlay/companion and draw layer are feedback surfaces, not a separate permission to inject input.

### Windows

`clients/windows/` implements screen frames, UI Automation, input/hooks, window listing and brain startup with Rust shared core. MSI packaging is under `clients/windows/packaging/`; see its README for capabilities and prerequisites. The Python direct CLI also contains Windows-specific capture/action code (`capture/displays_win.py`, `act/windows.py`, `_win32.py`); these are distinct from the Rust client.

### Linux

`clients/linux/` supports X11 and Wayland paths. On X11, capture uses root/window facilities and Private mode uses target window pixmaps; AT-SPI is restricted to the bound process. On Wayland, ScreenCast portal and PipeWire provide screen/window streams, and RemoteDesktop/GlobalShortcuts portals provide the relevant interfaces where available. Background actions use AT-SPI, not arbitrary coordinate injection. An unavailable stop monitor prevents acting modes as documented. Portal permissions and compositor support affect availability; the README explicitly notes limitations of runtime Wayland validation. AppImage packaging is provided as a build path, not a promise of a published artifact.

## 7. Brain internals

| Component | Role and key files |
|---|---|
| Session and transport | `server/__init__.py`, `server/session.py`: lifecycle, negotiated mode, receive/emit, session resources and task dispatch. `server/dispatch.py`: wire executor, gate, result tracking and frame/target checks. |
| Planner loop | `brain/loop.py`, `brain/prompt.py`, `brain/stream_guard.py`: turn context, streaming parsing, ordered dispatch, budgets and post-action feedback. |
| Command representation | `commands.py`, `types.py`, `elements.py`, `act/mapping.py`: grammar, command/element types, frame and coordinate transforms. |
| Model abstraction | `providers/base.py` and vendor adapters for OpenAI-compatible APIs, OpenAI Responses/Realtime, Anthropic, Gemini, OpenRouter, DeepSeek, Vercel and ChatGPT/Codex; adapters differ in model and image capabilities. `providers/fake.py` enables deterministic tests. |
| Decisions | `decide/base.py` plus structured, Gemini, OpenAI, local and fake implementations. The planner and decision model can be independently configured; an offline decision backend is available. |
| Safety | `safety/gate.py`, `acting.py`, `killswitch.py`, `egress.py`, `terminal.py`: policy, serialization of acting, interruption, recipient restrictions and terminal confirmation. The client adds its own enforcement. |
| Tasks and routines | `tasks/`, `server/routines.py`: task state/history and optional reviewed, client-owned reusable routines. A routine is session-registered and re-resolves targets; it is not a replay of saved raw coordinates. |
| Capture and action for direct CLI | `capture/` supplies frames, change gate, ring and display mapping; `act/` plans and executes OS events, manages focus, held inputs and interrupts. Native clients supply their own implementations in server mode. |
| Optional pointer lane | `point/` integrates Dexter over its separate wire protocol. It is disabled by default and its resulting gestures still go through safety; it requires an appropriate target context. |
| Observability | `clock.py`, `telemetry.py`, `redact.py`, `bench_live.py`: timing, local logs, error redaction and benchmarks. |

## 8. Speech and realtime Live

For push-to-talk/direct voice, `audio/sources.py`, `vad.py`, `utterance.py`, `early.py` and `stt.py` cover capture, segmentation and transcription. Partial/early transcription may overlap speech with processing; `stt_early=auto` limits early work to local speech services, while enabling it for hosted speech can cause more than one request. `audio/local_speech.py` handles optional local speech model support. The macOS client also has on-device speech and voice output implementations. Which backend is active depends on user settings and installed dependencies; local STT alone does not make the planner local.

Realtime **Live mode** (`live/`) is separate from a CLI `--live` switch. A persistent multimodal connection receives audio and screen updates, handles interruption and calls tools such as `act`, `find`, `check`, `say` and `task`. `find` prefers target accessibility and can fall back to grounding. Actions still use the gate and mode rules; coordinate use has additional grounding constraints. Gemini Live and OpenAI Realtime adapters are present, and Qwen is marked experimental; support and testing differ (see README Live section). While Live is active, screen and audio go to the selected Live provider, so consent and recipient choice matter.

## 9. Safety and privacy model

Safety is layered, not a claim that model output or a single component is trustworthy:

1. **Scope and disclosure:** explicit service selection and first-share disclosure; optional Private capture, restricted AX reads, and secure field masking/exclusion. Full-screen capture can include other windows. Configured external providers may receive frames, task text, relevant accessibility text and notes; voice services may receive audio. Review the README's “What leaves your computer” for the precise current disclosures.
2. **Untrusted output:** streamed lines are parsed into a limited grammar; malformed commands are rejected. Deterministic restrictions, recipient allowlists and target/frame checks operate independently of the planner's intentions. Workspace-local config is treated as untrusted and cannot loosen protected settings in the same way as user config.
3. **Risk and consent:** mutating actions can require a decision check or user confirmation. Deterministic deny rules and confirmation policy remain relevant even with a model risk check. A limited AX fast path exists for ordinary named text fields; see `Config.risk_fast_path` and the gate code. Only an authenticated owning app can relax certain per-session settings.
4. **Client enforcement:** OS backends verify that commands can be performed in the current mode and target; a brain command is not an unconditional OS instruction. Guide never posts input, dry-run posts none, and client errors are surfaced instead of assumed success.
5. **Stop and recovery:** Esc twice is the general emergency stop; user activity can interrupt according to mode/platform. Held input is released on stop/cleanup. Some Linux Wayland setups use a compositor-bound stop shortcut instead, as documented in `clients/README.md`. Confirmation and target loss are fail-closed where required.
6. **Local control and secrets:** POSIX control uses an owner-only socket directory; Windows uses loopback with a per-run token protected by user-profile access controls. MCP HTTP uses a bearer token. API keys are read from environment or macOS Keychain, and redaction limits accidental disclosure in errors. Authentication of a launched brain does not authenticate arbitrary hosted model endpoints.

Use `SECURITY.md` for reporting and do not treat safety checks as a substitute for reviewing sensitive actions.

## 10. Data, configuration and external dependencies

### Configuration

`config.py` merges built-in defaults, configuration files, environment variables and explicit overrides, in that order, with special handling for app-selected providers and untrusted current-directory config. `FREEFALL_<FIELD>` supplies scalar overrides; see `.env.example`, `Config`, and `freefall --help` for supported keys. Provider/model specs generally use `vendor:model`. `safety/egress.py` keeps ancillary services local when a local planner is selected unless hosted services were explicitly named; launchers can also use `--only-named-hosted`. This does not imply all possible integrations are offline.

### Local stores

The default data directory is `~/.freefall` (`Config.data_dir`, configurable). Depending on features and settings it can contain `tasks.sqlite` (tasks, notes and history), `app-notes.json`, a `catalog/` model-list cache, consent and control files, and optional run logs. `runs_dir` is separately configurable and defaults to `runs`; server session logging is off by default. `datadir.py`, `tasks/`, `app_notes.py` and `telemetry.py` define actual storage behavior. App settings, Keychain entries and OS-managed permissions can live outside that directory. `freefall doctor` inspects configuration, permissions and local storage. No central database or user-account service is defined here.

### External boundaries

* Planner, decider, Live, STT, grounding and Dexter can be separate recipients; a local planner does not automatically imply every separately configured service is local.
* ChatGPT plan integration invokes the user's existing trusted Codex CLI when selected; Freefall does not install it at runtime.
* Model catalogs, updates and installer/release downloads are separate network operations. `update.py` and `update_keys.json` implement update verification; packaging and release workflows define distribution behavior.
* Dependencies are pinned in `pyproject.toml`, the Rust workspace lockfile and packaging lock files; optional voice/local-STT extras have separate requirements.

## 11. MCP control path

```text
External MCP client -> stdio OR loopback HTTP + bearer token
  -> MCP Bridge -> local owner-protected brain control channel
  -> active Hub / Session -> same planner, gate, mode and native client
```

The exposed tools are `freefall_observe`, `freefall_run_task`, `freefall_task_status`, `freefall_tasks`, `freefall_act`, `freefall_point`, `freefall_decide`, `freefall_stop` and `freefall_set_mode`. Observe can return the latest JPEG; act and point still go through validation and safety. Task IDs are opaque: after reconnect or restart an old ID may be unknown and must not be interpreted as a newer task. The control channel reports offline or ambiguity when there is no suitable single session; it should not be treated as a general remote multi-tenant API.

## 12. Build, tests and operations

* Python: `pyproject.toml` defines the package and `freefall` entry point. `make` and `CONTRIBUTING.md` describe setup, tests, lint and coverage. `freefall doctor` is the first diagnostic for model keys, permissions, local services and data folder issues.
* macOS: `app/Package.swift` defines Swift targets and tests; `app/scripts/` contains bundle, test and end-to-end helpers. `scripts/build_dmg.sh` and related scripts package the app/brain.
* Rust: `clients/Cargo.toml` is the workspace. `make test-clients`, `make test-linux`, `make test-windows` and platform check targets are documented in `clients/README.md`; real-OS E2E tests need their documented OS services and permissions.
* Cross-language contract: `make test-protocol` checks schema agreement with Python, Swift and Rust. Fakes and fixture applications exercise boundaries without sending a real screen to a provider. They do not prove all production OS integrations or hosted model behavior.
* CI/release: `.github/workflows/ci.yml`, `codeql.yml`, `release.yml` and `scorecard.yml` define automation; `Makefile` is the authoritative list of local targets. Benchmarks and recorded results are in `BENCHMARKS.md` and `benchmarks/`; measured results are workload- and provider-specific.

## 13. How to trace or change a feature

* **A new wire event:** update the schema and examples, Python server, Swift protocol/client, Rust protocol/client, and protocol parity tests; consider capability negotiation and backward compatibility.
* **A new action:** update grammar and prompt as needed, deterministic safety rules, all applicable executors/modes, acknowledgements, stop/held-state cleanup and tests. Never rely solely on prompt instructions for safety.
* **A provider:** implement the appropriate provider/decision/live interface, configure and validate endpoints and keys, account for egress/disclosure, and test errors, streaming, cancellation and local versus hosted behavior.
* **A platform backend:** implement capture mapping, target identity, secure-field handling, execution and a reliable stop path. Test private scope, stale frames, permission loss and focus changes, not just the happy path.
* **A persistence change:** examine data-directory privacy, migration, corruption, user-visible retention and redaction; do not put secrets in task history or logs.

For detailed wire fields start at the schema; for actual runtime defaults inspect `Config` and the CLI parser. The README and platform READMEs describe supported user-facing workflows and limitations.
