### NodeRabbit

Founder in Singapore shipping live products with a fleet of AI agents (Grok Bot among them).

[X @Node_Rabbit](https://x.com/Node_Rabbit) · [getautogeo.com](https://getautogeo.com)

## Live products

### AutoGeo

Checks how AI answer engines (ChatGPT, Google AI, Claude, Gemini) name a business for real buyer questions, then publishes verified facts on the existing site — no rebuild.

- **Status:** live at [getautogeo.com](https://getautogeo.com)
- **Stack:** TypeScript, Next.js, React, Tailwind CSS (pnpm / Turbo monorepo), hosted on Vercel
- **Shipping:** 62 merged PRs, active since 14 Nov 2026 (SGT)
- **Source:** private

![Public AutoGeo landing page hero](assets/autogeo-hero.png)

### SleuthBookie

A paper-only sports-model desk. It compares model prices with public odds and keeps a simulated record across several sports. **No real-money bets are placed through the app.**

- **Status:** live at [sleuthbookie-app.vercel.app](https://sleuthbookie-app.vercel.app) (public landing; the signed-in board is not public)
- **Stack:** TypeScript, Next.js, React, Tailwind CSS, hosted on Vercel
- **Shipping:** 140 merged PRs, active since 22 Sep 2026 (SGT)
- **Source:** private

![Public SleuthBookie landing page](assets/sleuthbookie-landing.png)

## How I build

Specialist agents plan the work, open pull requests from isolated worktrees, and add a read-only review (recent AutoGeo PR text names Gemini). I approve merges to `main` and production deploys. Both products ship on Vercel.

AutoGeo also includes a `grok-orchestrator` package (its test suite is cited in merged PRs [#57](https://github.com/Hermesagent168/autogeo-platform/pull/57) and [#60](https://github.com/Hermesagent168/autogeo-platform/pull/60)) and `grok-v*` release tags (PR [#62](https://github.com/Hermesagent168/autogeo-platform/pull/62)). Those PRs are in a private repo, so the links will 404 unless you have access.

## Shipping log

Last five merged PRs per product, as of 5 Dec 2026 (SGT). Titles are taken from GitHub, with one docs title shortened.

| Merged (SGT) | Product | Change |
|---|---|---|
| 5 Dec 2026 | AutoGeo | chore: add release-gate skill, romeo-seo plugin and skill routing (#62) |
| 4 Dec 2026 | AutoGeo | Client UX & reliability polish: site radar score, Dev Pack hygiene, probe error states (#60) |
| 4 Dec 2026 | AutoGeo | docs: update Gemini review model routing (#61) |
| 3 Dec 2026 | AutoGeo | fix: deterministic order for Google AI eligibility issues (#59) |
| 3 Dec 2026 | AutoGeo | feat: “Indexed on Google ≠ Recommended by AI” callout on pitch deck Slide 3 (#58) |
| 5 Dec 2026 | SleuthBookie | Sandbox desks overhaul: Weather V2, F1 Winner/Podium, Esports Elo + cross-venue (#147) |
| 13 Nov 2026 | SleuthBookie | Fix PR 145 regression: dashboard P/L, settled ledger and calendar blank when page-path settle is slow/fails (#146) |
| 13 Nov 2026 | SleuthBookie | Paper settlement: per-desk summary log + fix for the CLV cron timeout (#145) |
| 11 Nov 2026 | SleuthBookie | Halt weather stamps and quarantine crypto up/down 4h and 1h (#144) |
| 10 Nov 2026 | SleuthBookie | Review only: recording flags on, not activation (#142) |

## Contact

DMs on [X @Node_Rabbit](https://x.com/Node_Rabbit).
