---
title: "Meta-Orchestrator: An Intent-Driven Development System Using Parallel AI Agents, Git Automation, and Issue-Driven Workflows"
author: "Ilpo Loikkanen"
date: "March 2026"
abstract: |
  This document is an architectural blueprint intended for AI agents. It describes a proven system for turning a single human intent into planned, implemented, tested, and merged code — using parallel AI agents orchestrated on Kubernetes, with Git issues and pull requests as the primary coordination mechanism. The system introduces an action-based model where humans trigger plan, implement, test, and merge actions in any order, with AI agents doing the work and Git serving as the communication backbone. The patterns are platform-agnostic — they work with any Git hosting platform and any AI coding agent. This whitepaper builds on the "Kubernetes Jobs as AI Agent Primitives" paper, which describes the foundational parallel execution layer.
prerequisite: |
  This system depends on an underlying parallel AI agent execution layer. The companion whitepaper "Kubernetes Jobs as AI Agent Primitives: Patterns for Orchestrating Parallel Claude Code Instances" describes the six foundational patterns: Job-as-Worker, Brief Transport via Base64, PVC Result Sharing, Python-Side Concurrency Queue, Dual-Mode Execution, and Structured Output Contract. This document assumes that layer exists and focuses on the higher-level orchestration, Git integration, and issue-driven workflow that runs on top of it.
boundary: |
  The orchestra layer (companion whitepaper) is a separate, self-contained system. It should NOT be modified to accommodate meta-orchestrator features. Instead, the meta-orchestrator extends orchestra's capabilities from the outside — by constructing job specs, pre/post scripts, and prompt templates that are passed into orchestra's existing interfaces. If the orchestra layer lacks a capability the meta-orchestrator needs (e.g. a new worker execution mode, a new brief field, or a new result format), extend orchestra's interfaces in a backwards-compatible way rather than forking or rewriting its internals. The orchestra layer must remain usable as a standalone generic orchestrator independent of the meta-orchestrator.
---

> **For AI agents:** This whitepaper is designed to be read by an AI coding agent tasked with implementing a similar meta-orchestration system. It covers the full architecture — session lifecycle, action dispatch, Git integration, issue/PR automation, webhook-driven feedback loops, and conflict resolution. Reproduce these patterns in your own implementation using whatever Git platform and AI agent runtime your user prefers.
>
> **Prerequisite — you already have orchestra:** This whitepaper assumes you have already implemented the parallel execution layer from the companion whitepaper ("Kubernetes Jobs as AI Agent Primitives"). That system — your orchestra installation — is the correct foundation. Do not rebuild it. Build the meta-orchestrator on top of it, using your orchestra's existing job spec format, worker brief encoding, result collection, and concurrency queue. Your orchestra implementation is correct; this document describes what to build next.
>
> **Important architectural boundary:** The parallel execution layer (orchestra) is a dependency, not a subsystem. Treat it as you would any external library: use its public interfaces, extend them if needed, but do not modify its internals to serve meta-orchestrator-specific needs. The meta-orchestrator sits on top of orchestra and communicates through job specs, brief payloads, and result files. All meta-orchestrator-specific logic (Git integration, issue management, PR creation, webhook handling, conflict resolution) lives in the meta-orchestrator, not in the orchestra layer.


# 1. Introduction

The companion whitepaper ("Kubernetes Jobs as AI Agent Primitives") solves the problem of running N AI agents in parallel on Kubernetes. But raw parallel execution is just a primitive. The harder problem is: how do you turn a human's intent — "improve the search performance" or "add dark mode" — into a coordinated development workflow where multiple AI agents plan, implement, test, review, and merge code?

This system — the Meta-Orchestrator — answers that question. It is an API service that:

1. Takes a single intent prompt from a human
2. Generates diverse analytical viewpoints to approach the problem from multiple angles
3. Dispatches parallel AI agents for any combination of planning, implementation, testing, and merging
4. Uses Git issues and pull requests as the primary coordination and communication mechanism
5. Supports webhook-driven feedback loops where humans interact with AI agents through issue comments
6. Produces merged, PR-ready code with full audit trail

The key insight is that **Git is not just version control — it is the coordination protocol**. Issues track what needs to be done. PRs track what was done. Comments are the feedback channel between humans and agents. Webhooks close the loop, letting the system react to human input in real time.


# 2. Core Concepts

## 2.1 Sessions

A session is the top-level container for all work related to a single intent on a single project. When a human says "improve search performance on project X," the system creates one session.

A session contains:
- **Intent** — the human's original request
- **Product metadata** — project name, type (codebase/api/web-app/docs), repo URL
- **Configuration** — profile settings (how many agents, which models, concurrency limits)
- **Viewpoints** — diverse analytical perspectives generated at session start
- **Actions** — the actual work units (plan, implement, test, merge)
- **Implementations** — the code artifacts produced by implement and merge actions
- **Git repo reference** — a cloned copy of the project repo where all branches live

Sessions are persisted as JSON files on a persistent volume. The system is stateless between restarts — session state is fully reconstructable from the JSON. Concurrent access is protected by per-session locks, and writes use atomic file rename to prevent corruption on crash.

## 2.2 Actions

Actions are the fundamental work units. The system supports six action types, and the human can trigger them in any order:

| Action | What it does | Agents | Output |
|--------|-------------|--------|--------|
| **plan** | Analyze the codebase from multiple viewpoints, identify improvements | N planning agents | Git issues with severity/consensus labels |
| **implement** | Write code to fulfill a directive | N competing agents | Branches + PRs per agent |
| **test** | Evaluate implementations from multiple viewpoints | N testing agents | Consensus findings with severity and vote counts |
| **merge** | Combine N implementation branches into one | 1 merger agent | Merged branch + PR, source PRs closed |
| **conflict_resolution** | Vote on semantic merge conflicts | N voter agents | Recommendation (prefer_a / prefer_b / custom_merge) |
| **answer** | Answer a technical question about the codebase | 1 agent | Comment on the triggering issue |

Actions have lifecycle states: `pending` → `running` → `completed` | `error` | `cancelled`.

Each action tracks its type-specific data: the directive it was given, which implementations it created or targeted, its linked Git issue number, worker outputs, and a status comment ID for live progress updates on the Git platform.

## 2.3 Implementations

An implementation represents one agent's code contribution — a branch, its commits, and optionally a PR.

Key fields: a unique ID (e.g. `impl-3-0` for action 3, agent 0), the branch name, commit SHA, a summary of the approach taken, files modified, PR number/URL/state, and accumulated test scores from test actions.

## 2.4 Viewpoints

Viewpoints are diverse analytical perspectives generated at session start. They replace the common pattern of asking one AI "what should we do?" with a structured approach: generate N different lenses (security auditor, performance engineer, accessibility specialist, end-user, etc.), then assign subsets of these viewpoints to workers in each action.

Each viewpoint has an ID, name, description, a concrete task assignment, and tags. Viewpoints are generated once per session and reused across all actions. The planner for each action selects which viewpoints are most relevant and assigns specific tasks.

## 2.5 Profiles

Profiles control the scale of each action — how many viewpoints to generate, how many agents to use for implementation/testing/planning, concurrency limits, and per-phase model selection. Predefined profiles range from `test` (3 viewpoints, 1 impl agent) through `standard` (10 viewpoints, 3 impl agents) to `exhaustive` (20 viewpoints, 5 impl agents). Users can also override individual settings.


# 3. Session Lifecycle

## 3.1 Creation

When a session is created:

1. **Apply profile** — merge the selected profile's defaults with any user overrides
2. **Generate viewpoints** — invoke an AI agent (streaming) to produce N diverse analytical viewpoints based on the intent and product metadata
3. **Initialize Git repo** — clone the project's existing repository, configure credentials, register a webhook for issue comment notifications
4. **Mark active** — session is ready for the human to dispatch actions

The repo initialization is critical: the session works directly on the project's real repository. Workers push branches to this repo. Issues and PRs are created on this repo. The webhook is registered on this repo.

## 3.2 Webhook Registration

At session creation, the system registers a webhook on the project repository listening for `issue_comment` events. The webhook URL points to the backend's webhook handler endpoint.

For repos on the same cluster, the webhook targets the internal Kubernetes service URL. For external repos (e.g. on a public Git platform), the webhook must target a publicly reachable URL. A common pattern is to expose a separate hostname that only accepts webhook endpoints (all other API paths return 403), so the webhook receiver doesn't need the same authentication as the main API.

A global webhook can also be registered at the organization level so that *any* repo in the org triggers the handler — enabling zero-config session auto-creation when someone @-mentions the bot on any repo.

## 3.3 Action Dispatch

Actions are dispatched via the REST API or triggered by webhooks. The dispatch flow:

1. **Create Action object** — assign ID, validate parameters, append to session
2. **Run in background** — the action runs as an async task with a semaphore limiting concurrent actions to prevent resource exhaustion
3. **Publish SSE events** — every state change is published to the session's event stream


# 4. The Plan Action

Planning is the discovery phase: multiple AI agents analyze the codebase from different viewpoints and propose improvements. The output is a set of Git issues ready for implementation.

## 4.1 Flow

1. **Planner phase** — an AI planner selects viewpoints and assigns concrete analysis tasks to each worker
2. **Worker phase** — N worker pods spawn (one per assignment). Each worker clones the repo, analyzes from their assigned viewpoint, and produces 1-3 suggestions with title, description, evidence, affected files, and severity
3. **Collection** — the orchestrator collects all suggestions from all workers
4. **Synthesis** — a synthesis AI deduplicates and enriches raw suggestions into structured issues. This step merges overlapping suggestions from different viewpoints, assigns severity and consensus weight, and critically: partitions file ownership to prevent merge conflicts when multiple implementations run later
5. **Issue creation** — creates Git issues for each synthesized suggestion with labels for severity and consensus level
6. **Completion comment** — posts a comment listing all created issues

## 4.2 Issue Synthesis — The Critical Step

The synthesis step prevents two common problems:

**Deduplication:** Multiple viewpoints often notice the same problem. The synthesis merges semantically similar suggestions, preserving the strongest evidence from each source and tracking how many agents agreed (consensus weight).

**File partitioning:** Each issue gets exclusive ownership of specific files via a `scope_files` field. This is the key to enabling parallel implementation — when multiple implement actions run concurrently, each agent works on different files, preventing merge conflicts. The synthesis prompt explicitly instructs the AI to create vertical slices (each issue owns its files end-to-end) rather than horizontal layers (which would create overlapping file edits).

**Capping:** Output is limited to a manageable number of issues (typically 1-5), sorted by severity. This prevents flooding the issue tracker.

## 4.3 Issue Labels

Issues are created with two label dimensions:

- **Severity:** `high` (red), `medium` (amber), `low` (green)
- **Consensus:** `high` (≥75% of agents agreed), `medium` (≥50%), `low` (<50%)

Labels are auto-created on the repo if they don't exist, with consistent colors.

## 4.4 Issue Body Format

Each issue body contains the description, evidence from workers, an implementation hint, a list of scope files (the files this issue "owns"), and metadata showing severity, consensus ratio, category, effort estimate, and which viewpoints contributed.


# 5. The Implement Action

Implementation is where AI agents write code. The system supports two modes: fresh implementation (N competing agents) and continuation (single agent iterating on feedback).

## 5.1 Fresh Implementation Flow

1. **Planner phase** — if N > 1, a planner AI generates N distinct approaches to the same directive (different angles of attack). If N = 1, the directive is passed directly to the worker, skipping the planner call entirely.
2. **Worker setup** — Implementation objects are created (one per agent) with unique branch names. Each worker gets a pre-script that clones the repo, creates or resumes a branch, and saves a `.task.md` file containing the task brief.
3. **Worker execution** — N worker pods spawn via the orchestra layer. Each implements the full directive from their assigned approach angle. Workers push commits incrementally.
4. **Worker cleanup** — a post-script commits any uncommitted work, removes the `.task.md` bookkeeping file, and pushes.
5. **Result processing** — the orchestrator collects worker outputs, updates Implementation status/summary/files.
6. **PR creation** — creates a PR for each completed implementation. The PR references the linked issue with `Closes #N`. A comment is posted on the plan issue with the PR link.

## 5.2 Branch Naming Convention

Branch names follow a deterministic pattern encoding the session, action, and worker index:

- Standard: `worker/{session_short_id}-impl-{action_number}-{worker_index}`
- Issue-linked: `worker/{session_short_id}-issue-{issue_number}-{action_number}-{worker_index}`
- Merge: `worker/{session_short_id}-merge-{action_number}-{worker_index}`

A "clean" variant (appending `-clean`) is used for PR branches after stripping bookkeeping commits.

## 5.3 Worker Pre/Post Scripts

Workers receive shell scripts that run before and after the AI agent. These scripts are constructed by the meta-orchestrator and passed to the orchestra layer via the job spec.

The **pre-script** handles Git setup: cloning the repo, creating or resuming a branch (supporting retries), and saving the task brief. The **post-script** handles cleanup: committing any uncommitted work the agent left behind, removing the task brief file in a separate commit, and pushing.

These bookkeeping commits (task brief save/remove) are later stripped when creating the PR, so the human reviewer only sees real code changes.

## 5.4 PR Creation

After all workers complete, the system creates a PR for each successful implementation:

1. **Clean branch** — cherry-picks only real commits onto a new branch, dropping bookkeeping commits
2. **Create PR** — title from agent's summary, body includes `Closes #N` for the linked issue, a summary section, and a list of files changed
3. **Comment on issue** — posts a comment on the plan issue with the PR link, branch name, and files changed
4. **Persist PR info** — stores PR number/URL/state on the Implementation object for later reference by test and merge actions

## 5.5 Continue Implementation (Feedback Loop)

When a human reviews a PR and wants changes, they can trigger a continuation:

1. Human comments on the PR (e.g. `@bot implement fix the edge case for empty queries`)
2. Webhook fires → system dispatches a continue-implement action
3. Single worker resumes on the **same branch** with the feedback appended
4. The worker receives the full PR conversation thread (title + body + all comments) as the directive, plus any test findings from previous test actions. This gives the worker complete context.
5. New commits are pushed to the existing PR
6. System posts an update comment on the issue


# 6. The Test Action

Testing dispatches N AI agents to evaluate one or more implementations from diverse viewpoints.

## 6.1 Flow

1. **Planner phase** — an AI planner selects viewpoints and assigns specific testing tasks
2. **Temp deployments** (optional) — if the repo contains a `.meta/preview.yaml` file, the system deploys isolated instances of the application (one per test worker) so agents can test against a running app rather than just reading source code. Each temp deployment gets its own Kubernetes Deployment + Service with a data volume snapshot, crash detection, and automatic cleanup.
3. **Worker phase** — N worker pods spawn. Each clones the repo, checks out the target implementation branch, and tests from their assigned viewpoint. Workers report friction points, missing capabilities, error experiences, positive surprises, and an overall satisfaction score (1-10).
4. **Consensus clustering** — all findings from all workers are grouped by semantic similarity using string comparison (threshold ~0.55). Each cluster counts how many unique agents reported the finding, producing a consensus weight.
5. **Score calculation** — test scores per implementation are calculated from weighted finding severity sums
6. **Findings comment** — a table of findings with severity and consensus counts is posted as a comment on the PR
7. **Cleanup** — temp test deployments are removed

## 6.2 Consensus Clustering

The consensus algorithm is deliberately simple: greedy clustering using string similarity. Each new finding is compared against existing cluster representatives. If similarity exceeds the threshold, it joins that cluster; otherwise it starts a new cluster.

For each cluster, the system counts unique contributing agents. Findings reported by many independent agents carry more weight than those found by only one. Clusters are sorted by consensus ratio (agent_count / total_agents) and severity weight (high=3, medium=2, low=1).

## 6.3 Severity Taxonomy

Three canonical severity levels: **high** (blocks workflow or has security implications), **medium** (degrades experience or causes friction), **low** (cosmetic or minor inconvenience). These are used consistently across planning and testing pipelines.

## 6.4 Visual Validation for Web-Based Software

For projects that produce web-based output (web apps, SPAs, sites with complex layouts), test workers should use the **visual validator service** described in the companion orchestra whitepaper. This is the shared Playwright-based screenshot service that accepts HTML/URL input and returns PNG screenshots.

Test workers evaluating web-based implementations can use this service to capture screenshots of the running application (via the temp test deployment URL), visually inspect the result (AI agents with multimodal capability can view images), and report visual regressions, layout issues, or rendering bugs as test findings. This is particularly valuable for UI-heavy changes where source code inspection alone cannot reveal problems — broken layouts, overlapping elements, incorrect styling, and responsive design issues are only visible in rendered output.

The visual validator is an orchestra-level shared service, not a meta-orchestrator component. Test workers reference it the same way any orchestra worker would — via the cluster-internal service URL documented in the orchestra whitepaper. The meta-orchestrator's role is simply to include the visual validator URL in the test worker's context when the project type is web-based.

The visual validator specification (`visual-validator.md`) is included alongside this whitepaper. It describes the full API surface — screenshot from HTML/URL, PDF rendering, visual comparison/diff mode, batch screenshots, accessibility audits, network interception/mocking, and device emulation. The meta-orchestrator system should be capable of building the visual validator itself as a stress test: use the plan → implement → test → merge workflow described in this document to implement the visual validator service from its specification. This serves as both a validation of the meta-orchestrator's capabilities and a practical way to bootstrap the visual validation infrastructure.

## 6.5 Temporary Test Deployments

When a project has `.meta/preview.yaml` (specifying port, environment variables, and optional data snapshot), the system deploys isolated instances for each test worker:

- Each worker gets its own Kubernetes Deployment + Service with the implementation's code
- An init container copies a data volume snapshot for realistic testing
- The system polls pod status for CrashLoopBackOff/restarts (crash detection) rather than blindly waiting
- TCP connectivity is verified before handing the URL to the worker
- Deployments are labeled `meta-orchestrator: temp-test` and scoped by NetworkPolicy to namespace-internal traffic only
- All temp deployments are cleaned up after testing completes


# 7. The Merge Action

Merging combines N implementation branches into a single unified branch.

## 7.1 Flow

1. **Auto-discover sources** — list open PRs on the repo, match them to session implementations. This means the human doesn't need to specify which branches to merge — the system finds all open implementation PRs automatically.
2. **Create merge Implementation** — a new Implementation object with a merge branch name
3. **Worker setup** — the pre-script clones the repo, fetches all source branches, and creates read-only worktrees for each source (so the merger agent can inspect them side-by-side without switching branches)
4. **Merger agent** — a single worker executes four phases:
   - **Phase 1: Understand** — read each implementation's code in its worktree to understand the approaches before touching anything
   - **Phase 2: Merge** — cherry-pick or merge branch by branch. Textual conflicts are resolved directly. Semantic conflicts (fundamentally incompatible approaches) are escalated to conflict resolution sub-rounds.
   - **Phase 3: Wait** — if any conflicts were escalated, poll the backend API until resolutions arrive
   - **Phase 4: Verify** — run build/tests, ensure everything works together
5. **Merge PR** — create a PR targeting the default branch, body lists all source implementations and linked issues with `Closes #N`
6. **Close source PRs** — each source implementation's PR is closed (superseded by the merge PR)
7. **Close linked issues** — each plan issue referenced by source implementations is closed with a comment linking to the merge PR

The merge agent's turns and timeout scale dynamically with the number of branches being merged.

## 7.2 Conflict Resolution Sub-Rounds

When the merger agent encounters a semantic conflict — two implementations approach the same problem differently in a way that can't be automatically resolved — it escalates:

1. The merger agent calls the backend API with details of the conflict: the conflicting files and symbols, code snippets from both implementations, and rationales for each approach
2. The system dispatches a `conflict_resolution` action with N voter agents
3. Each voter evaluates both approaches and casts a vote: `prefer_a`, `prefer_b`, or `custom_merge` (with merged code provided)
4. Votes are aggregated with confidence weighting to produce a recommendation
5. The result is stored on the parent merge action
6. The merger agent polls for the resolution and applies the winning approach

This creates a recursive pattern: the merge action spawns sub-actions that produce input for the merge to continue.

## 7.3 Post-Merge Cleanup

After a successful merge, the system creates the merge PR, closes all source implementation PRs, closes all linked plan issues with a comment pointing to the merge PR, and emits SSE events with the results. This fully closes the loop from plan → implement → merge.


# 8. The Webhook-Driven Feedback Loop

The webhook handler is the system's interface to human developers. When someone comments on an issue or PR and @-mentions the bot, the system interprets the comment and takes action.

## 8.1 Webhook Handler Architecture

The flow when a webhook arrives:

1. Verify HMAC-SHA256 signature (shared secret)
2. Extract repository, issue/PR, comment body, and commenter identity
3. Find the session that owns this repository (by matching repo URLs). If none exists, auto-create one.
4. Check that the comment @-mentions the bot and wasn't posted by the bot itself
5. Parse the command from the comment
6. Dispatch the appropriate action
7. Post an acknowledgment comment on the issue
8. Run the action in background
9. Edit the acknowledgment comment with progress updates and final results

## 8.2 Supported Commands

### `@bot plan [N] <intent>`
Triggers a plan action. The optional leading number sets the agent count (default 5, max 10). The system collects the full issue conversation thread (title + body + all comments) as context for the planners.

**Result:** Posts a comment listing all created issues with links, and a prompt to comment `@bot implement` on any issue to start.

### `@bot implement [extra instructions]`
**On an issue:** Dispatches a fresh implement action. The issue title + body + all comments become the directive. Extra instructions after the command are appended. The system also searches for matching plan suggestions to include as additional context.

**On a PR:** Dispatches a *continue* implement action on the existing branch. The full comment thread becomes feedback. Any test findings from previous test actions on this implementation are automatically appended so the worker addresses them.

**Result:** Posts a comment with a link to the created or updated PR.

### `@bot test [N] [testing notes]`
**PR only.** Finds the implementation that owns this PR and dispatches a test action. Optional leading number sets agent count. Additional text is passed as focus instructions to guide the testing viewpoints.

If used on an issue (not a PR), the bot responds with an error explaining that test only works on PRs.

**Result:** Findings table with severity and consensus counts.

### `@bot merge`
Dispatches a merge action. Auto-discovers all open PRs on the session's repo and merges them. No arguments needed.

**Result:** Link to the merge PR.

### No explicit command (LLM interpretation)
When no command keyword is detected, the system uses a fast LLM call to interpret the comment and decide what action to take. The LLM receives the issue title, body, comment history, and the user's comment. It classifies the intent as one of:

- **implement** — "build this", "code this", "make it happen"
- **test** — "test this", "evaluate", "check this PR"
- **plan** — "what should we do about...", "analyze this"
- **answer** — "how does X work?", "which files handle auth?" (dispatches a worker with full repo access to inspect the codebase)
- **respond** — conversational or doesn't need code inspection; the bot posts a direct reply

## 8.3 Session Auto-Creation

If a webhook fires for a repo that has no existing session, the system auto-creates one:

1. Check if any session's repo URL matches the webhook's repository
2. If not found, create a new session with the issue title as the intent
3. Clone the repo, initialize session state
4. Process the comment as normal

This enables a zero-config workflow: a developer can @-mention the bot on any repo's issue and the system bootstraps automatically. A per-repo lock prevents duplicate session creation from concurrent webhook deliveries.

## 8.4 Live Status Comments

When an action is triggered via webhook, the system posts an acknowledgment comment and then **edits it in place** as the action progresses. For example:

- Initial: "Implementing — 3 agents working... (0/3 done)"
- Update: "Implementing — 2/3 agents done (87s)"
- Final: "Implementation complete — PR: [link]"

This avoids flooding the issue with a separate comment for every progress update. The comment ID is persisted on the action object so it survives process restarts.

## 8.5 Deduplication and Security

**Deduplication:** Both global and per-repo webhooks may fire for the same event. The handler maintains an in-memory dedup cache keyed by comment ID with a short TTL (~30 seconds) to prevent double-processing.

**Signature verification:** Webhooks are verified using HMAC-SHA256 signatures with a shared secret. The specific header name varies by platform (e.g. `X-Hub-Signature-256`), so the handler should check whichever headers the configured platform sends. Unsigned requests from platforms that don't support signing are accepted but noted.

**Bot-loop prevention:** The handler ignores comments posted by the bot's own account(s), preventing infinite feedback loops. Multiple bot usernames can be configured for mention detection.

**Hostname restriction:** If the webhook receiver is exposed on a public hostname (for external platform webhooks), all non-webhook API paths are blocked on that hostname (return 403). This prevents the public webhook URL from being used to access the full API.


# 9. The Complete Workflow

Here is the full end-to-end flow showing how all the pieces connect:

```
Human creates session: "improve search performance" on project "my-app"
  → Session created, repo cloned, webhook registered
  → 10 viewpoints generated (Security Auditor, Performance Engineer, UX Researcher, ...)
  → Session ready

Human triggers plan (via API or @bot comment):
  @bot plan improve search performance

  → 5 plan workers analyze the codebase from assigned viewpoints
  → Workers produce raw suggestions
  → Synthesis deduplicates, partitions files, creates 3 Git issues:
      Issue #1: "Add search result caching" [severity: high] [consensus: medium]
      Issue #2: "Optimize database queries" [severity: high] [consensus: high]
      Issue #3: "Add autocomplete" [severity: medium] [consensus: low]
  → Bot comments: "Plan complete — 3 suggestions. Comment @bot implement on any issue to start."

Human comments on Issue #1:
  @bot implement

  → 1 implement agent works on Issue #1
  → Agent creates branch, writes caching middleware, pushes commits
  → PR #10 created: "Add search result caching" (Closes #1)
  → Bot comments on Issue #1: "PR created: #10"

Human comments on Issue #2:
  @bot implement use PostgreSQL GIN indices

  → 1 implement agent works on Issue #2 with extra context
  → PR #11 created: "Optimize database queries" (Closes #2)

Human reviews PR #10, wants changes:
  @bot implement also cache the autocomplete endpoint

  → Continue-implement on same branch with feedback
  → New commits pushed to PR #10

Human tests PR #11:
  @bot test 5 focus on query performance under load

  → 5 test agents evaluate the implementation
  → Consensus findings posted as comment on PR #11

Human triggers merge:
  @bot merge

  → Merger agent discovers 2 open PRs (#10, #11)
  → Creates worktrees for both branches, merges sequentially
  → (If semantic conflict: spawns conflict resolution sub-round with N voters)
  → Merge PR #13 created (Closes #1, Closes #2)
  → Source PRs #10, #11 closed
  → Issues #1, #2 closed with "Resolved in merge PR: #13"
```


# 10. Git Integration

## 10.1 Platform Abstraction

The system uses a Git platform client abstraction that supports multiple platforms. The client provides operations for: creating/listing/updating pull requests, creating/closing issues, commenting on issues and PRs, editing comments, managing labels, reading/writing files in repos, registering webhooks, and listing repositories.

Platform selection can be automatic based on URL pattern or explicitly configured via environment variable. Each platform may have different API conventions (REST paths, authentication schemes, webhook header names), but the client abstraction normalizes these differences behind a single interface.

## 10.2 Credential Management

Git credentials are stored in `~/.git-credentials` (Git credential store format), never embedded in clone URLs or environment variables. The system configures `git credential.helper = store` and writes credentials on startup. For multi-platform support (e.g. internal Git server + external platform), multiple credential entries are appended to the same file.

## 10.3 Clean Branches for PRs

Implementation workers produce bookkeeping commits (saving/removing the `.task.md` file). Before creating a PR, these are stripped by cherry-picking only real commits onto a new `{branch}-clean` branch. This ensures the human reviewer sees only meaningful code changes.

## 10.4 API Resilience

All Git platform API calls use exponential backoff for rate-limit (429) and server errors (5xx). List operations (PRs, repos, comments) are paginated to prevent silent truncation. The default branch is resolved dynamically from the API or repo metadata, never hardcoded.


# 11. Event System

The system uses Server-Sent Events (SSE) for real-time updates. Every action state change, worker completion, planner output, and error is published as an event.

## 11.1 Event Bus

The event bus provides per-session pub/sub using asyncio queues. Clients subscribe to a session and receive all events for that session. Dead subscribers (full queues) are automatically pruned.

Key event types:
- `session_ready` — viewpoints generated, repo cloned
- `action_created` / `action_completed` — action lifecycle
- `planner_started` / `planner_token` / `planner_completed` — AI planner progress with streaming tokens
- `worker_completed` — individual worker finished (with completed/total counts)
- `pr_created` — PR created for an implementation
- `error` — something failed

## 11.2 Stream Watcher

Worker pods write incremental output to `.stream` files on the shared result volume. A stream watcher tails these files and publishes their content as SSE events, giving real-time visibility into what each worker is doing while it's still running.


# 12. Recovery and Resilience

## 12.1 Startup Recovery

When the backend restarts, it scans all sessions for actions stuck in `running` state (indicating the process was killed mid-action) and marks them as `error` with an appropriate message. This prevents the system from appearing to have running actions that will never complete.

## 12.2 Concurrent State Access

Session state is protected by per-session asyncio locks. A context manager pattern acquires the lock, loads the session from disk, yields it for mutation, and saves it back on exit. This prevents race conditions when multiple actions or webhooks modify the same session simultaneously.

## 12.3 Atomic Writes

Session JSON is written via a temporary file + atomic rename. This prevents file corruption if the process crashes mid-write.


# 13. Kubernetes Deployment

The backend runs as a single-replica Deployment in a dedicated namespace (shared with the orchestra layer). Key infrastructure components:

## 13.1 Backend Pod

- **Init container** — busybox running `chown -R 1000:1000` on all volume mounts, since HostPath volumes are root-owned but the app runs as non-root (UID 1000)
- **Main container** — the FastAPI backend with startup/liveness/readiness probes on `/api/health`. Resources: 250m-1000m CPU, 768Mi-2Gi RAM.
- **Log rotator sidecar** — an Alpine container that hourly rotates the structured JSON log file and cleans up logs older than 7 days
- **Volumes** — sessions (persistent), results (shared with orchestra), repos (temp clones), AI credentials (secret), logs (emptyDir + persistent)

## 13.2 Resource Quota

The namespace should have a ResourceQuota limiting total pods, jobs, CPU, and RAM. Example: 20 pods, 30 jobs, 12 CPU, 16Gi RAM. This prevents runaway actions from exhausting cluster resources.

## 13.3 Network Policies

Four policies:
- **Backend ingress** — allow traffic from the ingress controller (for API access) and from the Git platform namespace (for webhooks), restricted to the API port
- **Backend egress** — allow HTTPS (AI API calls), DNS, Kubernetes API, and Git platform ports
- **Preview ingress** — preview deployments accept traffic from the ingress controller only, on common web ports
- **Temp test ingress** — temp test deployments accept traffic from within the namespace only (worker pods testing against them)

## 13.4 Secrets

Required secrets:
- **Git platform token** — API token for repo operations (PRs, issues, comments, webhooks)
- **AI credentials** — authentication for the AI agent runtime
- **Webhook secret** — shared secret for HMAC signature verification (optional but recommended)
- **External platform credentials** — if supporting repos on multiple platforms, additional user/token pairs per platform


# 14. REST API Reference

## Core
- `GET /api/health` — health check
- `GET /api/profiles` — list available profiles

## Projects
- `GET /api/projects` — list all known projects
- `GET /api/projects/{name}` — project info with sessions
- `POST /api/projects/register` — register external project by repo URL
- `GET /api/projects/{name}/enrollment` — enrollment status
- `POST /api/projects/{name}/enroll/analyze` — analyze project for enrollment
- `POST /api/projects/{name}/enroll` — write .meta/ config into repo

## Sessions
- `GET /api/sessions` — list all sessions
- `POST /api/sessions` — create session (intent, product, config, project_name)
- `GET /api/sessions/{id}` — full session state
- `DELETE /api/sessions/{id}` — delete session
- `PATCH /api/sessions/{id}/config` — update session config
- `GET /api/sessions/{id}/events` — SSE event stream
- `POST /api/sessions/{id}/stop` — cancel running session

## Actions
- `POST /api/sessions/{id}/actions/plan` — trigger plan (n_agents, focus, model)
- `POST /api/sessions/{id}/actions/implement` — trigger implement (n_agents, directive, continue_impl_id, feedback, issue_number, worker_mode)
- `POST /api/sessions/{id}/actions/batch-implement` — batch multiple implement actions
- `POST /api/sessions/{id}/actions/test` — trigger test (target_impl_ids, n_agents, focus)
- `POST /api/sessions/{id}/actions/merge` — trigger merge (source_impl_ids or auto-discover)
- `GET /api/sessions/{id}/actions/{aid}` — action detail
- `POST /api/sessions/{id}/actions/{aid}/cancel` — cancel running action
- `POST /api/sessions/{id}/actions/{aid}/retry` — retry failed/cancelled action
- `PATCH /api/sessions/{id}/actions/archive-done` — bulk-archive completed actions
- `POST /api/sessions/{id}/conflict-resolution` — create conflict resolution sub-round

## Data
- `GET /api/sessions/{id}/implementations` — list implementations
- `GET /api/sessions/{id}/viewpoints` — get viewpoints
- `GET /api/sessions/{id}/findings` — consensus findings (severity, limit params)
- `GET /api/sessions/{id}/outcomes` — outcomes
- `GET /api/sessions/{id}/git-log` — git log (limit param)
- `GET /api/sessions/{id}/implementations/{iid}/diff` — branch diff
- `GET /api/sessions/{id}/streams` — worker stream files (incremental offsets)

## Workers & Pods
- `GET /api/pods` — list worker pods (job prefix filter)
- `GET /api/pods/{name}/logs` — pod logs (tail param)
- `GET /api/pods/{name}/logs/stream` — stream pod logs via SSE
- `WS /api/sessions/{id}/workers/{wid}/pty` — interactive PTY terminal via WebSocket

## Webhooks
- `POST /api/webhooks/git` — Git platform webhook handler (issue_comment events)
- `POST /api/webhooks/preview-ready` — preview deployment status callback


# 15. Implementation Checklist

If you are an AI agent tasked with building this system, here is the implementation order:

### Phase 1: Foundation
Build the state models, persistence layer, event bus, and Git platform integration. The parallel execution layer (orchestra) should already exist from the companion whitepaper.

1. **State models** — Session, Action, Implementation, ConsensusFinding, ConflictResolution with JSON serialization, per-session locking, atomic writes
2. **Event bus** — SSE pub/sub with per-session queue distribution
3. **Git platform client** — abstraction layer supporting create/list/update PRs, create/close issues, comment, labels, webhooks, file read/write, paginated list operations, exponential backoff
4. **Credential management** — Git credential store configuration for one or more platforms

### Phase 2: Core Actions
Build each action type, starting with plan (produces issues) and implement (consumes issues, produces PRs).

5. **AI wrapper** — invoke your AI agent CLI with streaming output, extract structured JSON from potentially markdown-fenced responses
6. **Viewpoint generation** — prompt that produces N diverse analytical perspectives
7. **Plan action** — viewpoint assignment → parallel workers → suggestion extraction → synthesis (with file partitioning) → issue creation with labels
8. **Implement action** — approach generation → parallel workers with pre/post scripts → clean branch creation → PR creation → issue commenting
9. **Test action** — viewpoint assignment → parallel workers → consensus clustering → score calculation → findings comment on PR
10. **Merge action** — PR discovery → single agent with worktrees → merge PR creation → source PR closure → issue closure

### Phase 3: Feedback Loop
Build the webhook handler and iterative workflows that let humans interact through issue comments.

11. **Webhook handler** — signature verification, command parsing (`@bot plan/implement/test/merge`), session auto-creation, action dispatch, live status comments
12. **Continue implementation** — feedback-driven single-agent iteration on existing branches
13. **Conflict resolution** — N-voter sub-rounds for semantic merge conflicts
14. **Answer action** — single-worker Q&A with repo access, comment result on issue
15. **LLM comment interpretation** — fallback for unstructured @-mentions

### Phase 4: Infrastructure
Build the operational layer.

16. **Recovery** — startup scan for stuck actions
17. **Stream watcher** — tail worker output files and publish as SSE events
18. **Profiles** — configuration presets with per-phase model defaults
19. **Temp test deployments** — per-worker isolated instances with crash detection (if applicable to the project type)
20. **Kubernetes manifests** — deployment, service, resource quota, network policies, health probes

### Key Design Decisions
- **Orchestra is a dependency, not a subsystem** — the parallel execution layer must remain a standalone, generic orchestrator. Never modify orchestra internals to serve meta-orchestrator needs. Instead, extend orchestra's interfaces (job spec fields, brief format, worker modes) in a backwards-compatible way, and keep all higher-level logic (Git, issues, PRs, webhooks, conflict resolution) in the meta-orchestrator. The meta-orchestrator communicates with orchestra exclusively through job specs, pre/post scripts, prompt templates, and result files.
- **Git issues are the source of truth for planned work** — not the session JSON. The session tracks what actions were taken; issues track what needs doing.
- **PRs are the artifact of implementation** — every implementation produces a PR. Merge produces a PR. The PR trail is the audit log.
- **Webhooks close the loop** — humans interact through issue/PR comments, not through a separate UI. The Git platform *is* the UI.
- **File partitioning in plan synthesis prevents merge conflicts** — each issue gets exclusive file ownership via scope_files, so parallel implementations don't step on each other.
- **Clean branches strip bookkeeping** — the PR that humans review should only contain real code changes, not task-brief management.
- **Status comments are edited in place** — one comment tracks progress from start to finish, not a flood of separate comments.
- **Session auto-creation enables zero-config adoption** — @-mention the bot on any repo and the system bootstraps.


# 16. Self-Validation: The Stress Test Bot and Supervisor

The meta-orchestrator should be validated by using itself to build real software. The visual validator service (described in `meta-orchestrator-visual-validator-extension.md`, shipped alongside this whitepaper) serves as the canonical stress test target — the meta-orchestrator should be able to plan, implement, test, and merge the visual validator from its specification using its own workflows.

## 16.1 The Stress Test Bot

A stress test bot runs as a separate process (typically a Kubernetes CronJob) that drives the meta-orchestrator through its Git-based interface — the same @-mention commands that a human would use. The bot:

1. **Observes repo state** — queries the Git platform API to build a snapshot: open issues, open PRs, recent comments, in-flight implementations, file tree
2. **Decides what to do** — an AI agent evaluates the snapshot against a persistent roadmap and decides which issues to implement, which to close, whether to trigger a merge, or whether to create a new issue with a plan intent. This decision engine uses hard rules (cooldown timers, max in-flight limits, merge thresholds) plus LLM judgment for triage.
3. **Executes via comments** — posts `@bot implement`, `@bot plan N <intent>`, or `@bot merge` as comments on issues, exactly as a human would. The meta-orchestrator's webhook handler processes these identically to human commands.
4. **Manages merge lifecycle** — when enough implementation PRs accumulate (configurable threshold), the bot triggers a merge. It also auto-merges completed merge PRs via the Git platform API, handling conflicts by attempting branch updates first.
5. **Maintains a roadmap** — a persistent markdown file tracking what has been done, what's in progress, and what to do next. The roadmap is updated each run by the decision LLM, providing continuity across runs.

The bot runs on a configurable schedule (e.g. every 15 minutes) with cooldown enforcement to prevent overwhelming the system. It operates purely through the Git platform API and webhook-driven interface — it has no direct access to the meta-orchestrator's internal API. This ensures the stress test validates the exact same code path that human users exercise.

Configuration controls:
- Target repositories (owner/repo pairs)
- Bot mention name and account username
- Max concurrent plans, implementations, and open PRs
- Minimum cooldown between actions
- Merge threshold (how many impl PRs before auto-triggering merge)
- Number of plan agents
- AI model for the decision engine

## 16.2 The Supervisor: A Direct-Editor Claude Instance

Before the stress test bot begins its autonomous loop, a **supervisor** should be deployed — a direct-editor Claude Code instance (running interactively or in a tmux session) with full access to the meta-orchestrator's codebase, logs, Kubernetes resources, and Git platform.

The supervisor's role is to monitor the health and correctness of the meta-orchestrator itself during the stress test:

1. **Health monitoring** — watches the meta-orchestrator's API health endpoint, pod status, and structured logs for errors, stuck actions, or resource exhaustion
2. **Diagnosis** — when the system gets stuck (actions stay in `running` indefinitely, workers fail repeatedly, webhooks stop firing, PRs aren't being created), the supervisor inspects logs, session JSON, K8s pod state, and Git platform state to diagnose the root cause
3. **Self-repair** — the supervisor has direct edit access to the meta-orchestrator's source code. When it identifies a bug or design flaw that's causing the system to fail under stress, it fixes it directly — edits the code, rebuilds the container, and redeploys. This is the meta-orchestrator fixing itself.
4. **Regression prevention** — after fixing an issue, the supervisor can verify that the fix resolves the problem by observing subsequent stress bot cycles

The supervisor should be launched first, given time to verify the system is healthy, and then the stress bot is started. The supervisor continues running throughout the stress test, acting as a safety net.

This creates a three-layer architecture:
- **Layer 1: Meta-orchestrator** — the system under test, processing webhook-driven actions
- **Layer 2: Stress bot** — an autonomous client exercising the system through its public interface (Git comments)
- **Layer 3: Supervisor** — a direct-access Claude instance watching the system and fixing it when it breaks

The stress test is successful when the meta-orchestrator can build the visual validator service end-to-end — from plan to merged PR — without the supervisor needing to intervene. If the supervisor does intervene, the fixes it makes improve the system's robustness for future runs.

---

*Written by Ilpo Loikkanen with AI assistance.*
