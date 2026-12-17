# Hi, I'm Ramy Nagy

Software Engineer at Smartly Technologies. I build production web products with TypeScript, Angular, React, Next.js, Node.js and .NET — mostly workflow-heavy business software, and mostly Arabic-first or bilingual.

[LinkedIn](https://www.linkedin.com/in/nagyramy/) · [Email](mailto:ramyhamednagy@outlook.com) · Cairo, Egypt

## Selected work

### Omnihub — omnichannel messaging & SaaS platform · Private product

A workspace where teams run customer conversations across WhatsApp, Telegram and web chat alongside AI agents and visual workflows. **73 pull requests, 132 commits**, across backend and frontend.

- Designed the normalized message format and per-channel capability map that lets one pipeline serve all three channels, plus the outbound queue with retries and failed-state recovery
- Built the WhatsApp integration end to end — Embedded Signup, a shared webhook with signature verification and deduplication, template management through Meta's Graph API, and 24-hour service-window enforcement
- Delivered the SaaS foundation: versioned plans, a single entitlement check every gated feature calls, usage metering, self-serve trials, and an internal admin portal
- Localized the whole product into Arabic, fixed the RTL layer underneath it, and added CI checks so the coverage cannot quietly regress

**TypeScript · Next.js · React · Bun · Turborepo · Drizzle ORM · PostgreSQL · Zod · TanStack Query · WhatsApp Cloud API · Meta Graph API · Docker · GitHub Actions**

### GasReg — regulatory licensing & reporting portal · Private product

An Arabic-first portal for gas-market licensees to file license applications, recurring regulatory datasheets and complaints with the regulator. **112 pull requests, 139 commits.**

- Built dozens of datasheet editors reproduced cell-for-cell from the regulator's official Excel and Word templates, with bulk paste in and exports that match the source exactly
- Replaced a row definition that had been duplicated across seven sites with one ordered column spec, closing a class of regressions that type-checked cleanly and only failed at runtime
- Delivered the licensing and request workflows end to end, plus a runtime environment switch covered by end-to-end tests against both targets

**Angular · TypeScript · PrimeNG · Tailwind CSS · RxJS · ExcelJS · Vitest · Playwright · GitHub Actions**

### Akhbar Al Khaleej — newsroom publishing platform · Private product

The editorial system behind an Arabic daily newspaper. **32 pull requests, 48 commits**, across a .NET backend and an Angular front end.

- Built the canvas compositor that renders branded article cards over artwork, and the four templates on it — backed on the server by template contracts, migrations and integration tests
- Delivered the image pipeline: a library-first picker, crop-on-upload with its own crop-math module, watermarking, batch upload and resumable transfers
- Split a monolithic article editor into focused components, and built the design system under it — tokens, self-hosted Arabic typefaces, dark mode, responsive tables

**Angular · TypeScript · SCSS · ProseMirror · C# / .NET · EF Core · Vitest**

## Technical focus

**Frontend** — Angular, React, Next.js, TypeScript, Tailwind CSS, SCSS design systems

**Backend and data** — Node.js, Bun, C# / .NET, PostgreSQL, Drizzle ORM, EF Core, REST APIs, queues and webhooks

**Also** — Arabic-first localization and RTL correctness · Vitest, Playwright, integration testing · Docker, GitHub Actions

## Let's connect

Open to frontend and full-stack roles where correctness and long-term maintainability matter.

[LinkedIn](https://www.linkedin.com/in/nagyramy/) · [ramyhamednagy@outlook.com](mailto:ramyhamednagy@outlook.com)
