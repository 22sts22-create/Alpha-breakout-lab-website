# Alpha Breakout Lab — site conventions for Claude

Static multi-page HTML/CSS/JS site. Auto-deploys to Netlify from GitHub `main`.

## Cross-page links to the homepage calculators  ⚠️ RECURRING GOTCHA
`index.html` opens its calculator **modals** from the URL hash via `openToolFromHash()`,
which only matches the exact tool id — **not** `#tools`:

| Calculator     | Correct link      |
|----------------|-------------------|
| Position Sizer | `/#positionsizer` |
| Risk / Reward  | `/#riskreward`    |
| DCA Calculator | `/#dca`           |

`/#tools` just scrolls to the tools section (the "wrong spot"). Any nav/link from another
page to a homepage calculator MUST use the exact hash above.

## Site nav bar
The canonical nav lives in `index.html` (`<nav>` → ALPHA logo, Tools/Calculators/Articles
dropdowns, Start Learning CTA, mobile burger). When porting it to another page, bring its
dependencies: **Orbitron + Rajdhani fonts**, the `--cyan` CSS var, the nav CSS, and the
burger/dropdown JS. Repoint homepage-only anchors (`#about`, `#series`, `#merch`, `#social`)
and the calculators to `/#…` so they work from the sub-page. Offset the fixed bar with
`body { padding-top: 70px; }`.

## Deploy workflow
`git fetch origin main` → **rebase** `origin/main` (NOT `reset --hard` when there are
uncommitted edits — it will wipe them) → edit → verify with Playwright (route-block
external resources, `waitUntil: "domcontentloaded"`) → commit → `git -c push.negotiate=true
push origin main`. A scanner/PDUFA-bot commit may land mid-session — rebase, no drama.
Commit attribution lines:
```
Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01UhHxwhmymrfz7HQsmaetR6
```

## SEC / VPS
SEC blocks cloud IPs, so SEC-reading bots run on the DigitalOcean VPS (Tosh deploys those
via scp + systemctl restart; Claude cannot push to the VPS). Company PRs and aggregators
ARE reachable from here/GitHub.

## PDUFA calendar page (`pdufa_calendar.html`)
- `PDUFA_DATA` array holds catalyst objects; `catType` (catalyst-type tag) and `risk` are
  **computed at load** from each row's text (`catTypeOf`, `riskFromPoa`) — not stored fields.
- `poaEstimate()` is the approval-odds heuristic; the "How we estimate approval odds"
  methodology box mirrors its weights — keep the two in sync.
- Keep the entry schema compatible with `pdufa_pro_enrich.py` (the paid Pro backend reads
  this page): new fields are fine, don't rename/remove `ticker` or `date`.
