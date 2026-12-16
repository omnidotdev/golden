# TypeScript & React Style Guide

If this conflicts with root `STYLEGUIDE.md`, **this file takes precedence**.

## Tooling

- **[Biome](https://biomejs.dev)** for formatting and linting
- **[Knip](https://knip.dev)** for dead code and unused dependency detection
- **[bun](https://bun.sh)** for package management and scripts
- `bun lint` / `bun test` exposed in all projects

## Pre-commit Hooks

Run in order via [husky](https://typicode.github.io/husky):

1. `typos` on staged files - spell check (warns and skips when the binary is not installed; CI always runs it, see [Copy](../STYLEGUIDE.md#copy))
2. `bun knip` - catch unused code/dependencies
3. `bun biome check --write --staged` - format and lint
4. `bun tsc --noEmit` - type check

## TypeScript

- Strict mode always
- Prefer `type` over `interface` (use interface only for declaration merging)
- Avoid `any` (use `unknown`)
- Prefer union types over enums
- Use `satisfies` for type narrowing with inference

## Exports

- One export per file, `export default` at bottom
- Named exports allowed for: config files, barrel files, type definitions
- Barrel files must be small and explicit

## Imports

Use `@/` for internal imports:

```ts
import { db } from "@/lib/db";
```

Order (Biome enforces):

1. Node/Bun builtins
2. External packages
3. Internal modules (`@/*`)
4. Relative imports
5. Type imports (separated)

Avoid wildcard imports except for namespaced libraries (e.g. Radix primitives).

## Naming

- **PascalCase**: Components, types
  - Preserve acronyms/initialisms in uppercase: `CTABanner`, `SEOMetadata`, `URLParser` (not `CtaBanner`, `SeoMetadata`, `UrlParser`)
- **camelCase**: Variables, functions, hooks
- **SCREAMING_SNAKE**: True constants (exported only)
- **Booleans**: prefix with a copula/auxiliary so the name reads as a yes/no question - `is`, `are`, `has`, `have`, `should`, `can`, `will`, `did` (e.g. `isPublic`, `areLoaded`, `hasAccess`, `shouldRetry`, `canEdit`). Applies to variables, props, state, and boolean-returning functions. Avoid bare nouns/adjectives (`public`, `loaded`, `access`) and negated names (`isNotPublic` - prefer `isPublic` and negate at use).

File names:

- Multi-word names use **camelCase**, never kebab-case: `nordicPerformance.ts`, `stripeWebhook.ts` (not `nordic-performance.ts`, `stripe-webhook.ts`)
- Components: `ComponentName.tsx` (PascalCase, matching the component)
- Hooks: `useThing.ts`
- Utils: `thing.ts` / `thingHelper.ts`
- Tests: `*.test.ts`

## Error Handling

- Return `null`/`undefined` for expected failures (not found, empty results)
- Throw for unexpected failures (network errors, invalid state)
- Use typed error classes for domain-specific errors
- Error boundaries at route level minimum; component-level for isolated failures

## React

- One component per file
- Props type when non-trivial
- Prefer local state; context sparingly
- Use the project's CSS framework (e.g. Panda, Tailwind); avoid raw inline styles except for dynamic values

## Accessibility

- Semantic HTML first (`button`, `nav`, `main`); ARIA only when needed
- All interactive elements keyboard accessible
- Visible focus states; never `outline: none` without replacement
- Images need `alt`; decorative images use `alt=""`
- Form inputs need associated labels

## JSDoc

Common divergence points, normalized:

- **`@returns`** not `@return` (TypeScript convention)
- **No blank line** between description and tags
- **Hyphen after param name**: `@param name - Description`
- **Period at end** of descriptions
- **Skip obvious docs**: don't document self-evident params/returns
- **`@throws`** not `@exception`
- **`@example`** with language identifier:
  ````ts
  /**
   * Parse a timestamp.
   * @param input - ISO 8601 string.
   * @returns Parsed date or null if invalid.
   * @example
   * ```ts
   * parseTimestamp("2024-01-01T00:00:00Z");
   * ```
   */
  ````

## Libraries (publishable packages)

- **Externalize every peer/optional dependency** (and its subpaths) in the bundler config so it is never inlined into the published artifact. If it is declared in `peerDependencies` (or `peerDependenciesMeta.optional`), it MUST be in the bundler's `external` list. The consumer resolves it; you do not ship it.
- **Separate bundles need their own `external` config.** Web Worker chunks (`new Worker(new URL(...))`), and any secondary entry, are bundled independently. Add the same external rule to `worker.rollupOptions.external` (Vite) etc., not just the top-level `rollupOptions.external`.
- **A passing build does NOT prove externalization** - an inlined dependency still compiles. Verify after building: check the output/asset sizes and confirm heavy deps remain as `import("pkg")` / bare imports in the emitted files. (Real incident: a `68 MB` ONNX worker asset shipped to every consumer because `onnxruntime-web` was an optional peer dep but absent from the `external` list; the build was green the whole time.)
- Keep `external` as a single shared predicate reused across main + worker configs so the lists cannot drift.

## Discouraged

- `any` without justification
- Giant barrel re-exports
- Wildcard imports (prefer explicit)
- Inline styles (except dynamic values)
- Files growing unwieldy (split them)
