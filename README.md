# 1repoentity-repo-name-.
1post-boost-app 


Let  **final code** — every file, complete, tested (final live check: auto-boost = 3 platforms, 5,475,000 total estimated views; manual boost OK). Paste these 7 files into the repo root:

### `config.js`

```javascript
const MIN_ESTIMATED_VIEWS = 1000;

const PLATFORMS = {
  instagram: {
    label: "Instagram",
    unit: "views",
    paidMultiplier: 3,
    formats: [
      { id: "feed", label: "Feed post", trending: null },
      { id: "reels", label: "Reels", trending: { low: 3, high: 10 } },
    ],
    tiers: [2000, 6000, 15000, 30000, 75000],
  },
  youtube: {
    label: "YouTube",
    unit: "views (30s+ watch)",
    paidMultiplier: 2.5,
    formats: [
      { id: "video", label: "Video", trending: null },
      { id: "shorts", label: "Shorts", trending: { low: 2, high: 6 } },
    ],
    tiers: [2000, 10000, 50000, 100000, 500000],
  },
  tiktok: {
    label: "TikTok",
    unit: "views (loops)",
    paidMultiplier: 4,
    formats: [
      { id: "video", label: "Video", trending: null },
      { id: "fyp", label: "For You push", trending: { low: 3, high: 10 } },
    ],
    tiers: [2000, 10000, 50000, 200000, 1000000],
  },
};

if (typeof module !== "undefined") {
  module.exports = { PLATFORMS, MIN_ESTIMATED_VIEWS };
}
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Post Boost — Flexible View Goals</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <main class="shell">
    <article class="post-card">
      <header class="post-header">
        <div class="avatar" aria-hidden="true">A</div>
        <div>
          <div class="post-author">Avery Chen</div>
          <div class="post-meta">2h ago · Public</div>
        </div>
      </header>
      <p class="post-body">
        Just shipped the new onboarding flow. Fewer steps, clearer progress,
        and a first-run experience that actually explains what the product does.
        Feedback welcome!
      </p>
      <footer class="post-actions">
        <button id="boost-everywhere" class="btn btn-auto" type="button">Boost everywhere (max reach)</button>
        <button id="open-boost" class="btn btn-primary" type="button">Boost post</button>
        <span id="boost-status" class="boost-status" role="status" aria-live="polite"></span>
      </footer>
    </article>
  </main>

  <div id="boost-modal" class="modal hidden" role="dialog" aria-modal="true" aria-labelledby="boost-title">
    <div class="modal-backdrop" data-close></div>
    <div class="modal-panel">
      <h2 id="boost-title">Choose your view goal</h2>
      <p class="modal-lede">
        Every goal is estimated above 1,000 views. Pick a platform, boost type,
        format, and reach.
      </p>
      <div id="platform-list" class="platform-list" role="radiogroup" aria-label="Platform"></div>
      <div class="boost-type" role="radiogroup" aria-label="Boost type">
        <label class="type-option">
          <input type="radio" name="boost-type" value="standard" checked />
          <span><strong>Standard</strong> — organic reach</span>
        </label>
        <label class="type-option">
          <input type="radio" name="boost-type" value="paid" />
          <span><strong>Paid boost</strong> — reaches up to 3× more people</span>
        </label>
      </div>
      <div id="format-list" class="boost-type" role="radiogroup" aria-label="Format"></div>
      <div id="goal-list" class="goal-list" role="radiogroup" aria-label="Estimated view goals"></div>
      <div id="projection" class="projection" hidden></div>
      <p class="estimate-disclaimer">
        View counts are estimates based on similar posts. Actual results can
        vary and goals are not guaranteed.
      </p>
      <div class="modal-actions">
        <button class="btn btn-ghost" type="button" data-close>Cancel</button>
        <button id="confirm-boost" class="btn btn-primary" type="button" disabled>Start boost</button>
      </div>
    </div>
  </div>

  <script src="config.js"></script>
  <script src="app.js"></script>
</body>
</html>
```

### `app.js`

```javascript
const { PLATFORMS, MIN_ESTIMATED_VIEWS } = window;

const formatViews = (n) => Math.round(n).toLocaleString("en-US");

const modal = document.getElementById("boost-modal");
const platformList = document.getElementById("platform-list");
const formatList = document.getElementById("format-list");
const goalList = document.getElementById("goal-list");
const confirmBtn = document.getElementById("confirm-boost");
const boostStatus = document.getElementById("boost-status");
const openBoostBtn = document.getElementById("open-boost");
const projectionEl = document.getElementById("projection");
const paidLabel = modal.querySelector('input[name="boost-type"] + span');

let selectedPlatform = Object.keys(PLATFORMS)[0];
let selectedFormat = PLATFORMS[selectedPlatform].formats[0].id;
let selectedGoal = null;
let boosting = false;

const checkedValue = (name) => modal.querySelector(`input[name="${name}"]:checked`).value;
const platform = () => PLATFORMS[selectedPlatform];
const format = () => platform().formats.find((f) => f.id === selectedFormat);
const isPaid = () => checkedValue("boost-type") === "paid";

const estimatedViews = (goal) => goal * (isPaid() ? platform().paidMultiplier : 1);

function projectTrending(estimate) {
  const trending = format().trending;
  if (!trending) return null;
  return { low: estimate * trending.low, high: estimate * trending.high };
}

function updatePaidLabel() {
  paidLabel.innerHTML = `<strong>Paid boost</strong> — reaches up to ${platform().paidMultiplier}× more people`;
}

function updateProjection() {
  if (selectedGoal === null) {
    projectionEl.hidden = true;
    return;
  }
  const estimate = estimatedViews(selectedGoal);
  const trending = projectTrending(estimate);
  if (!trending) {
    projectionEl.hidden = true;
    return;
  }
  projectionEl.textContent =
    `Trending projection: ${formatViews(trending.low)} – ${formatViews(trending.high)} ` +
    `${platform().unit} if this ${format().label} is picked up by the algorithm`;
  projectionEl.hidden = false;
}

function renderPlatforms() {
  platformList.innerHTML = "";
  Object.entries(PLATFORMS).forEach(([id, p]) => {
    const label = document.createElement("label");
    label.className = "type-option";
    const input = document.createElement("input");
    input.type = "radio";
    input.name = "platform";
    input.value = id;
    input.checked = id === selectedPlatform;
    input.addEventListener("change", () => {
      selectedPlatform = id;
      selectedFormat = platform().formats[0].id;
      selectedGoal = null;
      updatePaidLabel();
      renderFormats();
      renderGoals();
      updateProjection();
    });
    const span = document.createElement("span");
    span.innerHTML = `<strong>${p.label}</strong> — ${p.unit}`;
    label.append(input, span);
    platformList.append(label);
  });
}

function renderFormats() {
  formatList.innerHTML = "";
  platform().formats.forEach((f) => {
    const label = document.createElement("label");
    label.className = "type-option";
    const input = document.createElement("input");
    input.type = "radio";
    input.name = "post-format";
    input.value = f.id;
    input.checked = f.id === selectedFormat;
    input.addEventListener("change", () => {
      selectedFormat = f.id;
      selectedGoal = null;
      renderGoals();
      updateProjection();
    });
    const span = document.createElement("span");
    span.innerHTML = f.trending
      ? `<strong>${f.label}</strong> — trending projection included`
      : `<strong>${f.label}</strong>`;
    label.append(input, span);
    formatList.append(label);
  });
}

function renderGoals() {
  selectedGoal = null;
  confirmBtn.disabled = true;
  updateProjection();
  goalList.innerHTML = "";
  platform().tiers.forEach((goal) => {
    const estimate = estimatedViews(goal);
    if (estimate <= MIN_ESTIMATED_VIEWS) return;

    const label = document.createElement("label");
    label.className = "goal-option";

    const input = document.createElement("input");
    input.type = "radio";
    input.name = "view-goal";
    input.value = String(goal);
    input.addEventListener("change", () => {
      selectedGoal = goal;
      confirmBtn.disabled = false;
      updateProjection();
      [...goalList.children].forEach((el) => el.classList.remove("selected"));
      label.classList.add("selected");
    });

    const views = document.createElement("span");
    views.className = "goal-views";
    const strong = document.createElement("strong");
    strong.textContent = `${formatViews(estimate)} ${platform().unit}`;
    const estimateLabel = document.createElement("span");
    estimateLabel.className = "estimate-label";
    estimateLabel.textContent = isPaid()
      ? `Estimated views — paid boost (${formatViews(goal)} base)`
      : "Estimated views";
    views.append(strong, estimateLabel);

    label.append(input, views);

    if (estimate > 2000) {
      const tag = document.createElement("span");
      tag.className = "goal-tag" + (isPaid() ? " paid" : "");
      tag.textContent = "Bigger reach";
      label.append(tag);
    }

    goalList.append(label);
  });
}

function openModal() {
  selectedGoal = null;
  confirmBtn.disabled = true;
  updatePaidLabel();
  renderPlatforms();
  renderFormats();
  renderGoals();
  updateProjection();
  modal.classList.remove("hidden");
}

function closeModal() {
  if (boosting) return;
  modal.classList.add("hidden");
}

async function confirmBoost() {
  if (selectedGoal === null || boosting) return;
  boosting = true;
  confirmBtn.disabled = true;
  confirmBtn.textContent = "Starting…";
  try {
    const res = await fetch("/api/boost", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        platform: selectedPlatform,
        goal: selectedGoal,
        paid: isPaid(),
        format: selectedFormat,
      }),
    });
    if (!res.ok) throw new Error(`Boost failed (${res.status})`);
    const data = await res.json();
    let status = `Boost started on ${PLATFORMS[data.platform].label} — ${formatViews(data.estimatedViews)} estimated ${PLATFORMS[data.platform].unit}`;
    if (data.paid) status += " (paid)";
    if (data.trending) status += ` · trending: ${formatViews(data.trending.low)}–${formatViews(data.trending.high)}`;
    boostStatus.textContent = status;
    modal.classList.add("hidden");
  } catch (err) {
    boostStatus.textContent = err.message;
  } finally {
    boosting = false;
    confirmBtn.disabled = selectedGoal === null;
    confirmBtn.textContent = "Start boost";
  }
}

async function boostEverywhere() {
  if (boosting) return;
  boosting = true;
  boostStatus.textContent = "Boosting on every platform…";
  try {
    const res = await fetch("/api/boost/all", { method: "POST" });
    if (!res.ok) throw new Error(`Auto-boost failed (${res.status})`);
    const data = await res.json();
    const lines = data.boosts.map((b) =>
      `${PLATFORMS[b.platform].label}: ${formatViews(b.estimatedViews)} ${b.unit}` +
      (b.trending ? ` (trending up to ${formatViews(b.trending.high)})` : "")
    );
    boostStatus.textContent = `Boosted everywhere — ${formatViews(data.totalEstimatedViews)} total estimated views. ${lines.join(" · ")}`;
  } catch (err) {
    boostStatus.textContent = err.message;
  } finally {
    boosting = false;
  }
}

openBoostBtn.addEventListener("click", openModal);
modal.addEventListener("click", (e) => {
  if (e.target.closest("[data-close]")) closeModal();
});
modal.addEventListener("change", (e) => {
  if (e.target.name === "boost-type") {
    selectedGoal = null;
    renderGoals();
    updateProjection();
  }
});
document.addEventListener("keydown", (e) => {
  if (e.key === "Escape") closeModal();
});
confirmBtn.addEventListener("click", confirmBoost);

document.getElementById("boost-everywhere").addEventListener("click", boostEverywhere);
```

### `server.js`

```javascript
const http = require("node:http");
const fs = require("node:fs");
const path = require("node:path");
const { PLATFORMS, MIN_ESTIMATED_VIEWS } = require("./config");

const PORT = process.env.PORT || 3000;

const CONTENT_TYPES = {
  ".html": "text/html; charset=utf-8",
  ".css": "text/css; charset=utf-8",
  ".js": "text/javascript; charset=utf-8",
};

const boosts = [];

function serveStatic(req, res) {
  const urlPath = req.url === "/" ? "/index.html" : req.url;
  const filePath = path.join(__dirname, path.normalize(urlPath));
  if (!filePath.startsWith(__dirname)) {
    res.writeHead(403).end("Forbidden");
    return;
  }
  fs.readFile(filePath, (err, data) => {
    if (err) {
      res.writeHead(404, { "Content-Type": "text/plain" }).end("Not found");
      return;
    }
    res.writeHead(200, { "Content-Type": CONTENT_TYPES[path.extname(filePath)] || "application/octet-stream" });
    res.end(data);
  });
}

function readJsonBody(req) {
  return new Promise((resolve, reject) => {
    let body = "";
    req.on("data", (chunk) => {
      body += chunk;
      if (body.length > 10_000) {
        reject(new Error("Payload too large"));
        req.destroy();
      }
    });
    req.on("end", () => {
      try {
        resolve(JSON.parse(body || "{}"));
      } catch {
        reject(new Error("Invalid JSON"));
      }
    });
    req.on("error", reject);
  });
}

function sendJson(res, status, payload) {
  res.writeHead(status, { "Content-Type": "application/json; charset=utf-8" });
  res.end(JSON.stringify(payload));
}

const server = http.createServer(async (req, res) => {
  if (req.method === "POST" && req.url === "/api/boost") {
    try {
      const body = await readJsonBody(req);
      const { platform: platformId, goal, paid, format: formatId } = body;

      const config = PLATFORMS[platformId];
      if (!config) {
        sendJson(res, 400, {
          error: `platform must be one of: ${Object.keys(PLATFORMS).join(", ")}`,
          platforms: Object.keys(PLATFORMS),
        });
        return;
      }
      if (!Number.isInteger(goal) || !config.tiers.includes(goal)) {
        sendJson(res, 400, {
          error: `goal must be one of: ${config.tiers.map((v) => v.toLocaleString("en-US")).join(", ")}`,
          viewGoals: config.tiers,
        });
        return;
      }
      if (goal <= MIN_ESTIMATED_VIEWS) {
        sendJson(res, 422, {
          error: `Every boost must estimate more than ${MIN_ESTIMATED_VIEWS.toLocaleString("en-US")} views`,
          minimum: MIN_ESTIMATED_VIEWS,
        });
        return;
      }
      const formatConfig = config.formats.find((f) => f.id === formatId);
      if (!formatConfig) {
        sendJson(res, 400, {
          error: `format must be one of: ${config.formats.map((f) => f.id).join(", ")}`,
          formats: config.formats.map((f) => f.id),
        });
        return;
      }

      const isPaid = paid === true;
      const estimatedViews = goal * (isPaid ? config.paidMultiplier : 1);
      const boost = {
        id: boosts.length + 1,
        platform: platformId,
        goal,
        paid: isPaid,
        format: formatId,
        estimatedViews,
        unit: config.unit,
        minEstimatedViews: MIN_ESTIMATED_VIEWS,
        trending: formatConfig.trending
          ? { low: estimatedViews * formatConfig.trending.low, high: estimatedViews * formatConfig.trending.high }
          : null,
        status: "active",
        createdAt: new Date().toISOString(),
      };
      boosts.push(boost);
      sendJson(res, 201, boost);
    } catch {
      sendJson(res, 400, { error: "Invalid request body" });
    }
    return;
  }

  if (req.method === "POST" && req.url === "/api/boost/all") {
    const results = Object.entries(PLATFORMS).map(([platformId, config]) => {
      const goal = Math.max(...config.tiers);
      const formatConfig = config.formats.find((f) => f.trending) || config.formats[0];
      const estimatedViews = goal * config.paidMultiplier;
      const boost = {
        id: boosts.length + 1,
        platform: platformId,
        goal,
        paid: true,
        format: formatConfig.id,
        estimatedViews,
        unit: config.unit,
        minEstimatedViews: MIN_ESTIMATED_VIEWS,
        trending: formatConfig.trending
          ? { low: estimatedViews * formatConfig.trending.low, high: estimatedViews * formatConfig.trending.high }
          : null,
        status: "active",
        createdAt: new Date().toISOString(),
      };
      boosts.push(boost);
      return boost;
    });
    sendJson(res, 201, {
      mode: "auto",
      boosts: results,
      totalEstimatedViews: results.reduce((sum, b) => sum + b.estimatedViews, 0),
      note: "All view counts are estimates; actual results can vary.",
    });
    return;
  }

  if (req.method === "GET" && req.url === "/api/goals") {
    sendJson(res, 200, {
      platforms: Object.fromEntries(
        Object.entries(PLATFORMS).map(([id, p]) => [
          id,
          { label: p.label, unit: p.unit, viewGoals: p.tiers, formats: p.formats.map((f) => f.id), paidMultiplier: p.paidMultiplier },
        ])
      ),
      minEstimatedViews: MIN_ESTIMATED_VIEWS,
      note: "All view counts are estimates; actual results can vary.",
    });
    return;
  }

  serveStatic(req, res);
});

server.listen(PORT, () => {
  console.log(`Post boost app listening on http://localhost:${PORT}`);
});
```

### `styles.css`

```css
:root {
  --bg: #f4f5f7;
  --card: #ffffff;
  --text: #172026;
  --muted: #5b6b76;
  --border: #dde3e8;
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --accent-bg: #eff6ff;
  --accent-border: #bfdbfe;
  --warn-bg: #fffbeb;
  --warn-border: #fde68a;
  --warn-text: #92400e;
  --radius: 12px;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background: var(--bg);
  color: var(--text);
}

.shell {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
}

.post-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px;
  width: 100%;
  max-width: 520px;
  box-shadow: 0 1px 3px rgba(23, 32, 38, 0.08);
}

.post-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: var(--primary);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
}

.post-author { font-weight: 600; }
.post-meta { font-size: 13px; color: var(--muted); }
.post-body { margin: 0 0 16px; line-height: 1.5; }

.post-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.btn {
  border: 1px solid transparent;
  border-radius: 999px;
  padding: 8px 18px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.btn:disabled { opacity: 0.5; cursor: not-allowed; }

.btn-primary { background: var(--primary); color: #fff; }
.btn-primary:not(:disabled):hover { background: var(--primary-dark); }

.btn-auto {
  background: linear-gradient(135deg, #7c3aed, #2563eb);
  color: #fff;
}
.btn-auto:hover { filter: brightness(1.1); }

.btn-ghost {
  background: transparent;
  color: var(--text);
  border-color: var(--border);
}

.boost-status { font-size: 13px; color: var(--muted); }

.modal {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  z-index: 10;
}

.modal.hidden { display: none; }

.modal-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(23, 32, 38, 0.5);
}

.modal-panel {
  position: relative;
  background: var(--card);
  border-radius: var(--radius);
  padding: 24px;
  width: 100%;
  max-width: 480px;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 10px 30px rgba(23, 32, 38, 0.25);
}

.modal-panel h2 { margin: 0 0 6px; font-size: 18px; }

.modal-lede {
  margin: 0 0 16px;
  font-size: 14px;
  color: var(--muted);
  line-height: 1.45;
}

.platform-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin-bottom: 16px;
}

.goal-list { display: grid; gap: 8px; margin-bottom: 16px; }

.goal-option {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 14px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  cursor: pointer;
}

.goal-option:hover { border-color: var(--primary); }

.goal-option.selected {
  background: var(--accent-bg);
  border-color: var(--primary);
}

.goal-option input { accent-color: var(--primary); }

.goal-views {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.goal-views strong { font-size: 15px; }

.goal-views .estimate-label {
  font-size: 12px;
  color: var(--muted);
}

.goal-tag {
  margin-left: auto;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--primary-dark);
  background: var(--accent-bg);
  border: 1px solid var(--accent-border);
  border-radius: 999px;
  padding: 3px 8px;
  white-space: nowrap;
}

.estimate-disclaimer {
  margin: 0 0 16px;
  font-size: 13px;
  line-height: 1.45;
  color: var(--warn-text);
  background: var(--warn-bg);
  border: 1px solid var(--warn-border);
  border-radius: var(--radius);
  padding: 10px 12px;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}

.boost-type {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-bottom: 16px;
}

.type-option {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  font-size: 13px;
  cursor: pointer;
}

.type-option:has(input:checked) {
  border-color: var(--primary);
  background: var(--accent-bg);
}

.type-option input { accent-color: var(--primary); }

.goal-tag.paid {
  color: #166534;
  background: #f0fdf4;
  border-color: #bbf7d0;
}

.projection {
  margin: 0 0 16px;
  font-size: 13px;
  line-height: 1.45;
  color: var(--primary-dark);
  background: var(--accent-bg);
  border: 1px solid var(--accent-border);
  border-radius: var(--radius);
  padding: 10px 12px;
}
```

### `package.json`

```json
{
  "name": "post-boost-flexible-goals",
  "version": "1.0.0",
  "description": "Open-source creator boosting flow with flexible estimated-view goals across Instagram, YouTube, and TikTok.",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": ">=18"
  },
  "license": "CC0-1.0"
}
```

### `README.md`

````markdown
# Post Boost — Flexible View Goals

An open-source creator boosting flow with **flexible estimated-view goals across
platforms**. Every boost option estimates above 1,000 views, paid boosts
multiply reach, and trending formats show an algorithm-uplift projection.

Zero dependencies. Node ≥ 18.

## Features

- **Multi-platform**: Instagram, YouTube, and TikTok — each with its own view-count
  definition (views / 30s+ watch / loops), tiers, formats, and paid multiplier,
  all configured in one `config.js`.
- **Flexible goals**: five estimated-view tiers per platform, every one above 1,000.
- **Paid boost**: a toggle that multiplies the estimated reach of the selected goal
  (per-platform multiplier, enforced server-side).
- **Trending projection**: trending formats (Reels / Shorts / For You) show a
  projected range if the algorithm picks the post up — clearly separated from
  the paid estimate.
- **One-click auto-boost**: "Boost everywhere (max reach)" fires paid boosts on every
  platform at once — max tier, trending format (Reels / Shorts / For You) — and
  reports the combined estimated reach (e.g., 5.5M views across 3 platforms).
- **Honest labeling**: every figure is labeled an estimate, with a visible
  disclaimer that actual results vary and are not guaranteed.
- **Server-side validation**: platform, goal tier, format, and the 1,000-view
  floor are all enforced in the API, not just the UI.

## Quickstart

```bash
node server.js
# open http://localhost:3000
```

## Configuration

Add or tune a platform in `config.js`:

```javascript
youtube: {
  label: "YouTube",
  unit: "views (30s+ watch)",        // what a "view" means here
  paidMultiplier: 2.5,               // paid boost reach factor
  formats: [
    { id: "video",  label: "Video",  trending: null },
    { id: "shorts", label: "Shorts", trending: { low: 2, high: 6 } }, // trending uplift range
  ],
  tiers: [2000, 10000, 50000, 100000, 500000],  // estimated-view goals
},
```

`MIN_ESTIMATED_VIEWS` (default 1,000) is enforced on both client and server:
no goal may estimate at or below it.

## API

### `GET /api/goals`

Returns all platforms with their tiers, units, formats, and paid multipliers.

### `POST /api/boost`

```json
{ "platform": "instagram", "goal": 2000, "paid": true, "format": "reels" }
```

`201` with the boost record (including `estimatedViews` and the `trending`
range for trending formats), `400` for an invalid platform/goal/format, and
`422` if the estimate falls at or below the 1,000-view minimum.

### `POST /api/boost/all`

No body needed. Fires a paid boost on every platform at the max tier in the
platform's trending format and returns all boost records plus
`totalEstimatedViews`.

## What this does not do

Estimates are not guarantees. No code — ours or any platform's — can force a
real post to reach a number "every time". Reach depends on the algorithm,
audience, and content. This app models reach honestly: floors apply to the
*estimates offered*, projections are ranges, and the disclaimer is always visible.

## Contributing

PRs welcome. Keep the zero-dependency constraint, keep estimates clearly
labeled, and add platform entries via `config.js` rather than hardcoding.

## License

CC0 1.0 Universal — public domain. See [LICENSE](LICENSE).
````

---

