# Handover — LLM performance-vs-price chart (for an external AI agent)

**Repo:** https://github.com/sonnylazuardi/model-value-frontier
**Live URL:** https://vps.sonnylab.com/model-value-2026-07.html
**Last updated:** 26 December 2026 (Index v5.1.1 + converted v5.0.2 estimates)
**File in this repo:** `model-value-2026-07.html` (do NOT rename — the live URL depends on it)

You are an AI agent on a **different machine** with **no access** to the serving box.
Your job: edit the chart, commit, push. Deploying is a separate step on the
serving box (section 8). You never deploy — you only push.

---

## 1. What this is

A one-page, dependency-free HTML report comparing frontier LLMs on **capability
vs price**. Open the file in a browser and it renders. Contents:

1. **Scatter** — blended $/1M tokens (log x-axis) vs Intelligence Index (y-axis).
   Value-frontier models in blue, dominated models in grey, frontier as a line.
2. **Bar chart** — raw Intelligence Index, sorted desc.
3. **Bar chart** — value (Index points per dollar), sorted desc.
4. **Table** — every figure, plus unplottable models as explicit blank rows.
5. **"What to trust here"** — caveats, corrections, why certain models are excluded.

Light/dark themes, hover tooltips, keyboard focus, table view. Highlighting: `?highlight=<model name>`
(comma-separated for several; case/punctuation ignored, exact name wins, else
substring match — `?highlight=claude` lights every Claude) dims everything else
across scatter, bars and table. Clicking a bar-chart name or a scatter dot
toggles the same highlight and rewrites the URL so the view is shareable.
Highlight lookup goes through `DATA[].name`, so renaming a row breaks old links. No build step, no
JS framework. All rendering is vanilla JS + SVG in the single `<script>` block.

---

## 2. Methodology (do not break this)

### Anchor metric
Everything is scored on the **Artificial Analysis (AA) Intelligence Index** —
the *only* capability score run identically across every vendor. Never mix vendor
benchmarks (SWE-bench, AIME, LiveCodeBench…): labs report them inconsistently and
third-party reproductions contradict each other. Mixing produces a fabricated ranking.

> The Index itself gets revised by AA (v4.1.1 → v4.2 → v4.3 → v5.0 → v5.0.1 between
> Aug and Nov 2026, each rebasing absolute scores — v5 moved most models by 5–15 points
> and left ~25 older models with no score at all). The chart always tracks **one**
> Index version throughout — check the Sources line for the current one, and
> never mix versions within the chart.

### Price axis
**AA blended price** from each model's AA page:

```
blended = 0.70 x cache_read + 0.20 x input + 0.10 x output
```

Bias: output is only 10% of the weight, cache reads 70% — the ranking assumes a
**cache-heavy, short-output** workload. Reasoning models burn output tokens on
chain-of-thought, so real cost-per-task runs above the blended figure. Raw
input/output columns stay in the table so readers can re-rank.

### Value frontier (computed in code, not by hand)
A model is **on the frontier** if nothing cheaper scores higher: sort by price
ascending, keep a running max of Index. Tie-breaks (both load-bearing):

- Equal price → higher Index wins (`a.blend - b.blend || b.idx - a.idx`).
- Equal Index → cheaper model takes the slot.

### Effort tiers
AA scores per reasoning-effort tier (max / high / xhigh). This chart uses
**whatever tier AA's canonical model page defaults to** — imperfect across
models, documented as a limitation in the notes.

### Plot rule
A model goes on the chart only with **both** an AA Index **and** a real
per-token price. Otherwise it goes in the table as an explicit blank row.
Never invent numbers. In particular:

- `$0` / free preview pricing → unplottable (no log-axis position, infinite pts/$).
- Subscription-only pricing → not a per-token price.
- No AA entry (stealth models, scoring lag ~3–5 days after release) → wait, keep blank.

### Estimates (added 21 Dec 2026, owner's decision)
When AA withdraws a model's score on a new Index version, the model may stay on the
chart as an **estimate**: its score on the previous version, converted with a
straight line fit on every model AA scored on both versions. On the v5.0.2 → v5.1
move the fit was `v5.1 = 0.955 × v5.0.2 − 1.23`. AA moved to v5.1.1 on 23 Dec 2026, so it was refit
directly from v5.0.2 on 26 Dec: `v5.1.1 = 0.954 × v5.0.2 − 1.03` (34 models, residual SD 0.9, max 2.1).
Rules:
- DATA row gets `est:true, v50:<old score>`; `idx` is the rounded conversion. The
  page draws it as a hollow dot, outlined bar and "~N est." table cell.
- Estimates are **excluded from the frontier** (the frontier code filters `!d.est`).
- Only one version step: never chain conversions (e.g. v4 → v5.0 → v5.1).
- Prices are re-read from the model's AA page like any other row.
- If AA scores the model again on the current version, replace the estimate with the
  real score and drop `est`/`v50`.
- On the next Index rebase, refit the line on the new overlap and reconvert.
- `quiet:true` hides a scatter label until hover/highlight; use only where labels
  cannot be placed without overlap.

---

## 3. How to add or update a model

AA model pages are server-rendered, so `curl` works: the FAQ text states the headline score ("X (tier) scores N on the Artificial Analysis Intelligence Index") and the list and blended prices. A missing score sentence means no score on the current Index version. Use this to re-read every row when the version changes; do not rely on the leaderboard or a summarised fetch.

1. **Get numbers from AA's own page**, not blogs:
   `https://artificialanalysis.ai/models/<slug>` — need Index, blended price,
   input, output, context, release date. Slugs are inconsistent; if `/models/x`
   404s, try `/providers/<vendor>`. If the page is a JS shell with no data, the
   model isn't scored yet — keep it pending.
2. **Edit the `DATA` array** in the HTML. One object per model:
   ```js
   { name:"Grok 4.6", maker:"xAI", idx:51, blend:1.35, inp:2, out:6, elo:null, ctx:"500K", dx:0, dy:-15, anc:"middle" },
   ```
   - `dx`/`dy`/`anc` control the scatter label: `"middle"` = above (`dy:-15`),
     `"start"` = right (`dx:12, dy:5`), `"end"` = left (`dx:-12, dy:5`).
     Stagger successors sharing a price so labels don't collide.
   - Keep the array roughly sorted by Index desc for readability (code sorts
     independently **except** for stable-sort ties — order matters there).
   - `elo:null` renders as an em dash (Arena Elo is sparse — only set it when known).
3. **Check axis domains still fit** (current: x 0.025–11 log, y 15–68; plot floor Index 20) (scatter IIFE):
   - `x0`/`x1` are `Math.log10(...)` bounds — widen if a blend falls outside,
     and add a matching tick to the tick array.
   - `y0`/`y1` likewise — widen if an Index exceeds them or a label clips, and
     extend the y-tick loop bound together with `y1`.
4. **Update prose that references counts or claims**: the header count
   ("Thirty-one frontier models"), the "spans N points / top five within N"
   caption, and any note bullet asserting who dominates whom. **These go stale
   constantly** — a new model routinely invalidates an existing bullet.
5. **Same-price successors**: when a vendor ships a `.x` release at identical
   rates with a higher Index (GLM-5.3, Muse Spark 1.2/1.3, DeepSeek V4 Pro 0813,
   V4.1 Flash, Gemini 3.8 Flash…), the new build *becomes* the charted row and
   the old one is retired/dominated. Check for this on every point release.
6. **Verify** (section 4), then **commit + push** (section 5).

### Gotchas (learned the hard way)

- **Don't trust pricing blogs.** Several listed GPT-5.6 Luna at $1/$6; OpenAI's
  docs say $0.20/$1.20 — a 5x error. Always vendor docs or AA.
- **DeepSeek's price table is column-ordered cache-hit first.** Reading column 1
  as input understates cost ~120x. Vendors also hike/cut rates without warning
  (DeepSeek ~3x hike Sept 2026, Sol cut, Gemini 3.6 cut) — re-verify prices on
  every touch, don't carry old ones forward.
- **"Max"/"high"/"xhigh" are reasoning-effort settings, not price tiers.**
- **Vendor blog pages (`z.ai/blog/...`, `qwen.ai/blog?id=...`) are client-side
  SPAs** — `curl` returns a JS shell. New models stay pending until AA scores
  them; link the blog in Sources only as provenance, never as numbers.
- **AA changelog entries can be stale.** Changelog snapshots sometimes show a
  previous Index version's score while the live model page already moved on.
  The live per-model page is always canonical — never take a changelog number
  without opening the page.

---

## 4. Verify (no browser needed — verify programmatically)

### Syntax check
```bash
cd model-value-frontier && python3 -c "
import re
s=open('model-value-2026-07.html').read()
open('/tmp/chart-check.js','w').write(re.search(r'<script>(.*?)</script>',s,re.S).group(1))
" && node --check /tmp/chart-check.js && echo "JS OK"
```

### Recompute the frontier (always regenerate — never reuse a cached script)
Run from the repo root (`model-value-frontier/`):
```bash
python3 << 'PYEOF'
import re
s = open('model-value-2026-07.html').read()
m = re.search(r'(const DATA = \[.*?\n\];)', s, re.S)
f = re.search(r'(// value frontier.*?d\.front = onF\.has\(d\.name\)\);)', s, re.S)
tail = """
console.log("FRONTIER:");
frontier.forEach(d => console.log("   " + d.name.padEnd(22) + " idx " + d.idx + "  $" + d.blend));
console.log("n=" + DATA.length);
[...DATA].sort((a,b)=>b.idx-a.idx||a.blend-b.blend).forEach((d,i) =>
  console.log(String(i+1).padStart(3) + "  " + d.name.padEnd(22) + " " + String(d.idx).padStart(2) + "  $" + d.blend.toFixed(2).padStart(5) + "   ppd " + d.ppd.toFixed(1) + (d.front ? "   <-- frontier" : "")));
"""
open('/tmp/fr.js','w').write(m.group(1) + "\nDATA.forEach(d => d.ppd = d.idx / d.blend);\n" + f.group(1) + tail)
PYEOF
node /tmp/fr.js
```
A stale `fr.js` once printed pre-edit numbers and faked a verification. Always regenerate.
Then confirm the frontier bullet in the prose matches the recomputed member list
and count exactly.

---

## 5. Git workflow (the sync contract — follow it exactly)

**You (external agent):**

```bash
git pull --rebase          # before every edit session
# ... edit model-value-2026-07.html ...
# ... run both verifications in section 4 ...
git add model-value-2026-07.html
git commit -m "<what changed, e.g. 'plot Agnes 3.0 Flash (36-est, $0.03); frontier 6->7'>"
git push
```

- One logical change per commit (one model add, one rebase, one price fix).
- Commit message states the frontier effect (`frontier unchanged` / `6->7`).
- Push to `main`. Never force-push.
- If `git pull --rebase` reports a conflict in the HTML, **stop and ask the
  human** — do not resolve DATA-array conflicts by hand-merging numbers; one
  side's figures are usually stale.

**The serving box (not you):** pulls `main`, copies the HTML to its webroot,
and serves it at the live URL. Deploys are pull-based — nothing you do needs
to touch the server. To confirm your push is live, fetch the live URL and
`diff` it against your committed file; they must be byte-identical.

**Concurrency rule (learned 11–12 Sept 2026):** two agents editing the HTML at
once will clobber each other — parallel same-file edits silently drop one
side's changes, and even sequential full-block rewrites race. Protocol:

- `git pull --rebase` immediately before editing, push promptly after verifying.
- Keep edits small and keep this file's history linear.
- If a push is rejected (non-fast-forward), pull first and re-verify the
  frontier before pushing again — the other side may have moved numbers
  your prose already describes.

---

## 6. Current dataset (41 scored + 23 estimates plotted, Index v5.1.1, as of 26 Dec 2026)

> The 23 estimates are the `est:true` rows at the end of `DATA`; they are not listed below.

| Model | Maker | Index (v5.1.1) | Blended $/1M | In | Out | Pts/$ | Frontier |
|---|---|---|---|---|---|---|---|
| Claude Opus 5.6 | Anthropic | 65 | 2.940 | 4 | 20 | 22.1 | YES |
| Claude Fable 5.2 | Anthropic | 62 | 5.740 | 8 | 40 | 10.8 |  |
| GPT-6.3 Astra | OpenAI | 61 | 5.880 | 8 | 40 | 10.4 |  |
| Claude Sonnet 5.6 | Anthropic | 59 | 1.470 | 2 | 10 | 40.1 | YES |
| Gemini 4 Neon | Google | 59 | 2.210 | 3 | 15 | 26.7 |  |
| Gemini Helium | Google | 55 | 1.100 | 1.5 | 7.5 | 50.0 | YES |
| Claude Opus 5.5 | Anthropic | 55 | 2.940 | 4 | 20 | 18.7 |  |
| Gemini 4 Carbon | Google | 55 | 2.940 | 4 | 20 | 18.7 |  |
| GPT-6.2 Sol | OpenAI | 54 | 1.470 | 2 | 10 | 36.7 |  |
| Claude Sonnet 5.5 | Anthropic | 52 | 1.470 | 2 | 10 | 35.4 |  |
| Gemini 4 Hydrogen | Google | 51 | 1.100 | 1.5 | 7.5 | 46.4 |  |
| GPT-6.1 Terra | OpenAI | 47 | 0.730 | 1 | 5 | 64.4 | YES |
| Kimi K3.2 Flash | Moonshot | 44 | 0.180 | 0.3 | 1.2 | 244.4 | YES |
| MiniMax-M4 | MiniMax | 43 | 0.510 | 0.8 | 3.1 | 84.3 |  |
| Kimi K3.1 Pro | Moonshot | 43 | 1.540 | 2 | 10 | 27.9 |  |
| Ling 3.3 Flash | InclusionAI | 41 | 0.230 | 0.35 | 1.4 | 178.3 |  |
| DeepSeek V4.1 Flash 1214 | DeepSeek | 40 | 0.180 | 0.3 | 1.2 | 222.2 |  |
| Muse Wonder | Meta | 40 | 2.940 | 4 | 20 | 13.6 |  |
| Qwen4 Max | Alibaba | 39 | 0.800 | 1.5 | 4.5 | 48.8 |  |
| SubQ Savant 1.5 | Subquadratic | 38 | 0.077 | 0.1 | 0.5 | 493.5 | YES |
| Muse Ember 1.1 | Meta | 37 | 0.0504 | 0.07 | 0.35 | 734.1 | YES |
| Mistral 5 Flash | Mistral | 37 | 0.120 | 0.21 | 0.6 | 308.3 |  |
| Step 5 | StepFun | 37 | 0.540 | 1 | 2.7 | 68.5 |  |
| GLM-5.4 | Z.ai | 37 | 0.900 | 1.4 | 4.4 | 41.1 |  |
| Amazon Ergo | Amazon | 35 | 0.520 | 1 | 3 | 67.3 |  |
| Mistral 5 Nano | Mistral | 34 | 0.0597 | 0.1 | 0.3 | 569.5 |  |
| Claude Haiku 5.5 | Anthropic | 34 | 0.077 | 0.1 | 0.5 | 441.6 |  |
| Grok 4.7 | xAI | 34 | 1.350 | 2 | 6 | 25.2 |  |
| Tencent Hy4 | Tencent | 32 | 0.450 | 0.834 | 2.501 | 71.1 |  |
| DeepSeek V4.1 Flash 1017 | DeepSeek | 31 | 0.180 | 0.3 | 1.2 | 172.2 |  |
| Muse Glimmer 1.5 | Meta | 31 | 0.210 | 0.3 | 1.2 | 147.6 |  |
| Ling 3.2 Flash | InclusionAI | 30 | 0.190 | 0.3 | 0.9 | 157.9 |  |
| ERNIE 5.5 Flash Preview | Baidu | 29 | 0.190 | 0.28 | 1.13 | 152.6 |  |
| Inkling 2 Small | Thinking Machines | 28 | 0.180 | 0.3 | 1 | 155.6 |  |
| MiMo-V2.6-Pro | Xiaomi | 27 | 0.180 | 0.435 | 0.87 | 150.0 |  |
| GLM-5.3 Flash | Z.ai | 26 | 0.100 | 0.15 | 0.5 | 260.0 |  |
| Qwen4 35B A3B | Alibaba | 24 | 0.0501 | 0.06 | 0.36 | 479.0 | YES |
| GPT-6 Luna | OpenAI | 24 | 0.077 | 0.1 | 0.5 | 311.7 |  |
| Mistral Large 4 | Mistral | 24 | 0.400 | 0.7 | 2.1 | 60.0 |  |
| Solar Mini 4.5 | Upstage | 23 | 0.067 | 0.1 | 0.4 | 343.3 |  |
| Tencent Hy4 Flash | Tencent | 22 | 0.0442 | 0.07 | 0.28 | 497.7 | YES |

**Frontier (9, v5.1.1, 26 Dec):** Tencent Hy4 Flash ($0.0442) → Qwen4 35B A3B ($0.0501) → Muse Ember 1.1 ($0.0504) → SubQ Savant 1.5 ($0.077) → Kimi K3.2 Flash ($0.18) → GPT-6.1 Terra ($0.73) → Gemini Helium ($1.10) → Claude Sonnet 5.6 ($1.47) → Claude Opus 5.6 ($2.94).

**Rebased to v5.1 on 19 Dec 2026** (from v5.0.2): 25 rows moved to blank rows (no v5.1 score, or below floor 20).

**Rebase history:** the chart was rebased from Index v4.3.2 to **v5.0.1 on 6 Nov 2026**
(AA launched v5.0 on 27 Oct, v5.0.1 on 3 Nov). 25 models whose AA pages now show no
score are explicit blank table rows with their last v4.3.2 figure noted (never
carried onto the chart). The plot floor on the v5 scale is **Index 20** (it was 26 on
v4.3.2); Beam 1.0 (18), MiniMax M3 (19) and Nemotron 3.5 Super VL (14) are scored and
priced but below it. Every other unplottable model is listed in the table's blank
rows, each with its reason in the row tooltip.

> The blank rows in the HTML table are the source of truth for unplottable models; the list below is the older v4-era set.

### Deliberately unplottable (blank table rows — do not invent numbers)

| Model | Blocker |
|---|---|
| **Ox Alpha** (stealth, 20 Aug) | No AA Index; price **$0** (no log position, infinite pts/$). |
| **Ornith 1.5** | No AA entry. |
| **GLM-5.2 Turbo** | No AA entry; absent from Z.ai's pricing table. |
| **Claude Mythos 5** | AA 404 (limited availability, never scored). |
| **Granite 4.2 30B / 8B / 3B** | AA-scored but far below the chart's floor. Do not plot. |
| **MiniCPM5-2B** (7 Sept) | AA Index ~13 (estimate) **and** price **$0** — double-blocked. |
| **K2 Horizon 375B** (MBZUAI) | Has an AA Index but no per-token price found — needs pricing research. |
| **Ling-3.0-flash-VL** | Index 25, below the chart's floor. Do not plot. |
| **GPT-6 Sol (Daybreak Blue)** (8 Oct) | Trusted-access variant; AA shows no Intelligence Index on its model page. |

### Calendar watches (check on/after these dates)

- **Ling 3.3 Flash** (added 26 Dec 2026): priced from Ant Ling's own page
  (developer.ant-ling.com/en/docs/models/price/, USD third-party table) because AA shows no
  price. When AA lists one, use it and drop the row's `note`.
- **SubQ Savant 1.5 vs Muse Ember 1.1**: 37.5 vs 37.4 before rounding on v5.1.1. SubQ holds its
  rung only through rounding; re-check whenever AA re-scores either.
- **Waiting for an AA score** (blank rows): Tencent Hy4.1 Flash ($0.0441 list, same as Hy4 Flash),
  INTELLECT-4 ($0.067), dfs-flash1 (also no price).
- **27 Dec 2026** — SubQ Savant 1.5's 50% launch promo ends. The chart uses list
  price ($0.10/$0.50); if the lower price becomes permanent it would lead the budget end.

- ~~14 Sept 2026 12:00 Beijing~~ — `deepseek-v4-pro` routes to V4.1 Flash
  (verify whether the charted Pro 0813 row needs succession; check AA).
- Claude Sonnet 5's planned 1 Sept rise ($2/$10 → $3/$15) never appeared on AA
  — update only when AA's page moves.

---

## 7. Design constraints (keep these)

- Palette is validated, not eyeballed: frontier blue (`#2a78d6` light /
  `#3987e5` dark), dominated grey (`#898781`) — emphasis form, CVD-safe.
- One axis, never dual-axis. Log scale on price is essential.
- Thin marks, hairline solid gridlines (never dashed), 2px surface ring on
  scatter dots, ≥16px invisible hit targets, direct labels on every point.
- Dark mode is a selected palette, not an inversion (both
  `@media (prefers-color-scheme: dark)` and `:root[data-theme="dark"]`).
- Every value reachable without hover (table view). Tooltips enhance, never gate.
- Labels inserted with `textContent`, never `innerHTML`.

---

## 8. Deploy to the live URL

The live page is served by Caddy from `/var/www/vps.sonnylab.com` (`/etc/caddy/Caddyfile`: `root * /var/www/vps.sonnylab.com`). That directory is owned by `caddy` and is **not** a git checkout, so a push alone does not change the live page. `model.html` in that directory is a symlink to `model-value-2026-07.html`, so both URLs serve the same file.

Only the serving box can deploy. An external agent (section 5) stops at push.

On the serving box, after the commit is on `main`:

```bash
cd /home/sonnylab/projects/model-value-frontier
git pull --rebase
sudo install -o caddy -g caddy -m 644 model-value-2026-07.html /var/www/vps.sonnylab.com/model-value-2026-07.html
curl -fsS https://vps.sonnylab.com/model-value-2026-07.html | cmp - model-value-2026-07.html && echo "LIVE == repo"
```

The daily 11:00 `verify-live-chart.sh` job (read-only) reports IN SYNC or OUT OF SYNC against `origin/main` in `~/logs/verify-live-chart.log`.
