# Policies

Public legal pages (privacy policy, terms of service, data deletion instructions) for a Facebook Messenger chatbot, served as static HTML on GitHub Pages. Tracker in `tracker/`; Freya playbook applies (global rules).

## Checks
Must pass before every commit:
- Format: `npx prettier --check .` (fix: `npx prettier --write .`)
- Lint: `npx html-validate "**/*.html"`
- Links: `npx linkinator . --recurse` (0 broken; checks internal and external links. Not in the pre-commit hook: it needs the network.)
- Tests: none (static pages)
- Build: none (files are served as-is)

## Try it
- `python3 -m http.server 8000` from the repo root, then open http://localhost:8000/ and each policy page.
- Live: the GitHub Pages URL once published (record it in `tracker/Spec.md` §4).

## Boundaries
- Never touch: secrets or tokens (Meta app secret, page access token) — they never belong in this repo.
- Ask first: pushes, enabling or changing GitHub Pages, any change to the published policy text (users and Meta rely on it), adding personal contact details to a public page.

## Paths
- Tracker: `tracker/`
- Specs: `docs/specs/` · Plans: `docs/plans/`
- Worktrees: OK (no gitignored files needed to serve the pages)

## Architecture
Plain HTML + one shared CSS file, no build step. Each policy is its own page with a stable URL, because those URLs get pasted into the Meta app settings and must not move.

## Gotchas
- Prettier writes `<!doctype html>` and self-closed void tags (`<meta ... />`); `.htmlvalidate.json` sets `doctype-style` and `void-style` to accept them. Keep pages in Prettier's style; don't change one tool's rules without the other.
