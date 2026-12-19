# ai-coding-rules

Portable rules for AI coding assistants I use day to day. They encode Clean / Hexagonal architecture, Clean Code defaults, a page-local hexagonal UI layout, and agent engineering policies so agents keep structure consistent across projects.

- **Cursor** rules live in [`.cursor/rules/`](.cursor/rules/) and are set to `alwaysApply: true`.
- **Claude Code** agents, rules, and skills live in [`.claude/`](.claude/).

## Override model

If a consuming project has `ARCHITECTURE.md` (or architecture docs it links), **that wins** for folder names, module maps, shared-kernel shape, routes, and exceptions. These rules fill in only where the project is silent. Comment *style* still follows the high-level comments rule even when project docs say where comments belong.

## What the rules enforce

### Clean / Hexagonal architecture (`clean-architecture.mdc`)

Default feature layout with inward dependencies:

```text
domain/            # entities, value types, domain errors — pure
application/
  ports/           # interfaces the app needs
  use-cases/       # one user intention each
  services/        # optional multi-step app logic
infrastructure/    # adapters: DB, HTTP clients, vendors
presentation/      # HTTP/CLI/UI adapters into use cases
wiring/            # factories that bind ports → adapters
```

- Features may depend on a shared platform/kernel; platform must not depend on features; features must not import each other.
- Application code depends on ports; wiring binds implementations (DIP).
- SOLID defaults: small use cases and ports, new integrations as new adapters.

### Structure and cohesion (`clean-code-structure.mdc`)

- Newspaper / top-down ordering: caller above callee; related helpers stay next to their callers.
- Classes and modules organized by visibility; prefer private internals.
- Size measured by responsibility (SRP), not line count. Vague names (`Manager`, `Utils`) signal too many jobs.

### Functions, naming, and errors (`clean-code-readability.mdc`)

- Names express purpose, not implementation.
- Command–Query Separation: a function either changes state or returns data, never both.
- Do not mutate inputs; return new values.
- Prefer exceptions (or idiomatic error types) over error codes; avoid returning/passing `null` unless an external API forces it.

### Objects, data, and systems (`clean-code-objects-and-systems.mdc`)

- Separate objects (behavior, hidden data) from data structures / DTOs; avoid hybrids.
- Law of Demeter: ask the owner of the data; do not reach through object graphs.
- Construct dependencies at the edge (composition root); runtime code receives them.
- Domain stays framework-agnostic; infrastructure behind adapters.

### High-level comments (`high-level-comments.mdc`)

- Short comments that explain **intent and role** in about two lines — not line-by-line narration.
- Prefer them at entry points, non-obvious orchestration, ports/APIs, and tricky domain rules.
- Skip comments that restate identifiers; remove outdated commentary.

### UI page hexagonal layout (`ui-hexagonal-pages.mdc`)

One folder per page/route:

```text
pages/<page>/
  <Page>Page.tsx    # thin composition
  components/       # presentational React only
  application/      # hooks, orchestration, ports
  infrastructure/   # page-local HTTP/API adapters + DTOs
```

- Presentational components do not fetch or own API modules.
- Do not share another page’s `infrastructure/` or `application/`; do not grow a god `api.ts`.
- Prefer local page state unless the project already standardizes a shared store.

## How to use

Copy the rule files into a project:

```bash
mkdir -p path/to/project/.cursor/rules
cp .cursor/rules/*.mdc path/to/project/.cursor/rules/
```

Or clone / submodule this repo and point Cursor at the pack (or copy from the submodule into the project’s `.cursor/rules/`).

## How to update

1. Edit the `.mdc` files in this repo.
2. Commit and push to `main`.
3. Re-copy (or pull the submodule) into each consuming project.
