# Asset Brief — LimitGuard

**Primary color signature:** `#DC2626` · **Accent:** `#EAB308`
**Visual tier:** Infographic (labeled Senior-5) — grid thumbnail uses Minimal illustration tier
**Domain motif:** Distributed rate limiting using token-bucket and leaky-bucket gates for DDoS mitigation.
**Background:** Off-white `#f6f6f5` (grid thumbnail) · Light `#F5F5F4` (labeled infographic assets)

Save each to `docs/assets/<name>.png`. Site sync: `node kimo-nexus/scripts/sync-portfolio-assets.mjs`.
Grid WebP: `kimo-nexus/public/projects/limit-guard.webp` (1280×640).

| Asset | File | Size | Status |
|---|---|---|---|
| Thumbnail | `docs/assets/thumbnail.png` | 1280×640 | ✅ Legacy (1024²) — V3 light regen queued |
| Hero | `docs/assets/hero_main.png` | 1920×1080 | ✅ Legacy (1024²) — V3 light regen queued |
| Workflow | `docs/assets/workflow.png` | 1920×1080 | ✅ Legacy (1024²) — V3 light regen queued |
| Dashboard | `docs/assets/dashboard.png` | 1600×1000 | ✅ Legacy (1024²) — V3 light regen queued |
| Architecture | `docs/assets/architecture.png` | 1600×1000 | ✅ Legacy (1024²) — V3 light regen queued |

### Thumbnail prompt (required — grid + README)

Minimal SaaS illustration, light theme, off-white background (#f6f6f5), vector graphic, soft depth, zero text, zero logos, zero UI chrome. **#DC2626** primary + **#EAB308** accent. Atomic token-bucket gates with red limit bars and yellow token fill levels — traffic flow arrows, no labels.

### Hero / minimal illustration prompt

Minimal SaaS illustration, light theme, off-white background (#f6f6f5), vector graphic, soft depth, zero text, zero logos, zero UI chrome. **#DC2626** primary + **#EAB308** accent. Atomic token-bucket gates with red limit bars and yellow token fill levels — traffic flow arrows, no labels. Spacious composition, Stripe/Linear aesthetic.

### Infographic prompt seed (workflow / dashboard / architecture)

Modern premium rate limiting infographic, light background `#F5F5F4`, **#DC2626** primary + **#EAB308** accent, Inter font, rounded cards, soft shadows, Stripe/Linear aesthetic, sharp **{W}×{H}** PNG. Show: Distributed rate limiting using token-bucket and leaky-bucket gates for DDoS mitigation. Exact labels only — no placeholder text.
