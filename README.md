# Hi, I'm Ramy Nagy

Software Engineer at Smartly Technologies, building production web products with TypeScript, Angular, React, Next.js, Node.js and .NET.

I work on workflow-heavy business software — regulatory licensing portals, newsroom systems, omnichannel messaging platforms and SaaS billing foundations — with a focus on Arabic-first bilingual interfaces, dependable RTL behaviour, and code that stays maintainable as the product grows.

[LinkedIn](https://www.linkedin.com/in/nagyramy/) · [Email](mailto:ramyhamednagy@outlook.com) · Cairo, Egypt

## What I build

- Data-heavy regulatory, editorial and operational products: complex multi-step forms, spreadsheet and document generation, media pipelines, role-based access, audit trails
- Omnichannel messaging systems on top of the WhatsApp Cloud API, Meta Graph API, Telegram and web chat
- SaaS foundations: versioned plans, entitlement checks, usage metering, trials, self-serve signup and internal admin tooling
- Arabic/English interfaces with reliable RTL/LTR behaviour and translation-parity gates in CI
- Typed frontends and backend services covered by unit, integration and end-to-end tests, shipped through CI/CD

## Selected work

### Omnihub — omnichannel messaging & SaaS platform · Private product

A workspace where teams run customer conversations across WhatsApp, Telegram and web chat alongside AI agents and visual workflows, built as a Next.js/Bun monorepo. I shipped **73 pull requests and 132 commits** across 54 tracked tickets between September and December 2026, spanning backend, frontend, design system and deployment.

**What I contributed**

- **Messaging core.** Designed a normalized message format with a per-channel capability map and graceful fallbacks, so one pipeline serves WhatsApp, Telegram and web chat. Built the outbound queue with retries, a failed state, per-message retry and a cron sweep, plus full inbound coverage with media persisted on arrival.
- **WhatsApp business rules.** Implemented 24-hour service-window tracking and enforcement, with template fallback for both workflow runs and the AI agent, and opt-out keyword handling with confirmations and an opted-out list.
- **Meta integration.** Built Embedded Signup end to end — token exchange, phone-number registration and webhook subscription — a shared Meta webhook endpoint with routing, signature verification and deduplication, WhatsApp Coexistence support, number status sync and display-name change requests, template management through Meta's Graph API with status webhooks, and audit entries plus the data-deletion callback.
- **Agent inbox.** Made long conversations load fast and scroll smoothly, added auto-scroll with a new-messages button, unread divider and quote jump, message grouping with dates, delivery ticks, sender labels and system events, file sending from the composer, a responsive tablet/phone layout, and right-to-left Arabic in messages, composer and notes.
- **Channel configuration UI.** Shipped the template editor with a shared WhatsApp phone-frame preview and pre-submission checks, the business profile tab with live preview saved back to Meta, the number overview page, and welcome message / ice breakers / commands / routing.
- **SaaS plans & entitlements.** Modelled plans as versioned configuration with a Legacy plan for existing organizations, built the single entitlement check every gated feature calls and the add-ons it points at, usage metering (events, monthly active contacts, an AI credit ledger), self-serve signup on a 14-day trial, trial reminders and read-only mode at expiry, limit warnings and upgrade prompts, the usage page, and an internal admin portal for plan versions, organizations and overrides.
- **Account surfaces.** Delivered signup, email verification and organization setup, login, password reset, profile and security, organization settings and members with roles and seats, and the trial / past-due / read-only / suspended / cancelling account states.
- **Broadcasts.** Built the Broadcasts surface in English and Arabic, let a thread with no workflow of its own fall back to the number's, offered the customer's custom fields in the workflow Facts panel, and surfaced the broadcast a message answers as a fact to the Message from Customer block. Later gave the list the shared search, sort and filter toolbar the other resource pages use, with its filter state held in the URL.
- **Workflow blocks & AI.** Added media and interactive content to the Reply to Customer and Reply and Wait blocks, a Send WhatsApp Template block exposing a "window open" output, and vision support on the Agent block.
- **Workspace redesign & design system.** Rebuilt the product's chrome — an icon-rail sidebar, an app-wide top bar, page headers standardized on an icon chip, and one brand palette and control sizing across every page — then redesigned Conversations, Channels, Agents and Teams, Knowledge bases, the Workflows grid and the Global Inbox toolbar on top of it. Later consolidated the result into the shared component package: one grey button, one page-header title class, header actions and empty-state calls to action on that same grey chip, and corner radii spelled as scale tokens instead of the arbitrary pixel values that happened to resolve to them.
- **Full-product Arabic localization.** Translated the entire workspace to Arabic over roughly 49 commits — the nav rail, Conversations, Tickets, Customers, Agents and teams, Reporting, Global Inbox, Logs, Tables, Files, Knowledge bases, Home, the workflow editor, Integrations and Skills, MCP servers and tools, Sandboxes, the BYOK key manager, Secrets, Teammates roles, Plan usage and every Meta settings section — and fixed the RTL layer underneath it, so column values sit at the start of their own column and a clipped-edge fade follows the direction of the text it is fading rather than always the same edge.
- **Keeping the translation from rotting.** Found three separate relative-time implementations, the one seventeen workspace surfaces used being English-only — so Customers, the ticket list and history, and every Meta settings tab rendered English timestamps under Arabic — and replaced all three with a single locale-aware formatter. Then added two baselined CI ratchets, one for hardcoded strings and one for right-to-left safety, so a new screen cannot ship with its copy typed into the JSX or with an alignment that pins content to the wrong edge, and the recorded counts can only go down.
- **Deployment.** Reworked the GitHub Actions workflows and Docker files for the self-hosted deployment and fixed the production runner targeting.

**TypeScript · Next.js 16 · React 19 · Bun · Turborepo · Drizzle ORM · PostgreSQL · Better Auth · Zod · TanStack Query · Zustand · Socket.IO · Tailwind CSS · WhatsApp Cloud API · Meta Graph API · Telegram Bot API · Trigger.dev · OpenTelemetry · Biome · Vitest · Docker · Helm · GitHub Actions**

### GasReg — regulatory licensing & reporting portal · Private product

An Arabic-first portal for gas-market licensees to apply for licenses, submit recurring regulatory datasheets, file complaints and settle fees with the regulator. I shipped **112 pull requests and 139 commits** across 30 tracked tickets between August and October 2026, working over the whole Angular application.

**What I contributed**

- **Regulatory datasheet engine.** Built and maintained dozens of datasheet editors (Forms 100–338) reproduced cell-for-cell from the regulator's official Excel and Word templates. I introduced an ordered column-spec architecture so a register's row type, form controls, table headers, paste parser, workbook cell map and export arrays all read from one source instead of being redeclared at seven sites — closing a class of silent column-order regressions that type-checked cleanly and only failed at runtime.
- **Excel round-tripping.** Implemented bulk matrix paste from Excel (handling merged rows, header rows and partial matrices) and ExcelJS workbook exports that match the source datasheet exactly, including print margins, column widths and row layout across every form.
- **Computed fields and derived totals.** Made MMBTU a computed field across the technical department forms, added derived read-only total and rate rows that reproduce the workbooks' own formulas without ever persisting them, and split entry/exit and gas-engine tables to one table per station.
- **Licensing & request workflows.** Delivered the print/upload flows for Forms 1, 6, 7, 9 and 10, conditional tabs per request type, granular per-file attachment upload, and the modification / waiver / assignment (تنازل) request variants.
- **Settlement.** Decoupled settlement from individual licenses to the company level, added settlement year, per-license totals sourced from Form 1, and actual-total entry.
- **Complaints & chat.** Built viewing and downloading of chat attachments, scoped by complaint record, against the backend's download endpoint.
- **Platform work.** Fixed two-factor-auth role resolution and code entry, attached `x-user-id` / session-token headers to the Node forms API, and built a Settings toggle that switches the API base URL between UAT and Production at runtime — with Playwright smoke coverage for both environments.
- **Delivery.** Maintained the GitHub Actions PR gate, UAT and production workflows plus an i18n parity check, and documented non-obvious decisions as ADRs alongside the code.

**Angular 21 · TypeScript · PrimeNG · Tailwind CSS · Transloco (ar/en RTL) · RxJS · ExcelJS · PizZip · Vitest · Playwright · oxlint/oxfmt · pnpm · GitHub Actions**

### Akhbar Al Khaleej — newsroom publishing platform · Private product

The editorial system behind an Arabic daily newspaper: a .NET clean-architecture backend with an Angular newsroom front end for writing, illustrating and publishing articles across web and print. I shipped **32 pull requests and 48 commits** between September and October 2026, working across both halves of the stack.

**What I contributed**

- **News editor.** Split a monolithic editor into focused components — autosave status, image attachment list, local draft recovery panel, headline options, tag suggestions — on top of a ProseMirror-based rich text editor, and built the tag-tree browser for picking tags from a hierarchy.
- **Social card template renderer.** Built the canvas compositor that renders branded article cards over artwork frames, and the four templates on it: the standard blue news card, «خبر عاجل» breaking-news quote card, «إنفوجراف + نسبة مئوية» infographic card, and the opinion-article quote card — including tracing the «عاجل» ribbon onto the delivered artwork. Backed on the server by template contracts, EF Core migrations, a render store and API integration tests.
- **Image pipeline.** Delivered a library-first image picker with main/secondary album filters, crop-on-upload with its own crop-math module (fixing overlay misalignment and handle inversion), a watermark settings panel, batch upload under a general title, filename editing, thumbnail previews with MIME labels, album attachment from the editor, and re-editing crop and watermark on existing photos.
- **Design system.** Extracted shared Pager and page-header components, standardized spacing, colours, radii, layers and breakpoints as tokens, self-hosted the Arabic typefaces (GE SS Two, Greta Arabic), added dark mode and reduced-motion support, made lists and admin tables responsive below 900px, and fixed toast expiry and severity semantics.
- **AI-assisted editorial tools.** Built a typed AI service client and the editor surfaces on it: verifying an article against selected news agencies, and finding similar news across sites from a single button.
- **Print integration.** Defaulted the InDesign edition to the nearest date rather than exactly tomorrow, and trimmed display-tag sections the newsroom did not use.

**Angular 22 · TypeScript · SCSS design tokens · ngx-editor / ProseMirror · Lucide · tus resumable uploads · Vitest · ESLint/Prettier · C# / .NET (Api · Application · Domain · Infrastructure · Persistence) · EF Core · T-SQL · .NET integration tests · GitHub Actions**

## Technical focus

**Frontend:** Angular, React, Next.js, TypeScript, PrimeNG, Tailwind CSS, SCSS design systems, TanStack Query, Zustand, RxJS

**Backend and data:** Node.js, Bun, C# / .NET, PostgreSQL, Drizzle ORM, EF Core, REST APIs, webhooks, queues and background jobs

**Integrations:** WhatsApp Cloud API, Meta Graph API, Telegram Bot API, Excel/Word generation, media and upload pipelines

**Internationalization:** Arabic-first product localization, RTL/LTR layout correctness, translation-parity checks in CI

**Quality and delivery:** Vitest, Playwright, integration tests, GitHub Actions, Docker, Helm, Biome, oxlint, Prettier, ADRs

## Currently

- Software Engineer at Smartly Technologies.
- Interested in frontend and full-stack work where correctness, bilingual UX and long-term maintainability matter.

## Let's connect

I enjoy taking tangled domain requirements and turning them into software people can actually operate. Find me on [LinkedIn](https://www.linkedin.com/in/nagyramy/) or reach me at [ramyhamednagy@outlook.com](mailto:ramyhamednagy@outlook.com).
