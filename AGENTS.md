# Omni AI Agent Rules

Canonical rules for AI agents working in Omni codebases. See [STYLEGUIDE.md](./STYLEGUIDE.md) for code style conventions. See [ARCHITECTURE.md](./ARCHITECTURE.md) for project structure patterns. See [URL-GRAMMAR.md](./URL-GRAMMAR.md) for the platform-wide URL convention (`@handle` workspaces, `~` admin sentinel).

## General

- Never hallucinate paths, APIs, or environment variables
- Make minimal, focused changes
- Match existing patterns and style
- When scaffolding a new service/app/repo, start from the matching `template-*` in `~/projects/omni/_meta/templates/` (that directory is the source of truth: `ls` it for the current set; the names describe the stack) rather than hand-rolling or ad-hoc copying another product. If none fits, mirror the closest existing fleet service and say so
- Code comments must never end with trailing punctuation (does not apply to doc comments like `///`, JSDoc, TSDoc, etc.)
- No em dashes in any output (use "to", commas, or parentheses instead)
- Never mention competitors by name
- User-facing copy follows [STYLEGUIDE.md#copy](./STYLEGUIDE.md#copy): every count goes through a plural helper (`pluralize`/`formatCount` from `@omnidotdev/providers/copy`, never a hardcoded "s") and is tested at 0, 1, and 2; US English spelling; sentence case for UI labels; spell check by `typos` in CI; grammar checked in review
- Terminology: use "whitelist"/"blacklist", never "allowlist"/"denylist" (applies to code identifiers, env vars, comments, and prose)
- Tenancy terminology: the tenant a user belongs to is a **"workspace"** in all USER-FACING copy (labels, headings, buttons, placeholders, toasts, nav, docs, marketing). It maps 1:1 to an Omni org (see [URL-GRAMMAR.md](./URL-GRAMMAR.md) Rule 9). Keep **"organization"** only in CODE and identity internals (the Better Auth `organization` plugin, `authClient.organization.*`, DB tables/columns, GraphQL fields, `*.organization.*` CloudEvent types, the `workspaceSlug` route param stays as-is). "Team" is reserved for org-internal sub-groups only, never the tenant itself. A creator's public identity is their `@handle` page, never called a "workspace". **Product-owned UI identifiers follow the display term** (normalized fleet-wide 2026-10-18): the React provider/hook/context (`WorkspaceProvider`, `useWorkspace`, the local JWT-claim model type `Workspace` and its `workspaces`/`activeWorkspace`/`personalWorkspace`/etc context fields), the `CreateWorkspaceButton`/`WorkspaceSwitcher`/`WorkspacesConsole` components, and their files (`workspace.context.tsx`, `components/workspaces/`) are named "workspace". **But the Better Auth `organization` entity and every wire/storage/URL contract stay "organization" permanently** - they cannot be renamed without forking Better Auth or breaking cross-service consumers: `authClient.organization.*` and `.organization.` session/result property access, the JWT `claims/organizations` wire key + `OrganizationClaim` type, DB tables/columns, GraphQL fields + `organizationId` args, `*.organization.*` CloudEvent types, authz tuples, generated code, the TanStack route-context `organizations` field, and the `/organizations` route URLs + `$workspaceSlug` param. A nested resource WITHIN a workspace is a **"Resource"** (keyed on `$resourceSlug`), never a second "workspace" level (URL-GRAMMAR Rule 9). Rule of thumb: if an identifier is ours and lives in the product/UI layer, it is "workspace"; if it is Better Auth's, a wire/storage contract, or a URL, it is "organization"
- Every Omni product must have a UNIQUE emoji icon. The icon is how a product is recognized at a glance everywhere it surfaces (nav, docs, footers, launchers, the "Made with `<symbol>` by Omni" credit), so two products sharing an emoji makes them indistinguishable. The catalog is the SSOT (`api-stack/services/api/src/lib/db/catalog/products.ts`) and uniqueness is locked by a test (`src/__tests__/catalog/products.test.ts`); when adding a product or picking an icon, pick one no other product uses. A product icon must also not reuse a REALM's icon (`realmMeta.ts`), since realms and products render side by side. Non-catalog products (internal tools, e.g. bifrost) must also not reuse a catalog product's or realm's emoji. **Every other surface derives the emoji from the catalog, never retypes it**: infra GitHub repository descriptions use `productIcon("<id>")` (the Sync Products workflow mirrors the catalog into infra's `_meta/products.json` every 6 hours, and infra's `catalogIcons.test.ts` fails any description that types a catalog product's emoji by hand or reuses one outside the catalog); FractalProject descriptions come from the same file; the docs site checks product page titles against its vendored catalog (`catalogIcons.test.ts`); apps set `app.config.ts` `icon` to the catalog's. When a product's emoji changes, change it in the catalog only, merge the sync PR, and apply `github-apps`, `github-core`, and `fractal-platform`

## Documentation

- Keep docs in sync with the app: when a change alters user-facing behavior, features, commands, APIs, config, or flows, update the corresponding docs in the same change (product docs, README, a docs site/service, env templates). Applies to every project (Omni services, ThreadsCrush, Thraddies, and the rest)
- If docs covering the changed area exist but you can't update them, say so explicitly rather than leaving them silently stale
- This does not override the "never commit `docs/` without explicit consent" rule: make the doc updates in your working changes and surface them for review
- Order doc sections by the user journey, not by feature grouping or internal model. Sequence pages the way a real user sets up and adopts the product: intro, then getting started, then the setup a user does first (profile, preferences, and anything matching/output depends on), then the core feature loops, then advanced/secondary features, then paid tiers, with reference/utility pages (settings, safety, troubleshooting) pinned last. A feature page should not precede the setup it relies on. This applies to product/end-user and onboarding docs; for reference-heavy or API docs, organize by document type (tutorial / how-to / reference / explanation, per [Diátaxis](https://diataxis.fr)) rather than forcing a single linear journey, and keep reference entries grouped/alphabetized
- When you reorder a docs nav/manifest (e.g. `meta.json`), also reorder any in-page lists that mirror it (intro "Features" lists, overview tables) so the two stay consistent
- Write docs in an **impersonal voice**: address the reader in the second person ("you") or the imperative mood ("Run the server", "Add a script"), and use neutral constructions where neither fits ("The server listens on port 3000"). Do not narrate in the first-person plural (the "editorial we": "we will", "our app", "let's"), and avoid the first-person singular ("I"). This matches the singular-imperative rule for code comments in [STYLEGUIDE.md](./STYLEGUIDE.md). Also drop chatty filler and author asides ("feel free to", "of course", "a bit rough and ready", "more on that later")

## Git

- Follow Extended Conventional Commits (ECC) per [STYLEGUIDE.md#git](./STYLEGUIDE.md#git)
- Never add `Co-Authored-By` lines to commits
- Default branch: `master`

## Changesets and changelogs

Every repo that ships something people use records its user-facing changes with [Changesets](https://github.com/changesets/changesets) and releases through the Changesets release workflow. Changelog history cannot be reconstructed later, and release tags mark exactly what shipped when (rollbacks, incident timelines, public release notes), so start on day one, even while a product is private.

- **In scope**: product apps (web, desktop, mobile), product APIs and services, packages and SDKs (npm or git-dependency), CLIs. When unsure, it is in scope. **Exempt**: IaC (`infra`), stack metarepos, content/meta repos (`golden`, `plans`, docs content), and marketing or docs sites (`*-site`, docs apps), whose changes no reader tracks
- **Setup** (every in-scope repo): `.changeset/config.json` whose changelog `repo` points at the repo itself, plus a `.github/workflows/release.yml` whose release job calls the shared workflow `omnidotdev/.github/.github/workflows/release.yml@master` with `secrets: inherit` (its inputs cover npm publishing, Rust version scripts, and the rest). The shared workflow pushes the version PR with an Omni Release App token, so its checks run without a manual approval. Copy the template that matches: `template-typescript-library` for published packages, `template-tanstack-start` / `template-elysia` for private apps and services (`privatePackages.tag: true` tags the release, nothing is published). A `.changeset/` directory without a release workflow (or one pointing at another repo) is a gap: close it when you find it
- **When to add one**: in the same PR as any change a user, developer, or operator would notice (features, fixes, behavior, API shape, UI copy, performance, security fixes). Skip it for docs-only, test-only, CI, and refactors or dependency bumps with no behavior change
- **Never a CI gate**: a missing changeset must not fail a check. It is a review expectation, not a blocker, so docs or chore PRs (and outside contributors) are never stuck
- **Write it as a short story, for the product's users.** A changeset is public release-note copy, so make it a pleasure to read: a few sentences of clear, well-made, quietly poetic prose that let the reader see the change, never a diff summary. The same voice carries into GitHub Release notes, docs changelogs, and product update posts built from these entries
  - **Clear first**: the first sentence says what changed in plain words, so a reader who stops there still knows. Then say why it matters
  - **Poetic second**: paint the change with one or two concrete images from the product's own world (its name, its motif, what the user actually sees on screen) and with rhythm in the sentences. Earn every image, then stop: no clichés, no hype words ("revolutionary", "seamless", "magic"), no exclamation marks, no emoji, no em dashes
  - **True always**: every image describes something that really ships. A feature that is not live is never described as live, and a fix says what now works, not what was broken inside
  - Impersonal voice (the product and the reader, never "we"). No internal service names, infra, file paths, or ticket links. For security fixes, describe the effect ("Tightened access to tracked links"), never an exploit recipe
  - Examples. A feature: "The home page opens on a painted scene: the castle on a calm winter sea, with snow and a kingfisher in flight through the halcyon days (December 14 to 28), and the harbor town at dusk the rest of the year. The headline and the audit form sit on the painting, and the motion stops for anyone who asks for reduced motion." A fix: "Shared report links lead straight to the report again, instead of stopping at the sign-in door."
- **Bump**: `patch` for fixes, `minor` for features. Breaking changes do not require a major bump; call them out in the changeset body
- **Never release by hand**: no hand-edited versions, `CHANGELOG.md` entries, or tags, and no manual `npm publish`. A release happens only by merging the "version packages" PR the workflow opens

## Pull Requests

- Use the org PR template when creating PRs
- Do not invent custom PR body formats

## TypeScript

Follow [typescript/STYLEGUIDE.md](./typescript/STYLEGUIDE.md). Key points:

- Use `bun` (not npm, yarn, or pnpm)
- Enforce [Biome](https://biomejs.dev) for formatting and linting
- Enforce [Knip](https://knip.dev) for dead code and unused dependency detection

## Rust

Follow [rust/STYLEGUIDE.md](./rust/STYLEGUIDE.md). Key points:

- Use [thiserror](https://docs.rs/thiserror) for library errors, [anyhow](https://docs.rs/anyhow) for application errors
- Return `Result<T, E>`; avoid panics

## Error Handling

- Validate at system boundaries (user input, external APIs)
- Use typed errors; avoid stringly-typed error messages
- Never log secrets, tokens, PII, or full request bodies

## Drizzle

- Table names must be **singular** (e.g. `product`, `order`, `store_setting`), not plural
- Never manually edit migration files, snapshots, or journal
- No custom SQL migrations, all migrations must go through `bun db:generate`
- If a CHECK constraint, index, or other DDL is needed, define it in the Drizzle schema and let `db:generate` produce the migration
- Avoid `pgEnum` for business logic (use `text()` with app-level validation)

## GraphQL

The canonical GraphQL stack for every project on this machine, not only repos under `~/projects/omni`. See [STYLEGUIDE.md#api-design](./STYLEGUIDE.md#api-design).

**Server (API): database-first via [Postgraphile v5](https://postgraphile.org).** Never hand-write the schema (no Pothos, Nexus, or other code-first builders).

- Mount with Elysia + `@elysiajs/graphql-yoga`; the schema comes from a Postgraphile preset in `src/lib/config/graphile.config.ts` (`PostGraphileAmberPreset` + `PgSimplifyInflectionPreset` + `PostGraphileConnectionFilterPreset`)
- Generate the schema from the Drizzle/Postgres tables via `bun graphql:generate` (`src/scripts/generateGraphqlSchema.ts`); always commit `schema.graphql` (it feeds client codegen). Run after `db:generate`/migrate; never edit the output. Pre-compiling an executable schema (`schema.executable.ts` via `exportSchema`) is recommended for pure-CRUD APIs (faster boot), but APIs with custom Grafast plans that close over runtime singletons should call `makeSchema(preset)` at boot instead, rather than wrapping every plan in `EXPORTABLE`
- Custom fields, mutations, and side effects go through Postgraphile/Grafast, not standalone resolvers: `makeExtendSchemaPlugin` for custom fields and mutations, Envelop `onExecute`/`onExecuteDone` hooks for post-mutation side effects (e.g. CloudEvents), `wrapPlans` for query filtering, smart tags (`jsonPgSmartTags`) to hide mutations. Plugins live in `src/lib/graphql/plugins/`
- Inject auth into the GraphQL context (e.g. `@envelop/generic-auth`); never resolve auth per-field by hand
- Bound every list: mount the shared query limits plugin (`createArmorPlugins` from `@omnidotdev/providers/graphql`, or `createQueryLimitsPlugin` from `@omnidotdev/providers/graphql-cost`). A list returns at most 100 rows per request (a `first`/`last` over 100 is refused, a list given neither returns 100), and the cost limit prices each list at the rows it reads, including a `first` passed as a variable. Size an API's cost limit at 25% over the costliest operation its clients send at full pages (floor 10,000), in code and in the deployment's `GRAPHQL_MAX_COMPLEXITY_COST`, and raise the deployment value before rolling out code that needs it

**Client (App): [TanStack Query](https://tanstack.com/query) + [graphql-request](https://github.com/jasonkuhrt/graphql-request) + [graphql-codegen](https://the-guild.dev/graphql/codegen).** Never urql or Apollo Client.

- Write operations as `.graphql` documents under `src/lib/graphql/`; codegen (`codegen.config.ts`) emits React Query hooks to `src/generated/graphql.ts`
- A custom `graphqlFetch` wrapper (`src/lib/graphql/graphqlFetch.ts`) attaches auth; wrap generated hooks with query-options helpers in `src/options/`
- Never rely on an unpaginated list returning everything: a list that can pass 100 rows pages with `after: pageInfo.endCursor` until `hasNextPage` is false. Keep a query cost CI test that prices every app operation with `computeQueryCost` (`@omnidotdev/providers/graphql-cost`) against the API's limit

**Realtime: GraphQL subscriptions.** Normalize client realtime onto GraphQL. Expose subscriptions server-side via Postgraphile LISTEN/NOTIFY using the native v5 `PgSubscriber` (from `postgraphile/adaptors/pg`) plus the grafast `listen` step (note: the `@graphile/pg-pubsub` package is Graphile v4 and does NOT work with v5). graphql-yoga serves subscriptions over SSE by default, so consume them client-side with [`graphql-sse`](https://github.com/enisdenjo/graphql-sse) (use `graphql-ws` only if a WebSocket transport is explicitly mounted). Prefer subscriptions over ad-hoc WebSockets. Reserve raw WebSockets and LiveKit data channels for media or binary transport, and CloudEvents via Vortex for server-to-server events.

## Licensing and pricing

Omni's default split (set 2026-12-13). It is the documented reason the constitution's Principle I ("Open by Default") asks for whenever a product is closed.

- **Developer tooling is open source.** Libraries, SDKs, CLIs, specs and schemas, design-system packages, and developer-facing tools (realms Armory, Codex, Sigil, and SDK-style Reality work) are Apache-2.0 in public repos, self-hostable where there is a server
- **Creator tooling is free, not open source.** Consumer and creator products (realms Kindred and Fabric, e.g. Crystal, Keystone) are free to use on a Free plan, with closed source: `license: "Proprietary"` in the catalog, private repos, no self-hosting promise. Reason: they compete in crowded consumer markets where code is easy to clone, and their value is the hosted service, shared domains, and cross-product integrations rather than the code
- **Paid tiers where they make sense.** Hosted products ship a Free tier plus paid tiers in `planConfigs.ts`. Pure libraries, specs, and CLIs with no hosted component get no paid tier
- **Closed never means locked in.** Closed products still honor User Sovereignty and the Bill of Rights: full export in standard formats, no switching costs, the right to leave. Keep reusable pieces open where it is cheap (UI components in thornberry, export formats, public APIs)
- **Never revoke an open release.** Code already published under an open license stays available under it (Rights 7 and 12). Closing a product applies to future releases only; a repo that was never public can be relicensed freely
- **Other realms decide per product** (Core business suite, Grid platform, Worlds): pick the closer category and record the choice in the catalog entry
- **Keep every surface consistent.** A product's license must agree across its `LICENSE.md`, the catalog (`license`, `selfHostable`, `deploymentMethods`), docs (self-hosting pages), README, and marketing copy. A mismatch is a truthfulness bug: fix all surfaces in the same pass

## Infrastructure

- All infrastructure operations must be reproducible and GitOps-friendly
- Never use one-off imperative commands for cluster state, use declarative manifests
- Secrets: use checked-in scripts that derive values from existing auth (e.g. `gh auth token`) rather than hardcoded tokens

## Startup Warnings

Products must boot successfully with only required env vars set. Optional integrations degrade gracefully:

- Log a warning to stdout on boot: `console.warn("<VAR_NAME> not set, <feature> disabled")`
- Never crash for missing optional config
- Use sensible defaults (free tier, noop providers, stdout fallback)
- Document which env vars are required vs optional in `.env.local.template`

## Share images (Open Graph)

Link previews (Threads, X, LinkedIn, iMessage, Discord, Slack) cache an `og:image` by its URL, often for a week, and some have no refresh tool. Overwriting an image in place leaves stale previews that cannot be fixed. So a share image's URL must change whenever its pixels change, and only then:

- **Static images**: import them so the bundler fingerprints the file (e.g. Vite `import ogImage from "@/assets/og/og.png?url"` gives `/assets/og-<hash>.png`), and build the absolute URL from the app's base URL. Never point `og:image` at an unversioned `public/og.png` that later gets replaced, and never hand-bump a `?v=` query
- **Dynamic cards** (rendered per page, e.g. a creator's card): put a content version in the URL that changes when the card's inputs change, such as a short hash of the fields it renders (name, avatar, banner, headline). Serve the card with a long `Cache-Control` and `immutable`, since a given URL never changes
- Keep the old unversioned path (e.g. `public/og.png`) serving the current image for links already shared, but do not reference it in new `og:image` tags
- `og:image` must be an absolute `https://` URL with `og:image:width`/`og:image:height` (1200x630)
- A hand-designed share image is a brand asset: do not regenerate or restyle it as a side effect of other work. If dynamic cards should match it, change the dynamic cards

## Link product mentions

When UI copy, docs, or emails name another Omni product, or a page or area of the same product, link it to the place that name refers to. Readers should never have to go looking for something the copy just told them about.

- Another product: link to the most specific useful page in that product for the same workspace (e.g. Mantle's "Email is written and sent in Herald" links to the workspace's Herald broadcasts, "reply mailbox connected in Herald" to Herald's settings). Build the URL from the product's configured base URL (an env var with the production default), never a hardcoded host, and open it in a new tab with `rel="noopener noreferrer"`
- An area of the same product ("open a saved view in People", "connect it in Settings"): an in-app link to that route
- Put the link on the name or on the short phrase that names the destination, not on "here" or "click here"
- Link the first mention in a block, not every repeat
- Exceptions: toasts, button labels, page and section titles, and error messages stay plain text (a link there is easy to misclick or cannot be clicked). Copy that names the product only as the subject of a sentence about Mantle's own behavior ("read from Mantle when Herald sends") needs no link once an earlier mention in the block is linked

## Sign-in return path

A signed-out visitor who opens a signed-in page (an email link, a shared link, a bookmark) must land back on that page after signing in, never on the dashboard.

- The auth guard redirects with the page in a `redirect` search param: `throw redirect({ to: "/", search: { redirect: location.href } })` (or to the app's `/signin` route)
- The page it lands on validates the param with `validateReturnSearch` from `@omnidotdev/providers/react` (same-origin relative paths only, so a crafted link can never redirect off-site), sends a signed-in visitor straight to it, passes it as the sign-in `callbackURL`, and starts sign-in on its own with `startSignInOnce` when it is present
- Never hand-roll the check: `safeReturnPath` is the one validator. References: heimdall-app (`_auth.tsx`, `index.tsx`) and keystone-app (`/signin`)

## Access-gated features

When a feature is intentionally restricted to a subset of accounts (whitelist, admin/owner-only, beta testers, dev-mode or config gate), make the restriction visible in the UI to the users who can see it, do not ship it silently gated.

- Show an admin-style indicator on the gated surface: a clear label or badge such as "Admin only", "Restricted", or "Beta", so it is obvious the surface is not shown to all users
- Rationale: an unlabeled hidden feature is easy to forget it exists, accidentally widen to everyone, or misjudge in review. The label makes the limited visibility explicit
- The gate itself is enforced server-side (the label is UX, never the access control), and default to hidden when the gate is unset

## Destructive actions

Any destructive or irreversible user action must be guarded by an explicit confirmation step before the mutation fires. A single click (or misclick) must never permanently delete, remove, revoke, discard, or overwrite user data.

- Applies to: delete/remove/revoke/discard/reset/overwrite/leave/disconnect, hard AND soft deletes (a soft delete still disappears from the user's view), bulk actions, and anything the user cannot trivially undo in the UI
- Confirm with a dialog, not a native `window.confirm`: use the shared `ConfirmDialog` primitive where a product has one (e.g. crystal-app `src/components/ui/confirm-dialog.tsx`), otherwise build one on the product's dialog primitive. Name the specific target in the copy ("Delete tier \"Gold\"?") and state that it cannot be undone
- The confirm button carries the destructive styling (e.g. `variant="destructive"`), the dialog cannot be dismissed while the action is in flight, and the action stays disabled until confirmed
- This is UX, not authorization: still enforce the actual permission server-side
- When adding any new destructive action, wire the confirmation in the same change; do not ship the unguarded action first

### Automated deletion (platform code)

Code that deletes data on its own (retention, purges, garbage collection, lifecycle rules, cleanup scripts) follows the same principle without a dialog to lean on: when in doubt, keep the data.

- **Delete only what a verified backup covers.** A project purge, volume release, or cleanup removes data only when a backup that captured all of it has succeeded and been verified in storage (the object exists and is not empty). Anything not provably covered is kept and labeled with the reason, so a later cleanup can archive it deliberately. Leaking storage is a cost; losing data is unrecoverable
- **Never forget what you failed to delete.** If a delete is refused or errors, keep the record that tracks the object and retry. Dropping the record while the object survives orphans it: it is no longer counted, shown, or cleaned up, and it outlives its stated retention
- **Retention always keeps the newest good backup**, whatever its age or count, so a paused or sleeping resource never ages out its last recovery point
- **Check the storage provider's real semantics** before writing retention or lifecycle logic. Locks, versioning, delete markers, and error codes differ between providers; read the provider's docs and verify against the live bucket rather than assuming S3 behavior (found 2026-11-27: Fractal retention assumed S3-style delete markers on an R2 bucket with a 14-day lock, so every refused delete orphaned its backup for 90 days)
- **Dry-run first.** One-off cleanup scripts default to a dry run that prints what they would delete per owner (counts and sizes), and only delete with an explicit `--apply` after a human reviews the numbers
- **Back up before mutating production data**, and keep the backup until the change is verified

### Review before shipping risky changes

Changes that delete data, touch credentials or tenant isolation, or alter backup and restore get a separate review before they ship, by a reviewer (person or agent) that did not write the change and is given the code, not the author's conclusions.

- **Data-loss review:** look for any path where data is removed before it is safely captured: races, swallowed errors, retries, restarts mid-operation, and every entry point (UI, API, admin, direct cluster access)
- **Live-state regression review:** check the change against the real objects it will act on (every live service, policy, database, and secret it touches, read-only) and name anything that would break, rather than reasoning from the code alone
- Fix what the review finds and review again until it is clean. Roll out one step at a time (permissions before the code that needs them) and verify health after each step

### Revoking credentials

Revoking a credential can take down far more than the one value you meant to kill. Before any revoke, rotation, or deletion of a token, key, or grant:

- **Map the grant, not just the value.** Find everything that shares the credential's issuer: the same OAuth app and user, the same GitHub App installation, the same account-level token. Checking that the exact value is not reused elsewhere is not enough
- **Never revoke an OAuth-app token** (GitHub `gho_`, such as a GitHub CLI token) through the credentials revoke API or the authorized apps page. That ends the whole authorization, so every token the app ever issued to that user dies at once (found 2026-11-28: revoking one old GitHub CLI token signed out the owner's local `gh` and killed three CLI tokens stored in IaC). To retire one, remove it from every config and let it lapse
- **State the blast radius and get explicit approval** before revoking anything that is not a credential you just minted yourself
- **Never store CLI or OAuth-app tokens in IaC or cluster config.** Use GitHub App installation tokens minted per use, or fine-grained tokens where an App cannot work

## Empty states

An empty state is a starting point, never a dead end. Every empty list, table, or panel must tell the user what belongs there and hand them the control that fills it.

- **Carry the action, don't describe it.** When the user can resolve the empty state, render the action as a real control: a button that opens the create form, or a link to the page where it happens. Copy that names another surface without linking to it ("Use a future send time in Compose") is a defect
- **Lead with the missing prerequisite.** If the action needs something that does not exist yet (a broadcast needs an audience and a verified domain), point at that first, so the user is never sent into a form they cannot complete
- **"Nothing yet" is not "nothing matches".** When a search or filter is active, say so and offer "Clear filters" instead of the first-run copy
- **Gated states link to the upgrade path**, not just a sentence saying a plan is required
- **Respect permissions.** Do not offer an action the viewer cannot take; say who can
- **Passive states may omit the action.** Lists the system fills on its own (suppressions, audit events) explain what will populate them; link to the docs or settings that control them when one exists
- **Errors are not empty states.** A failed load shows a generic, actionable message with a retry, never the empty-state copy and never a raw error
- Use the product's shared `EmptyState` primitive with its action slot (e.g. herald-app `src/components/EmptyState.tsx`, `action` / `secondaryAction`); do not hand-roll one per page

## Form controls and responsive layout

Every UI must look finished at phone width and use the design system's controls, never browser defaults.

- **No raw `<select>`.** Use Thornberry's `NativeSelect` (`@omnidotdev/thornberry/native-select`) for plain form choices, or Thornberry's `Select` when options need custom rendering. An unstyled native dropdown next to styled inputs is a defect
- **Use the shared input primitives** for text inputs, textareas, checkboxes, and switches; don't hand-roll a per-page `inputClass`
- **Rows wrap.** Any horizontal row of controls (filters, rule builders, form rows, toolbars, header actions) uses `flex-wrap` with a gap, and its children are `min-w-0` so they can shrink. No fixed widths inside flex rows unless the row wraps
- **Long values never overflow.** Emails, URLs, ids, keys, DNS records, and other unbroken strings get `break-all` or `truncate` (with the full value available, e.g. a title or copy button). Tables sit in an `overflow-x-auto` wrapper; dialogs never exceed the viewport
- **Check at 375px and desktop width** before shipping a UI change
- **Form values must be what users expect to read.** Never show a half-parsed value (e.g. `Name <local` from splitting `Name <local@domain>` on `@`): parse structured values properly and split them into labeled fields

## Emails

Every email a product sends (transactional, security, billing, notifications, marketing) must be something a reader can act on without guessing. Applies to new emails and to any change to an existing one.

- **Every instruction carries its link.** If the copy tells the reader to do something ("reset your password", "add a card", "choose a plan", "turn notifications off", "view the submission", "apply again", "contact support"), that phrase links to the exact page that does it. Never point at a page in words only
- **Links must work for the reader they reach.** Check each link resolves (no 404, no redirect to a landing page). A signed-out reader who clicks a deep link must land on that page after signing in: keep the target through sign-in as a validated same-origin path, never an open redirect. Links are lowercase and never carry secrets or PII
- **Support is reachable.** Write support@omni.dev (or the product's support address) as a `mailto:` link in HTML. If the email invites a reply, set `Reply-To` to an address someone actually reads, and confirm a test reply arrives
- **Plain text matches HTML.** The text part lists every URL the HTML links, so text-only clients still work
- **Copy matches what the code does.** Never promise behavior that does not exist ("we will retry automatically", "nothing is deleted"). State consequences plainly (what happens, when, and what the reader can do), and keep specifics that may change (reminder schedules, grace windows) in the Terms rather than the email
- **One email per event.** When two services both react to the same event (e.g. a product and a central decision service), only one sends
- **No internals, no prices that may drift.** No service names, IDs, stack traces, or raw errors; link the plan page rather than quoting prices that the catalog can change
- **Demo before a customer sees it.** Send a `[Demo]` copy to the owner's own inbox and get an OK before the first real send of a new or hand-written email. Never put a customer's address on a command line next to their name; resolve it inside a script and print it masked

## Account deletion and billing

A deleted account or workspace must never be charged again. Applies to every product that bills through a payment processor (Stripe or any other), directly or through Aether, and to every path that deletes a user or a workspace (self-serve, admin, data-deletion callbacks, retention sweeps, scripts).

- **Ask the processor, never only the local row.** On deletion, find every subscription that can still charge by querying the processor for the account's customers (the customer ids on file AND a processor-side search on the metadata the product stamps, such as `metadata['userId']`), then list each customer's subscriptions with every status. Cancel all that are not already terminal (in Stripe, anything but `canceled` and `incomplete_expired`, so `past_due`, `unpaid`, `paused`, and `incomplete` count). Never gate the cancel on a locally stored status: a stale row is exactly how a deleted account keeps being charged. For Connect, list on the connected account and cancel only the subscriptions the product created (match its own metadata; one platform account can host several products)
- **Purge only after the cancels succeed.** A lookup or cancel that failed for any reason other than "already canceled / no such subscription" (network, rate limit, outage, a key missing permissions) blocks the hard delete of the user, the workspace, and the customer mapping. Surface the failure so it is retried (a pending-deletion sweep, or a non-2xx so the sender redelivers); never drop the only record that would let anything find the subscription again
- **Run an orphan-subscription reconciler.** Every billing system runs a daily job that lists the processor's chargeable subscriptions and flags any whose customer maps to a deleted or missing user or workspace. It alerts Omni staff (a `<product>.billing.orphan_subscriptions_found` CloudEvent for Omni products, a Herald email to `BILLING_ALERT_EMAIL` elsewhere), starts in dry-run mode, and only in enforce mode cancels orphans, immediately with no proration and no final invoice. It never cancels on a lookup error or a subscription it cannot map; those are reported for a human
- **Test the stale-row case.** Deletion tests must cover a local row that says canceled (or points at an old subscription) while the processor still has a live one, and a customer found only through the processor search

## Loading states

Never render a state that depends on data before that data has loaded. An empty state ("No sites yet", "Create your first..."), onboarding or a template picker, a blank or default form, "not found" / "no access", a sign-in prompt, or a plan/badge must never flash while the query, session, or route data that decides it is still pending.

- Model three states: loading, empty, and data. Show empty only after the fetch resolved with nothing
- While loading, show the app's skeleton/placeholder, or keep the previous content on screen
- Derive pending state on the first render (from the query status, the URL, or the route loader), never from a flag set in a `useEffect`, which leaves the first paint on the wrong branch
- Treat unknown as unknown: `data ?? []` is not "empty", `!data` is not "none", and an unresolved session is not "signed out"
- TanStack Query v5: a disabled query (`enabled: false`) stays `isPending` with `isLoading` false, so gate on `isPending` (or the input that enables it), not `isLoading`
- Await route loaders (`ensureQueryData`) for data the first paint needs, so SSR and hydration render the real branch

## Cross-product data ownership

Every kind of data has exactly one owning product. This is what keeps cross-product features (through Lattice or otherwise) from turning into sync bugs, drift, and two half-built versions of the same feature. Full rationale and the ownership map: [ARCHITECTURE.md#cross-product-data-ownership](./ARCHITECTURE.md#cross-product-data-ownership).

- Other products read the owner's data through its API (later through Lattice, extending the owner's entity), or keep a read-only projection fed by the owner's CloudEvents. Never a writable copy
- Never build a second UI in another product that creates or edits the owner's records on its own: call the owner's API to create a draft and link to the owner's UI
- Consent belongs to the product that collected it; other products honor it and report opt-outs back
- Before building a feature that touches another product's kind of data, check who owns it and build it there. A feature found living in the wrong product is a gap to close with a migration plan, not a pattern to copy

## CloudEvents

All inter-service events follow the [CloudEvents](https://cloudevents.io) spec, routed through Vortex via `@omnidotdev/providers`.

- Source format: `omni.<product>` (identifies the product, not the deployment unit)
- Event type format: `<product>.<entity>.<action>` (e.g. `aether.subscription.changed`)
- Always use `createEventsProvider` from `@omnidotdev/providers`, never publish to Iggy directly
- Set `source` once at provider init in `src/lib/providers/index.ts`; all `events.emit()` calls inherit it
- Event schemas are registered in the Vortex seed file or in-service via `registerSchemas()` at boot

## Testing

Follow [STYLEGUIDE.md#testing](./STYLEGUIDE.md#testing).

## Dependencies

Follow [STYLEGUIDE.md#dependencies](./STYLEGUIDE.md#dependencies).
