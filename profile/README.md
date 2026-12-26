# Lazy Ants

**We are Lazy Ants.** We design, build and launch AI, eCommerce and Web3 products.

We work where engineering decisions are hard to reverse and directly affect revenue, scale or trust: live systems, growing platforms, real users. For us a launch is the proof. It has to ship, work for real users and keep delivering after release.

🌐 [lazy-ants.de](https://lazy-ants.de) · [lazy-ants.com](https://lazy-ants.com) · ✉️ [hello@lazy-ants.de](mailto:hello@lazy-ants.de)

| 🇩🇪 Germany | 🇺🇸 United States | 🇪🇸 Spain |
|---|---|---|
| Frankfurt am Main | Las Vegas, Nevada | Valencia |
| [+49 691 750 6901](tel:+496917506901) | [+1 702 485 0191](tel:+17024850191) | [+34 603 543 337](tel:+34603543337) |

We also publish small open-source projects: games and developer tools. Everything except the older projects at the bottom is MIT-licensed.

## AI and eCommerce

| Project | What it does | Stack |
|---|---|---|
| [**agent‑orchestra**](https://github.com/lazy-ants/agent-orchestra) | Composable orchestration patterns for LLM agents: sequence, parallel fan-out, router, evaluator-optimizer loop and a supervisor with guardrails and budgets. Runs offline on a mock model. | TypeScript |
| [**agent‑ready‑store**](https://github.com/lazy-ants/agent-ready-store) | Audits whether an online store, Shopify or any other, is ready for AI shopping agents: crawler policy, structured product data, catalog and speed, scored 0 to 100. | Go, no deps |
| [**webhook‑guard**](https://github.com/lazy-ants/webhook-guard) | Receive Shopify and Stripe-style webhooks safely: raw-body signature checks, replay protection and idempotent processing. | TypeScript, no deps |
| [**mcp‑guard**](https://github.com/lazy-ants/mcp-guard) | Offline scanner for MCP client configs: unpinned packages, inline secrets, insecure transport, broad mounts. Pins tool definitions to catch changes after approval and lints them for hidden instructions. Never runs a server. | TypeScript, no deps |

## Design

| Project | What it does | Stack |
|---|---|---|
| [**figma‑lint**](https://github.com/lazy-ants/figma-lint) | Design-quality linter for Figma files: default layer names, missing auto layout, off-grid spacing, unstyled text and WCAG contrast. Runs as a CLI or as a read-only MCP server. | TypeScript, no deps |

## PHP

| Project | What it does | Stack |
|---|---|---|
| [**symfony‑idempotency**](https://github.com/lazy-ants/symfony-idempotency) | Makes POST and PATCH requests safely retryable with the `Idempotency-Key` header: stored replays, conflict detection, per-user scoping. | Symfony bundle |
| [**laravel‑agent‑ready**](https://github.com/lazy-ants/laravel-agent-ready) | Makes a Laravel store readable for AI shopping agents: `llms.txt`, a robots.txt policy for AI crawlers and validated schema.org product markup. | Laravel package |

## Compliance

| Project | What it does | Stack |
|---|---|---|
| [**einvoice‑check**](https://github.com/lazy-ants/einvoice-check) | Fast pre-flight check for XRechnung and EN 16931 e-invoices (UBL and CII) without a JVM. Covers a documented subset of the official rules and does not replace the KoSIT validator. | Go, no deps |

## Terminal games

| Project | What it is | Stack |
|---|---|---|
| [**tiny‑rogue**](https://github.com/lazy-ants/tiny-rogue) | A complete roguelike: 8 procedurally generated floors, shadowcast field of view, 9 monster types, hunger, traps and a dragon. `--daily` seed and high scores. | Python, no deps |
| [**picross‑cli**](https://github.com/lazy-ants/picross-cli) | Nonograms with 14 hand-made puzzles whose solutions are proven unique, hints, undo/redo and a built-in solver. Load your own puzzle from a file. | Go, no deps |
| [**mirror‑maze**](https://github.com/lazy-ants/mirror-maze) | A laser puzzle: place mirrors until every target lights up. 15 levels, beam splitters, solver-powered hints. | TypeScript, no runtime deps |

## Browser games

| Project | What it is | Stack |
|---|---|---|
| [**midnight‑sleigh**](https://github.com/lazy-ants/midnight-sleigh) | A New Year's Eve game: fly Santa's sleigh over a village, drop presents down the chimneys and dodge Grinches on rocket packs before midnight. Works on phones with touch buttons. [Play it in the browser](https://lazy-ants.github.io/midnight-sleigh/). | Go compiled to WebAssembly, no deps |
| [**404‑game**](https://github.com/lazy-ants/404-game) | Tarakozyabras, an endless runner: pick one of three creatures, jump and duck through ever faster rounds, collect coins and climb a local top-10. [Play it in the browser](https://lazy-ants.github.io/404-game/). | Vanilla JS and Canvas, no deps |

## Developer tools

| Project | What it does | Stack |
|---|---|---|
| [remote‑manager](https://github.com/lazy-ants/remote-manager) | Mass management and monitoring of remote servers | Go |
| [uptime‑pulse](https://github.com/lazy-ants/uptime-pulse) | Check URLs for status and latency | TypeScript, Docker |
| [hostwatch](https://github.com/lazy-ants/hostwatch) | Concurrent TCP reachability checks | Go, bash, Docker |
| [logslice](https://github.com/lazy-ants/logslice) | Filter logs by level, time window and text | Rust |
| [slim‑shortener](https://github.com/lazy-ants/slim-shortener) | URL shortener API | PHP, Slim 4, Docker |
| [solana‑sentinel](https://github.com/lazy-ants/solana-sentinel) | Watch Solana wallets over JSON-RPC | Python |
| [streak‑kit](https://github.com/lazy-ants/streak-kit) | One habit-streak algorithm for iOS, Flutter and Android | Swift, Dart, Kotlin |

## Smart contracts (not audited)

| Project | What it does |
|---|---|
| [merkle‑airdrop](https://github.com/lazy-ants/merkle-airdrop) | Merkle-proof token airdrop with a packed claim bitmap |
| [token‑streams](https://github.com/lazy-ants/token-streams) | Linear token streams for vesting and payroll, with invariant and fuzz tests |
| [stablecoin‑checkout](https://github.com/lazy-ants/stablecoin-checkout) | Stablecoin merchant checkout: fixed-price orders, escrow with a refund window, atomic fee split, and spending mandates that let an AI agent pay within set limits |

All three are written in Solidity and tested with Foundry. Do not put real funds behind them without an independent review.

## Older projects

[filecessor](https://github.com/lazy-ants/filecessor), an image upload and processing service, plus its
[transformation](https://github.com/lazy-ants/filecessor-transformation) image and a few other repositories from 2016–2017.
Most of them are no longer maintained.

---

**Have a project in mind?** Tell us what you need: [hello@lazy-ants.de](mailto:hello@lazy-ants.de).

Spotted a bug in one of our open-source projects? Open an issue in its repository.
