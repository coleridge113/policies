## >>> WHERE WE LEFT OFF (2026-12-09) <<<
Branch: feat/policy-pages
State: all tasks done, checks green. Link check: `npx linkinator . --recurse` (the plan's `--skip` regex scanned 0 links) found 8 links, 0 broken. NEXT: user trial. Earlier note: Gap fixed: added `.htmlvalidate.json` (lowercase doctype, self-closed void tags) because Prettier rewrites those and html-validate's defaults reject them; pages use `<!doctype html>`.
Ready to try.

# Policy pages plan
Spec: [2026-12-09-policy-pages-design.md](../specs/2026-12-09-policy-pages-design.md). Execution: main session.

All copy comes from the spec's Decisions and Behaviour sections; use its exact values (TestBot, Joseph Coleridge, josephcoleridge@gmail.com, 90 days, 30 days, age 13, OpenAI, RA 10173, National Privacy Commission, Philippines / Metro Manila). Every page: `<!DOCTYPE html>`, `lang="en"`, viewport meta, `<title>` "TestBot – <Page>", links `style.css`, a nav to Home / Privacy / Terms / Data deletion, "Effective date: <build date>", footer with the `mailto:` contact. No scripts, no external resources. There are no unit tests (static pages); each task's check is `npx prettier --check .` plus `npx html-validate "**/*.html"`.

## Task 1: Shared style and index
Files: create `style.css`, `index.html`
Do: system font stack, max-width ~42rem centred column, comfortable line height, readable link colours, works at 375 px. Index: one line saying what TestBot is (a test Messenger chatbot that replies using OpenAI) and links to the three policy pages.
Tests: none (no logic).
Done when: checks pass; http://localhost:8000/ renders; nav links point at `privacy.html`, `terms.html`, `data-deletion.html` (they 404 until later tasks).
Review: no

## Task 2: Privacy policy
Files: create `privacy.html`
Do: the sections listed under "Privacy policy sections" in the spec, in that order, as `<h2>` headings. Link Meta's privacy policy (https://www.facebook.com/privacy/policy/) and OpenAI's (https://openai.com/policies/privacy-policy/). Link `data-deletion.html` from the rights section (risk 4).
Tests: none.
Done when: checks pass; page names TestBot and links the deletion page.
Review: no

## Task 3: Terms of service
Files: create `terms.html`
Do: the sections listed under "Terms sections" in the spec, in order. Link `privacy.html` from the privacy section.
Tests: none.
Done when: checks pass; governing law reads Republic of the Philippines, courts of Metro Manila.
Review: no

## Task 4: Data deletion instructions
Files: create `data-deletion.html`
Do: the content listed under "Data deletion page" in the spec: the two ways (message `delete my data`, or email with the Messenger name or date of messaging), what is deleted, 30 days, confirmation reply, Meta's own copy.
Tests: none.
Done when: checks pass; page names TestBot.
Review: no

## Task 5: Link check, all checks, Try-it notes
Files: modify `CLAUDE.md` (Try it, if anything changed), `tracker/Spec.md` §4 (page filenames as the fixed URLs)
Do: run all checks; run `npx linkinator . --skip "^(?!http://localhost)"` (checks every internal link and asset; external links skipped) and fix any broken link (risk 2). Confirm each page names TestBot and privacy links data deletion (risk 4). Do not enable GitHub Pages: that is ask-first and happens after merge (risk 3, trial step 4).
Tests: linkinator reports 0 broken internal links.
Done when: all checks and the link check pass; the plan's header says "ready to try".
Review: no

Risks → coverage: 1 (promises vs bot) trial step 3 · 2 (broken URLs) task 5 link check · 3 (Pages not serving) trial step 4 · 4 (Meta rejects) tasks 2, 4, 5 checks + trial step 5.
