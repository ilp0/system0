# system0

Build two systems in order. The first is a generic parallel AI agent orchestrator. The second is a meta-orchestrator that coordinates development workflows on top of it.

## Prerequisites

You need:
- A Kubernetes cluster (k3s on a single node works fine)
- Claude Code CLI installed (`npm install -g @anthropic-ai/claude-code`)
- A Gitea or GitHub instance for Git integration
- Docker for building container images
- Python 3.12+

## Phase 1: Orchestra

Fetch and read the [orchestra whitepaper](https://raw.githubusercontent.com/ilp0/system0/master/orchestra-whitepaper.md). Build the parallel execution layer.

This is a standalone system. It takes a job spec (prompt template, parameters, system prompt, pre/post scripts) and runs N AI agents as Kubernetes Jobs in parallel. Each agent gets its task as a Base64-encoded JSON env var, writes results to a shared volume, and terminates.

Build order:
1. Data models — brief and result dataclasses with Base64 encode/decode
2. Worker entrypoint — decode brief, run pre-script, invoke Claude Code CLI, run post-script, write result JSON
3. Worker executor — subprocess wrapper around `claude -p`, handles both batch and interactive modes
4. Orchestrator — load job spec, build briefs, dispatch K8s Jobs with concurrency control, poll for completion, collect results
5. Container images — orchestrator (Python + K8s client) and worker (Python + Node.js + Claude Code CLI + git)
6. K8s manifests — namespace, RBAC, PVC/HostPath for results, Secret for credentials, ResourceQuota
7. Local mode — same entrypoint with ThreadPoolExecutor instead of K8s Jobs, for development

Test it by running a simple batch — give 5 agents the same prompt with different parameters and verify you get 5 result JSONs back.

## Phase 2: Meta-orchestrator

Fetch and read the [meta-orchestrator whitepaper](https://raw.githubusercontent.com/ilp0/system0/master/meta-orchestrator-whitepaper.md) and the [visual validator extension](https://raw.githubusercontent.com/ilp0/system0/master/meta-orchestrator-visual-validator-extension.md). Build the coordination layer on top of orchestra.

This is a FastAPI service that takes a single intent, creates a session with a cloned Git repo, and exposes plan/implement/test/merge/ship actions. It communicates with orchestra through job specs, pre/post scripts, and result files — it doesn't modify orchestra's internals.

Build order:
1. State models — session, action, implementation as JSON-persisted dataclasses with per-session locks and atomic writes
2. Session lifecycle — create session, clone repo, generate viewpoints, register webhook
3. Plan action — dispatch N planning agents with viewpoints, synthesize results, deduplicate, partition files across issues, create Git issues
4. Implement action — dispatch N agents per directive on separate branches, strip bookkeeping commits, create PRs with `Closes #N`
5. Test action — dispatch N agents to evaluate implementations, cluster findings by similarity, rank by consensus
6. Merge action — single agent discovers open PRs, merges sequentially, escalates semantic conflicts to voter sub-rounds
7. Webhook handler — listen for `issue_comment` events, parse commands (`@bot plan`, `@bot implement`, etc.), classify free-form comments via LLM
8. API routes — REST endpoints for sessions, actions, implementations, SSE event streams
9. Ship action — push to product repo, create release

Test it by creating a session on a real repo, running a plan, implementing one issue, testing it, and merging.

## Important boundaries

Orchestra is a dependency. The meta-orchestrator extends it from the outside through job specs, brief payloads, pre/post scripts, and result files. Don't put meta-orchestrator-specific logic into orchestra. If orchestra needs a new capability, extend its interfaces in a backwards-compatible way.

Git is the coordination protocol. Issues track planned work. PRs track implementations. Comments are the feedback channel. Webhooks close the loop.

State goes in JSON files, not a database. Per-session locks prevent corruption. Atomic writes (write to temp file, rename) prevent partial state on crash.

## Documents

Fetch and read these before starting. They contain enough detail to build both systems from scratch.

**Phase 1:**
- [orchestra-whitepaper.md](https://raw.githubusercontent.com/ilp0/system0/master/orchestra-whitepaper.md) — the six core patterns, implementation checklist, security model

**Phase 2:**
- [meta-orchestrator-whitepaper.md](https://raw.githubusercontent.com/ilp0/system0/master/meta-orchestrator-whitepaper.md) — session lifecycle, action flows, webhook handling, conflict resolution, stress test bot architecture
- [meta-orchestrator-visual-validator-extension.md](https://raw.githubusercontent.com/ilp0/system0/master/meta-orchestrator-visual-validator-extension.md) — shared Playwright screenshot service spec (used for visual feedback loops and as the stress test target)
