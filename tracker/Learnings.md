# Learnings

Inbox for gotchas found during work. Review & ship moves proven ones to `CLAUDE.md` Gotchas and deletes the rest.

- Prettier lowercases `<!doctype html>` and self-closes void tags; html-validate defaults reject both. `.htmlvalidate.json` sets `doctype-style` and `void-style` to match. Write pages in Prettier's style.
