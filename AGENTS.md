# Codex Project Instructions

## Scope

- Work inside this project folder unless the user explicitly asks otherwise.
- Do not read, print, modify, or commit `.env`, `.env.local`, or files containing secrets.
- Do not delete files unless the user explicitly approves deletion.
- Ask before installing packages, accessing the internet, or running network commands.
- Before editing, briefly state which files you plan to inspect or change.
- After editing, summarize what changed and list files touched.

## Name

- The canonical name is Maylyn.
- Use `Maylyn` anywhere a name placeholder is needed.
- Do not use previous names in content, code, filenames, metadata, examples, or documentation.

## Required Context

- Read `PRODUCT.md` before making product, copy, information architecture, or positioning changes.
- Read `DESIGN.md` before making layout, visual, typography, CSS, or component changes.
- Read the relevant source files before editing them.
- Preserve the editorial personal-brand register described in `PRODUCT.md` and `DESIGN.md`.

## Coding Workflow

- Prefer simple static HTML and CSS unless the user asks for a framework.
- Keep changes scoped to the request.
- Use `rg` or `rg --files` for project search when available.
- Use `apply_patch` for manual edits.
- Do not revert user changes unless explicitly requested.
- Run focused checks when useful, such as opening the HTML locally, checking links, or searching for forbidden names/patterns.
- If Impeccable is installed, use it inside Codex for design work rather than treating it only as a checker.
- Use `$impeccable init` to refresh design context, `$impeccable craft` for new pages or major features, and focused commands such as `$impeccable typeset`, `$impeccable layout`, `$impeccable polish`, and `$impeccable live` for refinement.
- Before shipping, run `$impeccable critique` and `$impeccable audit`; use `$impeccable clarify` and `$impeccable harden` when copy clarity or production edge cases matter.
- Codex is responsible for reviewing and applying issues raised by Impeccable, especially P0 and P1 findings, while preserving `PRODUCT.md` and `DESIGN.md` as the source of truth.
- If Impeccable is not available, perform a manual Codex audit against `AGENTS.md`, `PRODUCT.md`, and `DESIGN.md`.

## Design Guardrails

- This is an editorial personal-brand site, not a SaaS landing page.
- Avoid pill CTAs, purple gradients, glass panels, stock imagery, logo walls, and generic consultant-site patterns.
- Typography, spacing, and restraint carry the brand.
- `PRODUCT.md` and `DESIGN.md` override generic template defaults.
