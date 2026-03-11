---
title: "Kubernetes Jobs as AI Agent Primitives: Patterns for Orchestrating Parallel Claude Code Instances"
author: "Ilpo Loikkanen"
date: "February 2026"
abstract: |
  This document is an architectural brief intended for AI agents. It describes a proven pattern for orchestrating parallel AI coding agents on Kubernetes, providing enough detail for an agent to implement a similar system on a new cluster. Code examples are illustrative  - not exhaustive source  - and focus on the patterns and interfaces that matter for reproduction. The architecture treats Kubernetes Jobs as the fundamental primitive for AI agent execution: each agent runs as a short-lived Job, receives its task as a Base64-encoded JSON payload via environment variable, writes structured results to a shared persistent volume, and is governed by a Python-side concurrency queue. Two production implementations validate the pattern: a generic bulk job orchestrator and a domain-specific vulnerability scanner with severity-based resource budgets and a multi-tier fallback chain.
---

> **For AI agents:** This whitepaper is designed to be read by an AI coding agent tasked with setting up a similar orchestration environment on a Kubernetes cluster. It describes the architecture, key patterns, data flow, interfaces, and design trade-offs  - everything you need to implement this system. Code snippets are examples showing the shape of each component, not complete source files. Focus on the patterns and reproduce them in your own implementation.

# 1. Introduction

AI coding agents  - programs that invoke large language models with tool access to write code, execute commands, and produce structured output  - are practical computational units. Anthropic's Claude Code CLI, for example, can analyze repositories, generate project scaffolds, write and execute test scripts, and return JSON results, all driven by a single prompt.

When the task is "run this analysis on 50 different inputs," the problem shifts from AI to infrastructure: how to dispatch, schedule, isolate, and collect results from many agent instances running in parallel. Traditional approaches  - thread pools, task queues like Celery, or serverless functions  - each impose trade-offs around isolation, resource management, and failure handling.

Kubernetes Jobs offer a natural fit. Each Job runs a single pod to completion, provides resource limits, handles timeouts via `activeDeadlineSeconds`, and cleans up after itself with TTL controllers. The K8s scheduler handles bin-packing onto available nodes. The Job abstraction maps directly to the agent execution model: one task in, one result out, then terminate.

This paper describes an architecture built on this insight, validated through two implementations:

1. **Orchestra**  - a generic orchestrator that runs N Claude Code instances in parallel, each with the same prompt template but different parameters, producing JSON results or file artifacts.

2. **Pentest**  - a domain-specific vulnerability scanner that uses the same patterns to dispatch AI agents for CVE testing, with severity-based resource budgets, a fallback chain for graceful degradation, and a reusable solution framework.

The patterns are hardware-agnostic  - they work on a single-node k3s cluster or a multi-node production environment. Adjust resource quotas and concurrency limits to match your cluster.


# 2. Architecture

The core architecture is shared between both implementations. Six patterns form the foundation.

## 2.1 Job-as-Worker

Each unit of work  - one prompt with one set of parameters  - maps to exactly one Kubernetes Job. The Job spec is configured for single-attempt execution:

```yaml
backoffLimit: 0            # No retries  - fail fast
activeDeadlineSeconds: 660 # Hard timeout (task timeout + 60s buffer)
ttlSecondsAfterFinished: 600  # Auto-delete 10 minutes after completion
restartPolicy: Never       # Pod does not restart on failure
```

This configuration ensures deterministic behavior: each agent runs once, succeeds or fails, and the orchestrator observes the outcome. There are no retry loops, no zombie pods, and no accumulation of completed Jobs.

The Job container runs a Python entrypoint that decodes its task, invokes the Claude Code CLI, parses the output, and writes a result file. The container image includes Python 3.12, Node.js (Claude Code's runtime), and the Claude Code CLI itself.

## 2.2 Brief Transport via Base64 Environment Variables

Each worker receives its task specification  - called a "brief"  - as a Base64-encoded JSON string in an environment variable (`WORKER_BRIEF_B64` in the generic orchestrator, `CVE_BRIEF_B64` in the pentest scanner).

```python
@dataclass
class WorkerBrief:
    job_id: str
    worker_id: str
    prompt: str          # Fully rendered prompt
    params: dict         # Original parameters for reference
    model: str = "sonnet"
    max_turns: int = 20
    timeout_seconds: int = 600

    def encode(self) -> str:
        return base64.b64encode(json.dumps(asdict(self)).encode()).decode()

    @classmethod
    def decode(cls, b64: str) -> WorkerBrief:
        return cls(**json.loads(base64.b64decode(b64)))
```

This approach has several advantages over alternatives:

- **vs. ConfigMaps:** No extra API call to create and clean up a ConfigMap per worker. The brief is atomic with the Job spec.
- **vs. command-line arguments:** No shell escaping issues. No CLI length limits. Prompts can contain arbitrary characters.
- **vs. shared filesystem:** No coordination needed  - the brief is available immediately when the pod starts.

The trade-off is a size limit (environment variables are typically capped at ~1 MB in Linux), which is more than sufficient for prompt payloads.

### Extensibility via `params`

The `params` dict is the primary extension point for domain-specific data. The core brief fields (`job_id`, `worker_id`, `prompt`, `model`, `max_turns`, `timeout_seconds`) are fixed infrastructure  - they control how the worker runs. The `params` dict carries what the worker works on: repository URLs, branch names, issue numbers, scope files, credentials references, deployment URLs, or any other context the worker entrypoint needs to extract.

Higher-level systems that build on the orchestrator should pass all domain-specific payload through `params` rather than adding fields to `WorkerBrief` itself. The worker entrypoint reads `brief.params["repo_url"]` or `brief.params["issue_number"]` as needed. This keeps the orchestrator's brief format stable while allowing arbitrarily rich task specifications.

## 2.3 PVC Result Sharing

Workers write structured JSON results to a shared persistent volume. The orchestrator reads from the same volume after polling confirms job completion.

Two result layouts are supported:

```
# Flat layout (default)  - JSON-only results
results/{job_id}/w-0000.json
results/{job_id}/w-0001.json

# Artifacts layout  - JSON + generated files
results/{job_id}/w-0000/result.json
results/{job_id}/w-0000/src/main.py
results/{job_id}/w-0000/README.md
```

In artifacts mode, Claude Code runs in the worker's dedicated subdirectory. Any files it creates (code, documentation, configs) are preserved alongside the result JSON and catalogued by scanning the workspace after execution.

On single-node clusters, HostPath volumes can be used instead of true PVCs for simplicity  - no network storage to configure, and both the orchestrator and worker pods access the same filesystem. Multi-node deployments should use a proper PVC with a shared storage class.

### Incremental Output: `.stream` Files

The result JSON is written once at the end of execution. For real-time visibility into running workers, the worker entrypoint can also write incremental output to a `.stream` file alongside the result:

```
results/{job_id}/w-0000.stream    # Incremental text, appended during execution
results/{job_id}/w-0000.json      # Final structured result
```

The stream file is an append-only text log of the worker's progress  - diagnostic messages, intermediate outputs, or raw agent output. The orchestrator (or a separate watcher process) can tail these files during execution and surface them to clients via SSE or polling. The stream file has no required format; it exists purely for observability and is not parsed by the orchestrator.

This convention is optional. Workers that don't write stream files produce only the final result JSON  - no behavior changes.

## 2.4 Python-Side Concurrency Queue

Concurrency is managed in the orchestrator process, not by a K8s queue controller or external system:

```python
def dispatch_workers(briefs, job, job_id):
    max_concurrent = job.orchestrator.max_concurrent
    active_jobs = []

    for brief in briefs:
        while len(active_jobs) >= max_concurrent:
            active_jobs = [j for j in active_jobs if not _job_finished(j)]
            if len(active_jobs) >= max_concurrent:
                time.sleep(poll_interval)

        job_name = _create_worker_job(brief, job)
        active_jobs.append(job_name)
```

The orchestrator maintains a list of active K8s Job names and polls their status via the K8s API. When a slot opens (a Job completes or fails), the next brief is dispatched.

This is deliberately simpler than deploying a dedicated queue controller (like the K8s Job queue or Kueue). When the concurrency ceiling is known and moderate, the Python loop is sufficient and introduces no additional infrastructure.

## 2.5 Dual-Mode Execution

Both systems support two execution modes from the same codebase:

- **K8s mode** (production): Dispatches K8s Jobs, polls via the Kubernetes API, reads results from PVC.
- **Local mode** (development): Runs workers as local subprocesses via `ThreadPoolExecutor`, reads results from the local filesystem.

This is enabled by lazy-loading the Kubernetes client:

```python
_k8s_loaded = False

def _load_k8s():
    global _k8s_loaded, batch_v1, core_v1
    if _k8s_loaded:
        return
    from kubernetes import client, config
    try:
        config.load_incluster_config()
    except config.ConfigException:
        config.load_kube_config()
    # ...
    _k8s_loaded = True
```

Local mode uses the same brief encoding, the same entrypoint script, and writes to the same result directory structure. The only difference is process isolation: subprocesses vs. pods.

## 2.6 Worker Execution Modes

Workers support two execution modes, controlled by a `worker_mode` field on the brief:

- **Batch mode** (default)  - the worker runs headlessly: pre-script → AI agent → post-script → result JSON. No human interaction. This is the standard fire-and-forget model for parallel execution.
- **Interactive mode**  - the worker runs the AI agent inside a persistent terminal session (e.g. tmux). The agent is still automated, but the terminal is accessible for live observation or manual intervention. The worker pod stays running until the agent completes or the session is explicitly closed.

Interactive mode is useful for debugging (attaching to a running agent to inspect its state), for tasks that may require human guidance mid-execution, or for higher-level systems that expose terminal access to their users via WebSocket or PTY forwarding.

The worker entrypoint checks the mode and adjusts its execution path. In batch mode, it captures stdout/stderr and writes the result. In interactive mode, it spawns the agent in a terminal multiplexer and writes the result when the session ends. The brief format, result format, and pre/post script behavior are identical in both modes  - only the agent invocation wrapper changes.

## 2.7 Structured Output Contract

All workers must produce valid JSON output. The Claude Code CLI is invoked with `--output-format json`, which wraps the agent's response in a structured envelope:

```json
{"type": "result", "result": "...agent output..."}
```

The worker entrypoint extracts the result text and attempts to parse it as JSON. If parsing succeeds, the structured data is preserved in the result file. If parsing fails, the raw text is stored instead. This makes the system resilient to agents that produce valid-but-unexpected output formats.


# 3. Implementation: Generic Orchestrator

The generic orchestrator (Orchestra) applies these patterns to arbitrary bulk tasks.

## 3.1 Job Specification

Tasks are defined in YAML with a prompt template and parameter list:

```yaml
name: summarize-repos
prompt_template: |
  Analyze the repository at {repo_url}.
  Output JSON: {"repo": "...", "summary": "...", "tech_stack": [...]}

parameters:
  - repo_url: "https://github.com/example/repo1"
  - repo_url: "https://github.com/example/repo2"
  - repo_url: "https://github.com/example/repo3"

worker:
  model: sonnet
  max_turns: 20
  timeout_seconds: 600
  artifacts: false
  system_prompt: cfg/prompts/default.md  # optional: loaded as system instruction
  pre_script: |                          # optional: shell script run before the AI agent
    echo "setting up workspace"
  post_script: |                         # optional: shell script run after the AI agent
    echo "cleaning up"

orchestrator:
  max_concurrent: 5
  max_total: 50
```

The `JobSpec` dataclass renders prompts via simple string substitution (`{key}` → value), creates one `WorkerBrief` per parameter set, and passes them to the dispatch loop.

### System Prompt

The optional `system_prompt` field points to a markdown file loaded as a system instruction for the AI agent CLI. This is the primary mechanism for separating reusable workflow context from per-task prompts. The prompt template describes *what* the worker should do; the system prompt describes *how* the worker should work  - available tools, conventions, APIs it can call, output format expectations.

For example, a system prompt might document a visual validation API endpoint, Git conventions for commit messages, or instructions for how to report structured findings. Multiple job specs can reference the same system prompt file, keeping shared instructions DRY while allowing each job to have a unique prompt template.

The system prompt is loaded at dispatch time and passed to the AI agent CLI via its system instruction flag. It composes with the prompt template  - the agent sees both, with the system prompt providing background context and the prompt template providing the specific task.

### Pre/Post Scripts

The optional `pre_script` and `post_script` fields contain shell commands that the worker entrypoint executes before and after the AI agent invocation. These scripts run in the same container as the agent, with access to the same filesystem and environment variables.

**Pre-scripts** set up the worker's environment: cloning repositories, creating branches, writing configuration files, downloading dependencies, or preparing test data. The pre-script runs after the brief is decoded but before the AI agent starts.

**Post-scripts** handle cleanup and finalization: committing uncommitted work, pushing branches, removing temporary files, or running post-processing on the agent's output. The post-script runs after the AI agent exits (regardless of success or failure) but before the result JSON is written.

Both scripts receive the decoded brief fields as environment variables (e.g. `WORKER_ID`, `JOB_ID`) and can access the worker's `params` dict values. If a pre-script fails (non-zero exit), the worker skips the AI agent invocation and records an error. If a post-script fails, the error is recorded but the agent's output is still preserved.

Pre/post scripts are the primary integration point for higher-level systems that build on the orchestrator. A system that manages Git branches, for example, constructs pre-scripts that clone repos and create branches, and post-scripts that commit and push  - passing these through the job spec without modifying the orchestrator itself.

## 3.2 Report Aggregation

After all workers complete (or timeout), the orchestrator collects results and generates an aggregate report:

```json
{
  "job_id": "summarize-repos-1708534200",
  "total_workers": 3,
  "succeeded": 2,
  "failed": 0,
  "timed_out": 1,
  "total_artifacts": 0,
  "results": [...]
}
```

Each worker result includes status (`success`, `error`, `timeout`), duration, parsed output, and artifact paths if applicable.

## 3.3 Artifacts Mode

When `worker.artifacts: true`, each worker's Claude Code instance runs in a dedicated workspace directory. The agent can create files  - source code, documentation, configuration  - which are preserved on the PVC. After execution, the entrypoint scans the workspace and records all created file paths in the result:

```python
def _scan_artifacts(workspace: Path) -> list[str]:
    artifacts = []
    for f in sorted(workspace.rglob("*")):
        if f.is_file() and f.name != "result.json":
            artifacts.append(str(f.relative_to(workspace)))
    return artifacts
```

This enables use cases like generating multiple project scaffolds in parallel, where the output is not just JSON but complete directory structures.

## 3.4 Visual Validation Service

For tasks that produce visual output  - HTML pages, styled documents, complex layouts  - workers can use a shared screenshot service to verify rendering without requiring per-worker browser installations.

The visual-validator runs as a Kubernetes Deployment in the orchestra namespace: a single Node.js process with a persistent Chromium browser instance managed by Playwright. Workers POST HTML content to the service and receive a PNG screenshot in response:

```
POST http://visual-validator.orchestra.svc.cluster.local:3000/screenshot
Content-Type: application/json

{"html": "<html>...</html>", "width": 1280, "height": 720, "fullPage": true}
```

Each request creates a fresh browser context for isolation, renders the HTML, captures the screenshot, and closes the context. The service accepts optional parameters for viewport dimensions, full-page capture, and post-load wait time.

The intended workflow is a visual feedback loop: generate HTML output, screenshot it, view the result (Claude Code agents can see images), identify rendering issues, fix them, and re-screenshot. Workers reference the service via a system prompt (`cfg/prompts/visual-work.md`) that documents the screenshot API and the validation workflow.

The service is lightweight (250m-500m CPU, 512Mi-1Gi RAM) and shared across all concurrent workers rather than bundled per-worker, keeping resource overhead minimal.

### Practical considerations

Visual validation adds significant time to each worker's execution. The screenshot-view-iterate loop consumes conversation turns and wall clock time that would otherwise go to content generation. In practice, this means workers using visual validation need higher `max_turns` (8-12 vs 5) and longer `timeout_seconds` (300-480 vs 120) compared to text-only workers.

Embedding the full visual validation workflow  - including an HTML template with inline CSS  - directly in the prompt template inflates the payload and leaves less context budget for the actual task. The more effective pattern is to keep the prompt template focused on content requirements and reference the visual workflow via `system_prompt` in the job spec, which loads it as a separate system instruction.

For tasks where the visual output is inline SVG within markdown (rather than full HTML pages), visual validation is often unnecessary. Providing explicit style constraints in the prompt  - color palette, simple shapes, `viewBox` attributes  - produces correct SVGs without the overhead of a screenshot loop. Visual validation is most valuable for layout-heavy work: multi-component HTML pages, CSS-dependent designs, or responsive layouts where rendering behavior is hard to predict from markup alone.

### Extended API surface

The visual validator's full API extends well beyond basic screenshots  - URL-based rendering, PDF generation, visual comparison/diff mode, batch screenshots, accessibility audits (axe-core), network interception/mocking, and device emulation are all part of its specification. Higher-level systems that build on the orchestrator (e.g. automated test pipelines that screenshot deployed previews, or accessibility audit passes) can use these extended endpoints by passing the appropriate payloads.

This whitepaper deliberately does not document the full visual validator API. The screenshot endpoint described above is the core interface that orchestra workers need. The extended capabilities are a concern of whatever system builds on top of orchestra  - it should carry its own visual validator specification and reference the service by its cluster-internal URL. The orchestra layer provides the shared infrastructure (the Deployment, the Service, the browser pool); higher layers decide which endpoints to use and how to interpret the results.

## 3.5 Inline SVG Generation

Workers can produce markdown content with embedded SVG diagrams when the prompt includes explicit visual constraints. This requires no special infrastructure  - no screenshot service, no browser  - just clear instructions in the prompt template:

- A color palette matching the target rendering context (e.g. dark theme hex values for backgrounds, text, accents, borders)
- Shape vocabulary (boxes, arrows, labels  - no complex gradients or filters)
- Sizing rules (`viewBox` attribute, no fixed `width`/`height`, let CSS handle responsive scaling)
- Placement rules (SVGs go directly in the markdown, not inside code fences)

The rendering frontend handles SVG passthrough: when the markdown parser encounters a line starting with an SVG open tag, it buffers lines until the closing tag and emits the raw SVG wrapped in a container div for CSS styling. This is simpler and more reliable than attempting to render SVGs through a markdown-to-HTML pipeline that would escape the angle brackets.

In the article generation job, approximately 7 of 20 styles received SVG hints in their parameters. Of the 20 generated articles, 17 included at least one SVG diagram  - some styles produced them without explicit prompting. The SVGs consistently used the specified dark-theme palette and rendered correctly without visual validation iteration.


# 4. Implementation: Domain-Specific Orchestrator

The pentest scanner demonstrates how the same patterns adapt to a specialized domain with richer requirements.

## 4.1 Seven-Phase Workflow

The scanner executes a structured sequence:

1. **Static checks**  - In-process Python checks for OWASP Top 10 issues (injection, misconfiguration, data exposure, authentication weaknesses).
2. **Fingerprinting**  - Detect technologies and versions from HTTP headers and HTML patterns.
3. **CVE database lookup**  - Query a local SQLite database (synced from NVD and CISA KEV feeds) for CVEs matching the detected stack.
4. **Agent dispatch**  - Create one K8s Job per CVE, up to 50 total.
5. **DoS agent dispatch**  - Separate queue for denial-of-service CVEs with lower concurrency (max 2 concurrent).
6. **Job polling**  - Wait for all agents to complete or timeout.
7. **Report generation**  - Aggregate static findings and agent results into JSON and HTML reports, with optional AI-powered translation.

Phases 1–3 run in-process in the orchestrator pod. Phase 4 onward uses the Job-as-Worker pattern.

## 4.2 Severity-Based Resource Budgets

Unlike the generic orchestrator's uniform worker config, the pentest scanner allocates resources proportional to CVE severity:

| Severity | Max Turns | Timeout |
|----------|-----------|---------|
| Critical | 40        | 900s    |
| High     | 30        | 600s    |
| Medium   | 20        | 450s    |
| Low      | 10        | 300s    |

A critical CVE (especially one on the CISA Known Exploited Vulnerabilities list) gets 4x the interaction budget of a low-severity issue. This reflects the reality that confirming critical vulnerabilities often requires more complex exploit chains and environment setup.

The budget is applied per-agent at dispatch time:

```python
max_turns, timeout_secs = _get_severity_limits(brief.severity, token_limits)
```

## 4.3 Domain-Specific Brief

The `CveBrief` dataclass carries vulnerability-specific context that a generic `WorkerBrief` would not:

```python
@dataclass
class CveBrief:
    cve_id: str
    description: str
    severity: str
    target: str
    detected_vendor: str
    detected_product: str
    detected_version: str
    is_cisa_kev: bool          # On CISA Known Exploited list
    affected_versions: str
    is_dos: bool               # Denial-of-service CVE
    cvss_score: Optional[float]
```

This allows the AI agent to make informed decisions about testing approach, severity assessment, and remediation recommendations.

## 4.4 Fallback Chain

When the primary AI agent (Claude Code) fails or is unavailable, agents degrade through a chain of progressively simpler tools:

1. **Nuclei**  - Run the CVE-specific template from ProjectDiscovery's database.
2. **Searchsploit**  - Check ExploitDB for known exploits matching the CVE ID or product/version.
3. **Nmap NSE**  - Run vulnerability detection scripts against the target host and port.
4. **Version match**  - Report a low-confidence finding based solely on detected version falling within the affected range.

Each tier reduces confidence but maintains coverage. A scan with no API access still produces findings  - just with lower confidence ratings.

```python
def run_fallback(brief: CveBrief) -> Dict:
    result = _try_nuclei(brief)
    if result: return result

    result = _try_searchsploit(brief)
    if result: return result

    result = _try_nmap(brief)
    if result: return result

    return _version_match_only(brief)
```

## 4.5 Solution Reusability

AI agents create self-contained Python test scripts saved to a solutions PVC:

```
solutions/<CVE-ID>/
  test.py              # Reads TARGET env var, outputs JSON
  vulnerable_env.py    # Starts a vulnerable test server on :9001
  patched_env.py       # Starts a patched test server on :9002
  meta.json            # Metadata (severity, tools, validated flag)
```

Once created and validated (tested against both vulnerable and patched environments), these scripts can be re-executed against any target as standalone K8s Jobs  - no AI agent required. This amortizes the cost of AI-driven test creation: the first scan pays the AI cost, subsequent scans reuse the solution at near-zero marginal cost.


# 5. Patterns and Trade-offs

## 5.1 HostPath vs. True PVC

On single-node clusters, HostPath volumes are simpler than provisioning a storage class. The trade-off is non-portability: migrating to a multi-node cluster requires switching to a real PVC or network storage. For single-node deployments, this is an acceptable simplification.

## 5.2 Python Queue vs. K8s Queue Controller

K8s ecosystem offers queue controllers like Kueue for managing Job admission. We use a Python-side loop instead because:

- No additional CRDs or controllers to install and maintain.
- The orchestrator already holds all the state it needs (list of briefs, active job names).
- Concurrency ceiling is known and moderate.

The trade-off is that the orchestrator pod must remain running for the duration of the batch. If it crashes, in-flight workers continue but new dispatches stop. For short-lived batches (minutes to low hours), this is acceptable.

## 5.3 No Helm, No Operators

Both systems use raw K8s manifests  - no Helm charts, no custom operators. For deployments with a small number of resource types per project, the abstraction overhead of Helm is unnecessary. Manifests are applied directly with `kubectl apply`.

## 5.4 Init Container for Permissions

Worker pods run as non-root (UID 1000) for security, but HostPath volumes are owned by root. An init container (`busybox:latest`, 50m CPU, 32Mi RAM) runs `chown -R 1000:1000 /app/results` before the main container starts. This is simpler than configuring `fsGroup` in the pod security context, which has inconsistent behavior across storage backends.

## 5.5 Nested Session Detection

Claude Code detects when it's running inside another Claude Code session via the `CLAUDECODE` and `CLAUDE_CODE_ENTRYPOINT` environment variables. Since the orchestrator itself may run under Claude Code, workers must clear these variables to avoid the nested session check:

```python
env = {k: v for k, v in os.environ.items()
       if k not in ("CLAUDECODE", "CLAUDE_CODE_ENTRYPOINT")}
```

This is a practical detail that any system spawning Claude Code subprocesses must handle.

## 5.6 Failure Handling and Observability

Workers fail  - model refusals, context window overflows, malformed output, timeouts. The system treats failure as a first-class result rather than an exceptional condition.

**Application-level failures.** Each worker writes a result JSON regardless of outcome. The `status` field is one of `success`, `error`, or `timeout`. On failure, the `error` field captures the failure reason and `raw_output` preserves whatever the agent produced before failure. The worker entrypoint wraps the entire Claude Code invocation in a try/except and always writes a result file:

```python
try:
    output = invoke_claude(brief)
    result = parse_output(output)
    status = "success"
except TimeoutError:
    status = "timeout"
except Exception as e:
    status = "error"
    error = str(e)
finally:
    write_result(brief, status, output, error)
```

**K8s-level failures.** Jobs that exceed `activeDeadlineSeconds` are terminated by the kubelet. OOMKilled pods are recorded as failed Jobs. The orchestrator polls job status via the K8s API and records whether each Job succeeded or failed independently of the application-level result. This distinguishes between "the agent ran but produced bad output" (application error with result file) and "the pod was killed" (K8s-level failure, no result file).

**Aggregate reporting.** The orchestrator's report includes counts of successes, failures, and timeouts, making batch outcomes visible at a glance. A batch of 50 workers that produces 47 successes and 3 errors is immediately apparent from the report summary without inspecting individual result files.

**Log retention.** Worker container logs capture the full execution trace: brief decoding, Claude Code invocation, output parsing, and result writing. These logs persist for the lifetime of the pod, governed by `ttlSecondsAfterFinished` (default 600 seconds). For longer retention, standard cluster-level log aggregation (Fluentd, Loki, or cloud provider logging) applies without modification  - the workers are ordinary pods with structured log output.

## 5.7 Worker-to-Orchestrator Callbacks

The default data flow is one-directional: the orchestrator dispatches a worker, the worker writes a result file, the orchestrator reads it after completion. This works for most use cases but breaks down when a worker needs input from the orchestrator mid-execution.

The callback pattern adds a reverse channel: the worker makes HTTP requests to the orchestrator's API during execution to report intermediate state or request decisions.

For this to work, the orchestrator must expose an internal API endpoint reachable from worker pods. In Kubernetes, this is typically a ClusterIP Service in the same namespace. The orchestrator's service URL is passed to the worker via `params` (e.g. `params.callback_url`). The worker's AI agent  - or its pre/post scripts  - can then POST to this URL.

Use cases for callbacks:
- **Conflict escalation**  - a worker encounters a situation it cannot resolve autonomously and requests a decision from the orchestrator, which may dispatch additional workers to vote on the resolution
- **Progress reporting**  - structured progress updates beyond what `.stream` files provide (e.g. "merged 3 of 5 branches")
- **Resource requests**  - a worker discovers it needs additional context (another branch, a file from another worker's output) and asks the orchestrator to provide it

The callback endpoint should be authenticated (even within the cluster) to prevent rogue pods from injecting state. A simple approach is a per-job HMAC token passed in the brief and verified by the orchestrator.

The orchestrator remains the authority. Workers request; the orchestrator decides. This preserves the unidirectional control flow (orchestrator → worker) while adding a narrow feedback channel (worker → orchestrator) for cases that genuinely need it.

## 5.8 Orchestrator as a Long-Running Service

The base architecture describes the orchestrator as a CLI-invoked batch tool: define a job spec, run the orchestrator, collect results, exit. But the same patterns work when the orchestrator is embedded in a long-running API service that accepts job requests over HTTP.

Key considerations for this mode:

**Concurrent job management.** A long-running service handles multiple job dispatches simultaneously. Each dispatch runs in its own async task or thread with its own active-jobs list. A semaphore or similar mechanism limits total concurrent dispatches to prevent resource exhaustion.

**Result routing.** When multiple jobs run concurrently, the orchestrator must route results back to the correct caller. The `job_id` in the result directory provides this naturally  - each caller reads from its own job's result path.

**Lifecycle decoupling.** In CLI mode, the orchestrator process lives exactly as long as the batch. In service mode, the process outlives any individual job. This means cleanup (removing old results, pruning finished job tracking) becomes a background concern rather than happening at exit.

**Subprocess invocation.** The simplest integration is to invoke the orchestrator as a subprocess from the API service, passing the job spec as a file or stdin. This keeps the orchestrator's code unchanged  - the service is a thin wrapper that translates HTTP requests into subprocess calls and streams results back. More tightly integrated services can import the orchestrator's dispatch logic as a library, but the subprocess approach preserves a clean boundary.

**State persistence.** A service that restarts should detect jobs that were in-flight at crash time. Workers dispatched before the restart continue running on the cluster. On startup, the service scans for active K8s Jobs matching its naming convention, reconciles them against its persisted state, and resumes polling or marks them as interrupted.


# 6. Security and Isolation

AI coding agents execute arbitrary code  - shell commands, file I/O, network requests. When running many agents in parallel, isolation matters. There are two layers available, and they complement each other.

## 6.1 Tool-Level Sandboxing

Claude Code includes a built-in sandbox using OS-level primitives: bubblewrap (bwrap) on Linux, Seatbelt on macOS. It enforces filesystem isolation (read/write restricted to the working directory) and network isolation (traffic routed through a proxy with domain allowlists). This applies to all commands and subprocesses the agent spawns.

This is effective for interactive use and single-agent sessions. It restricts what the agent can access and where it can connect.

## 6.2 What Kubernetes Adds

K8s container isolation operates at a different level. Each worker pod gets:

- **Its own filesystem**  - immutable image, writes only to explicitly mounted volumes.
- **Cgroup resource limits**  - hard caps on CPU and memory per pod. A runaway agent gets OOMKilled rather than starving its siblings.
- **Network namespace**  - separate network stack. NetworkPolicies restrict egress at the CNI level, independent of the application.
- **Process namespace**  - no visibility into other pods.
- **Non-root execution**  - UID 1000, dropped capabilities, optional `readOnlyRootFilesystem`.

The tool sandbox handles access control (what files and domains). K8s handles resource control (how much CPU, memory, time) and cross-agent isolation (each agent in its own container).

## 6.3 Layered Controls

In this architecture, both layers run together. The Claude Code sandbox restricts the agent's filesystem and network access within the container. K8s enforces resource limits, timeouts, and pod-level isolation around it.

Additional K8s-level controls:

- **`activeDeadlineSeconds`**  - hard timeout enforced by the kubelet.
- **`backoffLimit: 0`**  - no retries on failure.
- **TTL cleanup**  - completed pods are garbage collected.
- **RBAC scoping**  - worker service accounts have minimal permissions.
- **Results volume as the only shared surface**  - the sole communication channel between agent and orchestrator is a mounted volume with a known file schema.


# 7. Resource Management

Three mechanisms prevent resource exhaustion:

**K8s ResourceQuotas** cap namespace-level consumption. Set limits on max pods, max jobs, total CPU, and total RAM appropriate to your cluster's capacity. This prevents any single job batch from starving other workloads.

**Per-worker resource limits** ensure no single agent can starve others. Set CPU and RAM requests/limits per worker pod based on the agent's practical requirements. Claude Code agents are primarily I/O-bound (waiting on API calls), so CPU requirements are modest  - RAM is the more common constraint.

**Severity-based budgets** prevent low-priority tasks from consuming excessive time. A low-severity CVE gets a shorter timeout than a critical one. This is enforced at both the subprocess level (Python `timeout` parameter) and the K8s level (`activeDeadlineSeconds`).

The orchestrator's `max_concurrent` setting is the primary lever. Calculate your concurrency ceiling as: available cluster RAM minus system overhead, divided by per-worker RAM limit. Leave headroom for the orchestrator pod and system services.


# 8. Implementation Checklist

If you are an AI agent tasked with building this system, here is the minimal set of components to implement:

1. **Data models**  - Define brief and result dataclasses with Base64 encode/decode methods. Keep core fields minimal; use `params` dict for domain-specific extensions.
2. **Worker entrypoint**  - Python script that decodes the brief from env var, runs pre-script (if any), invokes Claude Code CLI with `--output-format json --dangerously-skip-permissions`, runs post-script (if any), parses output, writes result JSON to the results directory. Optionally writes a `.stream` file during execution for real-time observability. Handle success, error, and timeout cases.
3. **Worker executor**  - Subprocess wrapper around `claude -p`. Clear `CLAUDECODE` and `CLAUDE_CODE_ENTRYPOINT` env vars. Extract result from Claude's JSON envelope. Support both batch mode (headless) and interactive mode (terminal multiplexer).
4. **Orchestrator**  - Load job spec (including system_prompt, pre/post scripts), build briefs, dispatch K8s Jobs with concurrency control (poll active jobs, wait for slots), poll for completion, collect results, generate aggregate report.
5. **Container images**  - Orchestrator image (Python + pyyaml + kubernetes client). Worker image (Python + Node.js + Claude Code CLI + git). Both based on Python 3.12 slim.
6. **K8s manifests**  - Namespace, RBAC (service account that can create/get/delete Jobs), PVC or HostPath for results, Secret for Claude credentials, ResourceQuota.
7. **Job YAML template**  - `backoffLimit: 0`, `ttlSecondsAfterFinished: 600`, `activeDeadlineSeconds: timeout + 60`, `restartPolicy: Never`.
8. **Local mode**  - Optional but valuable for development. Same entrypoint, `ThreadPoolExecutor` instead of K8s Jobs, local filesystem instead of PVC.
9. **Visual validation** (optional)  - A shared Playwright-based screenshot service (Deployment + Service) that workers can POST HTML to and receive PNG screenshots. Enables visual feedback loops for tasks producing HTML/SVG output. Reference via `system_prompt` in the job spec.
10. **Callback endpoint** (optional)  - If higher-level systems need workers to report intermediate state or request decisions mid-execution, expose an internal API endpoint via ClusterIP Service. Pass the URL through `params.callback_url`. Authenticate with a per-job token.

The patterns are not specific to Claude Code or vulnerability scanning. Any system that needs to run many AI agent instances in parallel  - code review, content generation, data analysis, test generation  - can apply the same architecture. Adapt the brief dataclass, the worker entrypoint, and the orchestrator's dispatch logic to your domain. The K8s Job is the right primitive.

The orchestrator is designed to be composable. Higher-level systems can build on it by constructing job specs with pre/post scripts, system prompts, and `params` payloads  - using orchestra's existing interfaces without modifying its internals. The pre/post scripts, system prompt, worker modes, stream files, and callback patterns described in this document are all extension points that keep the orchestrator generic while enabling arbitrarily complex workflows on top.

---

*Written by Ilpo Loikkanen with AI assistance. The ideas are mine; the tooling helped express them.*
