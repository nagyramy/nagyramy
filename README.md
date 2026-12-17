# Hi, I'm Ramy Nagy

Software Engineer at Smartly Technologies. I build production web products with TypeScript, Angular, React, Next.js, Node.js and .NET — mostly workflow-heavy business software, and mostly Arabic-first or bilingual.

[LinkedIn](https://www.linkedin.com/in/nagyramy/) · [Email](mailto:ramyhamednagy@outlook.com) · Cairo, Egypt

## What I build

- Data-heavy operational products: complex forms, document and spreadsheet generation, media pipelines, role-based access
- Messaging systems on the WhatsApp Cloud API, Meta Graph API, Telegram and web chat
- SaaS foundations: versioned plans, entitlement checks, usage metering, trials and admin tooling
- Arabic/English interfaces with dependable RTL behaviour, backed by tests and CI

## Selected work

### Omnihub — omnichannel messaging & SaaS platform · Private product

A workspace where teams run customer conversations across WhatsApp, Telegram and web chat alongside AI agents and visual workflows. I worked across backend, frontend and the design system.

- **Messaging core.** Designed the normalized message format and per-channel capability map that lets one pipeline serve all three channels, plus the outbound queue with retries and failed-state recovery.
- **WhatsApp and Meta.** Built the integration end to end — Embedded Signup, a shared webhook with signature verification and deduplication, template management through Meta's Graph API, and 24-hour service-window enforcement with template fallback.
- **Agent inbox.** Made long conversations load fast and scroll smoothly, and added auto-scroll, an unread divider, quote jump, file sending from the composer, a layout that works down to phone width, and right-to-left Arabic in messages and composer.
- **SaaS foundation.** Delivered versioned plans, a single entitlement check every gated feature calls, usage metering, self-serve trials with read-only mode at expiry, and an internal admin portal for plans, organizations and overrides.
- **Design system.** Rebuilt the workspace chrome — icon rail, top bar, one page-header pattern, one button — then consolidated the result into the shared component package so new screens inherit it.
- **Arabic localization, made durable.** Translated the whole product, fixed the RTL layer underneath it, replaced three relative-time formatters (the one most screens used was English-only) with a single locale-aware one, and added CI checks so the coverage cannot quietly regress.

**TypeScript · Next.js · React · Bun · Turborepo · Drizzle ORM · PostgreSQL · Better Auth · Zod · TanStack Query · Socket.IO · Tailwind CSS · WhatsApp Cloud API · Meta Graph API · Docker · GitHub Actions**

### GasReg — regulatory licensing & reporting portal · Private product

An Arabic-first portal for gas-market licensees to file license applications, recurring regulatory datasheets and complaints with the regulator. I worked across the whole Angular application.

- **Datasheet engine.** Built dozens of form editors reproduced cell-for-cell from the regulator's official Excel and Word templates, with bulk paste in from spreadsheets and exports that match the source exactly.
- **One column spec.** Replaced a row definition that had been duplicated across seven sites with a single ordered spec, closing a class of regressions that type-checked cleanly and only failed at runtime.
- **Correctness in computed data.** Derived totals and rates reproduce the source workbooks' own formulas live, stay read-only, and are never persisted.
- **Licensing and request workflows.** Delivered the print and upload flows, per-request-type tabs, granular attachment upload, and settlement reworked from per-license to company level.
- **Delivery.** Maintained the PR gate, UAT and production pipelines and a translation-parity check, shipped a runtime environment switch covered end to end against both targets, and recorded architecture decisions next to the code.

**Angular · TypeScript · PrimeNG · Tailwind CSS · Transloco · RxJS · ExcelJS · Vitest · Playwright · GitHub Actions**

### Akhbar Al Khaleej — newsroom publishing platform · Private product

The editorial system behind an Arabic daily newspaper, built on a .NET backend with an Angular front end. I worked across both halves of the stack.

- **Article card renderer.** Built the canvas compositor that renders branded article cards over artwork, and the four templates on it — backed on the server by template contracts, migrations and integration tests.
- **Image pipeline.** Delivered a library-first picker, crop-on-upload with its own crop-math module, watermarking, batch upload and resumable transfers.
- **Editor refactor.** Split a monolithic article editor into focused components over a rich-text core, with autosave and local draft recovery.
- **AI-assisted editorial tools.** Built the surfaces that verify an article against selected news agencies and find similar coverage across sites, without leaving the editor.
- **Design system.** Spacing, colour and radius tokens, self-hosted Arabic typefaces, dark mode and reduced-motion support, and lists and admin tables that hold up on small screens.

**Angular · TypeScript · SCSS design tokens · ProseMirror · C# / .NET · EF Core · T-SQL · Vitest**

## Technical focus

**Frontend** — Angular, React, Next.js, TypeScript, Tailwind CSS, SCSS design systems, TanStack Query, RxJS

**Backend and data** — Node.js, Bun, C# / .NET, PostgreSQL, Drizzle ORM, EF Core, REST APIs, webhooks, queues and background jobs

**Internationalization** — Arabic-first localization, RTL/LTR correctness, translation-parity checks in CI

**Quality and delivery** — Vitest, Playwright, integration tests, Docker, GitHub Actions, architecture decision records

## Let's connect

Open to frontend and full-stack roles where correctness, bilingual UX and long-term maintainability matter.

[LinkedIn](https://www.linkedin.com/in/nagyramy/) · [ramyhamednagy@outlook.com](mailto:ramyhamednagy@outlook.com)
