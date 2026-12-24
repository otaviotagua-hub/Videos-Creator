# Videos Creator — Core Engine Architecture

## Objective

Build a cloud-first production control plane operated from a mobile browser. The phone is the control surface; rendering and model inference run on remote workers only when a job requires them.

## Phase 1 boundary

This phase establishes the repository layout, API process, runtime configuration, health endpoints, and development conventions. It does not connect paid GPU services, social networks, databases, or model providers yet.

## Components

- Dashboard: future mobile-first web client.
- Core API: FastAPI service that validates requests and coordinates work.
- Agent layer: future planning, scripting, scene breakdown, continuity, and quality-review agents.
- Job queue: future asynchronous dispatch; never render inside an API request.
- Media workers: future ComfyUI, Blender, speech, Remotion, and FFmpeg adapters.
- Storage: future object storage for source assets, intermediate files, and final renders.
- Database: future project, episode, asset, and job metadata.
- Observability: structured logs, job state, usage, and failure tracking.

## Suggested layout

- backend/app/core: settings and shared infrastructure.
- backend/app/api: versioned HTTP routes (next phase).
- backend/app/agents: agent contracts and orchestration (later).
- backend/app/jobs: job models and queue adapters (later).
- backend/app/integrations: ComfyUI, Blender, TTS, and renderer adapters (later).
- backend/tests: automated tests.
- docs: architecture and operating instructions.
- workflows: versioned workflow definitions.

## Cloud-first execution

1. Dashboard submits a small request to the Core API.
2. API validates it and records a job (persistent job storage comes later).
3. Queue dispatches the job to the appropriate worker.
4. Worker runs the selected model or rendering tool.
5. Outputs are stored in object storage; status is returned to the API.
6. Dashboard displays progress and approved outputs.

The API must remain responsive. Generation and rendering must not run synchronously inside HTTP request handlers.

## Security

- Never commit .env files, API keys, access tokens, service-role keys, private keys, or signed URLs.
- Store deployment secrets in the hosting provider secret manager.
- Use least-privilege credentials for each integration.
- Keep generated media private until an explicit sharing or publishing action.
- Validate uploads, file types, sizes, and ownership before processing.
- Require explicit human approval before publishing externally.

## Next phases

- Phase 2: database schema, authentication, object-storage abstraction, and job persistence.
- Phase 3: queue and worker contract.
- Phase 4: agent interfaces and workflow planning.
- Phase 5: media adapters and rendering pipeline.
- Phase 6: mobile dashboard, monitoring, and approval flow.
