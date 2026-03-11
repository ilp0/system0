# Visual Validation Service

A shared Playwright-based screenshot and rendering service that runs as a Kubernetes Deployment in the orchestra namespace. Workers POST content to the service and receive rendered output in response.

The service serves two roles: enabling visual feedback loops for tasks that produce rendered output, and acting as an integration test target during deployment validation.


## Architecture

A Node.js process with a persistent Chromium browser instance. One Chromium instance serves all concurrent workers. Each request creates a fresh browser context for isolation  - separate cookies, storage, and viewport  - without the overhead of spawning a process per request.

Deployment + ClusterIP Service in the orchestra namespace at `http://visual-validator.orchestra.svc.cluster.local:3000`.

All endpoints accept `Content-Type: application/json` and respond with the rendered content directly (PNG, PDF) or with JSON. On error, all endpoints return a JSON body `{"error": "..."}` with an appropriate HTTP status code (400 for bad input, 500 for render failures, 503 when the service is overloaded).

### Concurrency Model

The service maintains a bounded pool of browser contexts. The pool size is configurable via the `MAX_CONTEXTS` environment variable (default 10). When all contexts are in use, incoming requests queue with a configurable timeout (`QUEUE_TIMEOUT_MS`, default 30000). If a request waits longer than the queue timeout, the service responds with 503.

Each browser context is created at request start and destroyed at request end. Contexts are never reused between requests. This guarantees full isolation: no shared cookies, no shared localStorage, no leaked DOM state between workers.

If the Chromium process crashes (OOM, segfault), the service detects the disconnection, restarts the browser, and returns 503 to any in-flight requests. The Kubernetes readiness probe fails during recovery, removing the pod from the Service endpoints until the browser is healthy again.

### Request Size Limits

The service enforces a maximum request body size of 10 MB. HTML payloads larger than this should be written to a shared volume and passed by URL instead (see URL Rendering). The limit is configurable via `MAX_BODY_BYTES`.

### Timeouts

Every render operation has a hard timeout of 30 seconds (`RENDER_TIMEOUT_MS`). If the page does not reach the `networkidle` state within this window, the service captures whatever has rendered so far and returns it with a `X-Render-Timeout: true` header. The caller receives a partial screenshot rather than an error  - a blank or half-loaded page is more useful feedback than no feedback.

For the `waitMs` parameter, the total time (load + wait) must not exceed the render timeout. If `waitMs` would push past the deadline, it is clamped.


## Endpoints

### Screenshot from HTML

```
POST /screenshot
```

Renders HTML in a fresh browser context and returns a PNG.

**Request body:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `html` | string | required | HTML content to render |
| `width` | int | 1280 | Viewport width in pixels |
| `height` | int | 720 | Viewport height in pixels |
| `fullPage` | bool | true | Capture full scrollable page or just the viewport |
| `waitMs` | int | 0 | Milliseconds to wait after load before capture |
| `selector` | string | null | CSS selector to capture a specific element |
| `padding` | int | 0 | Pixels of padding around a targeted element |
| `captureConsole` | bool | false | Attach console listeners and return output |
| `device` | string | null | Playwright device preset name |
| `intercept` | object | null | Network interception rules (see Network Interception) |
| `format` | string | "png" | Output format: `"png"` or `"jpeg"` |
| `quality` | int | 90 | JPEG quality (1-100), ignored for PNG |

**Response:** The raw image bytes with `Content-Type: image/png` (or `image/jpeg`).

**Response headers:**

| Header | Condition | Value |
|--------|-----------|-------|
| `X-Render-Timeout` | Render hit the timeout | `true` |
| `X-Console-Log` | `captureConsole` was true | JSON array of log entries |
| `X-Render-Ms` | Always | Render duration in milliseconds |

**Element targeting:** When `selector` is set, the service renders the full page, locates the matching element, and clips the screenshot to its bounding box plus `padding` on all sides. If the selector matches nothing, the service returns 400 with `{"error": "selector not found: #foo"}`. If the selector matches multiple elements, the first match is used.

**Console capture format:** Each entry in the `X-Console-Log` array is:

```json
{"level": "error", "text": "Uncaught TypeError: ...", "timestamp": 1234567890}
```

Levels: `log`, `warn`, `error`, `info`. Uncaught exceptions are included as `error` entries with the full stack trace in `text`.

### URL Rendering

```
POST /screenshot/url
```

Navigates to a URL instead of injecting HTML. Same parameters as the HTML endpoint except `html` is replaced by `url`.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | string | required | URL to navigate to |

The browser navigates with `page.goto(url, {waitUntil: 'networkidle'})`. If the URL returns a non-2xx status, the service still captures the rendered error page and returns the screenshot with a `X-Http-Status` response header containing the upstream status code.

Redirects are followed automatically. The final URL after redirects is returned in a `X-Final-Url` response header.

Authentication is not supported. Workers that need to screenshot authenticated pages should fetch the HTML themselves (with their own credentials) and use the HTML endpoint.

### PDF Rendering

```
POST /pdf
```

Returns a PDF document from HTML content.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `html` | string | required | HTML content to render |
| `format` | string | "A4" | Page format: A3, A4, A5, Letter, Legal, Tabloid |
| `landscape` | bool | false | Landscape orientation |
| `printBackground` | bool | true | Include CSS background colors and images |
| `margin` | object | null | Page margins `{"top": "1cm", "right": "1cm", "bottom": "1cm", "left": "1cm"}` |
| `headerTemplate` | string | null | HTML template for the page header |
| `footerTemplate` | string | null | HTML template for the page footer |
| `displayHeaderFooter` | bool | false | Show header and footer |
| `scale` | float | 1.0 | Scale of the webpage rendering (0.1-2.0) |

**Response:** Raw PDF bytes with `Content-Type: application/pdf`.

Header and footer templates receive Playwright's built-in CSS classes for page number (`pageNumber`), total pages (`totalPages`), date, title, and URL. Workers producing multi-page reports can use these for automatic pagination.

The PDF endpoint also accepts the `url` field instead of `html`, behaving like the URL rendering endpoint but returning PDF instead of PNG.

### Comparison Mode

```
POST /compare
```

Renders two HTML documents and produces a visual comparison.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `before` | string | required | HTML content for the "before" state |
| `after` | string | required | HTML content for the "after" state |
| `width` | int | 1280 | Viewport width for both renders |
| `height` | int | 720 | Viewport height for both renders |
| `mode` | string | "diff" | Comparison mode: `"diff"`, `"side-by-side"`, `"overlay"` |
| `threshold` | float | 0.1 | Pixel diff sensitivity (0.0-1.0), lower is more sensitive |

**Modes:**

- **diff**: Produces a diff image where unchanged pixels are dimmed and changed pixels are highlighted in red. Returns PNG.
- **side-by-side**: Renders both pages and stitches them horizontally into a single image with a 2px divider. The output width is `2 * width + 2`. Returns PNG.
- **overlay**: Renders both pages, composites them at 50% opacity each. Changed areas appear as color shifts. Returns PNG.

**Response headers:**

| Header | Value |
|--------|-------|
| `X-Diff-Pixels` | Number of pixels that differ |
| `X-Diff-Percent` | Percentage of total pixels that differ |
| `X-Dimensions` | `widthxheight` of the output image |

The diff computation uses per-pixel color distance in RGB space. A pixel counts as "different" if the Euclidean distance between the before and after colors exceeds `threshold * 255 * sqrt(3)`.

If both documents render identically, `X-Diff-Pixels` is 0 and the diff image is a uniformly dimmed version of the page.

### Batch Screenshots

```
POST /screenshot/batch
```

Processes multiple screenshot requests in a single HTTP call.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `pages` | array | required | Array of screenshot request objects |
| `responseFormat` | string | "zip" | `"zip"` or `"multipart"` |

Each entry in `pages` is a full screenshot request body (same fields as the `/screenshot` endpoint). Entries may mix HTML and URL-based requests by including either `html` or `url`.

**Response (`zip`):** A zip archive with `Content-Type: application/zip`. Files are named `0.png`, `1.png`, ... in the order of the input array. If a render fails, the corresponding file is replaced with a JSON error file (`0.error.json`).

**Response (`multipart`):** A `multipart/mixed` response where each part is a PNG image (or a JSON error object for failed renders), in input order.

Pages are rendered concurrently up to `MAX_CONTEXTS`. If the batch has more pages than available contexts, they queue internally. The response is sent only after all pages have completed.

**Response headers:**

| Header | Value |
|--------|-------|
| `X-Batch-Total` | Number of pages requested |
| `X-Batch-Succeeded` | Number that rendered successfully |
| `X-Batch-Failed` | Number that failed |
| `X-Batch-Ms` | Total wall-clock time for the batch |

### Accessibility Audit

```
POST /audit/a11y
```

Renders the page and runs axe-core against the live DOM.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `html` | string | required (or `url`) | HTML content to audit |
| `url` | string | null | URL to audit (alternative to `html`) |
| `standard` | string | "wcag2aa" | Ruleset: `wcag2a`, `wcag2aa`, `wcag2aaa`, `section508`, `best-practice` |
| `include` | array | null | CSS selectors to limit the audit scope |
| `exclude` | array | null | CSS selectors to exclude from the audit |

**Response:** JSON with `Content-Type: application/json`.

```json
{
  "violations": [
    {
      "id": "color-contrast",
      "impact": "serious",
      "description": "Elements must have sufficient color contrast",
      "helpUrl": "https://dequeuniversity.com/rules/axe/4.x/color-contrast",
      "nodes": [
        {
          "html": "<p style=\"color: #777\">Low contrast text</p>",
          "target": ["p:nth-child(3)"],
          "failureSummary": "Element has insufficient color contrast of 4.48:1 (foreground: #777, background: #fff, required: 4.5:1)"
        }
      ]
    }
  ],
  "passes": 42,
  "violations_count": 3,
  "incomplete": 1,
  "inapplicable": 12,
  "timestamp": "2026-03-11T19:00:00Z",
  "standard": "wcag2aa",
  "url": "about:blank"
}
```

The `include` and `exclude` selectors are passed to axe-core's `context` parameter. Use `include` to audit only the main content area (e.g. `["#article-body"]`) and skip navigation or boilerplate that the worker did not generate.

The service injects axe-core as an inline script after the page loads. The axe-core library is bundled in the container image, not fetched at runtime.

### Combined Screenshot + Audit

```
POST /screenshot/audit
```

Runs both a screenshot and an accessibility audit in a single request on the same rendered page. Returns a multipart response: the first part is the PNG screenshot, the second part is the JSON audit report. This avoids rendering the page twice and guarantees the audit runs against exactly what was screenshotted.

Accepts all parameters from both the screenshot and audit endpoints.


## Network Interception

Any endpoint that renders content accepts an optional `intercept` object in the request body. The interception rules are applied to the browser context before the page loads.

```json
{
  "intercept": {
    "block": ["*.analytics.com", "*.ads.*", "*.tracking.*"],
    "mock": {
      "https://api.example.com/data": {
        "status": 200,
        "headers": {"Content-Type": "application/json"},
        "body": "{\"items\": [{\"name\": \"test\"}]}"
      },
      "https://api.example.com/config": {
        "status": 200,
        "body": "{\"theme\": \"dark\"}"
      }
    },
    "inject": {
      "stylesheets": [
        "https://cdn.example.com/bootstrap.min.css",
        "https://cdn.example.com/theme.css"
      ],
      "scripts": [
        "https://cdn.example.com/chart.min.js"
      ]
    }
  }
}
```

### Block Rules

URL patterns use glob matching (same syntax as Playwright's `page.route()`). Blocked requests receive an immediate abort  - no network traffic is generated for them. The service counts blocked requests and includes the total in a `X-Blocked-Requests` response header.

### Mock Rules

Each key is an exact URL. When a request matches, the service responds with the configured status code, headers, and body. Mock bodies are strings; for JSON responses, the caller must pre-serialize.

If a mock URL is also matched by a block pattern, the mock takes precedence.

### Inject Rules

Stylesheets are injected as `<link rel="stylesheet">` tags in the `<head>` before the page's own styles. This means injected styles have lower specificity than the page's inline styles but override browser defaults.

Scripts are injected as `<script>` tags at the end of `<head>`, executing before the page's body scripts. Injected scripts run in the page's global scope and can set up libraries (D3, Chart.js) that the page's own code depends on.

Injection happens by rewriting the HTML before passing it to `page.setContent()`. For URL rendering, injection uses `page.addStyleTag()` and `page.addScriptTag()` after navigation.

If an injected resource fails to load (404, timeout), the service continues with the render. The failure is logged in the console capture output if `captureConsole` is enabled.


## Device Emulation

Any endpoint that renders content accepts an optional `device` parameter. The value is a Playwright device name. The browser context is created with the device's viewport, scale factor, user agent, and touch capabilities.

Common device names: `iPhone 12`, `iPhone 14`, `iPhone 14 Pro Max`, `iPad Pro 11`, `Pixel 5`, `Pixel 7`, `Galaxy S21`, `Desktop Chrome`, `Desktop Firefox`, `Desktop Safari`.

When `device` is set alongside explicit `width`/`height`, the explicit dimensions are ignored  - the device preset takes full control of the viewport.

The device user agent string is included in a `X-User-Agent` response header so the caller can verify which device profile was applied.

For responsive testing, combine `device` with batch screenshots:

```json
{
  "pages": [
    {"html": "...", "device": "iPhone 14"},
    {"html": "...", "device": "iPad Pro 11"},
    {"html": "...", "device": "Desktop Chrome"}
  ]
}
```

This produces three screenshots in one call, each at the device's native viewport.


## Health and Metrics

### Health

```
GET /health
```

Returns 200 with `{"status": "ok"}` when the browser is connected and at least one context slot is available. Returns 503 with `{"status": "degraded", "reason": "..."}` when the browser is restarting, all context slots are occupied, or memory usage exceeds 90% of the pod limit.

The Kubernetes readiness probe should target this endpoint. Liveness probe should target a separate `/livez` endpoint that returns 200 as long as the Node.js process is running, regardless of browser state.

```
GET /livez
```

Always returns 200 with `{"alive": true}` if the process is up. Used for the liveness probe.

### Metrics

```
GET /metrics
```

Returns JSON:

```json
{
  "uptime_seconds": 3600,
  "total_requests": 245,
  "active_contexts": 3,
  "max_contexts": 10,
  "queued_requests": 0,
  "avg_render_ms": 820,
  "p95_render_ms": 2100,
  "p99_render_ms": 4500,
  "error_count": 2,
  "timeout_count": 1,
  "memory_mb": 412,
  "memory_limit_mb": 1024,
  "browser_connected": true,
  "browser_restarts": 0
}
```

All counters are since process start. Percentile calculations use a rolling window of the last 1000 requests.

The orchestrator can query this endpoint before dispatching a batch to verify the service has headroom. If `active_contexts` approaches `max_contexts` or `memory_mb` is above 80% of `memory_limit_mb`, the orchestrator should reduce `max_concurrent` or wait before dispatching workers that use visual validation.


## Resource Profile

250m-500m CPU, 512Mi-1Gi RAM per replica. A single instance handles 5-10 simultaneous workers. Scales horizontally  - each replica runs its own Chromium instance with independent browser contexts.

Memory is the primary constraint. Each browser context consumes 30-80 MB depending on page complexity. At 10 concurrent contexts with complex pages, peak memory approaches 1 GB. The `memory_limit_mb` in the metrics endpoint reflects the pod's resource limit from the container spec  - the service reads this from the cgroup memory limit at startup.

CPU is bursty: near-zero while waiting for requests, spikes during page layout and rasterization. The 250m request ensures scheduling; the 500m limit prevents a render storm from starving other pods on the node.

For clusters running more than 10 concurrent workers that use visual validation, deploy multiple replicas behind the same ClusterIP Service. Kubernetes round-robins requests across replicas. No sticky sessions or shared state are needed  - each request is fully independent.

