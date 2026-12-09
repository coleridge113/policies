# Spec

## 1. What it is and current state
Static legal pages for a Facebook Messenger chatbot that receives messages and replies in Messenger. State as of 2026-12-09: empty folder, not yet a git repo.

## 2. Goal
Publish a privacy policy, terms of service and data deletion instructions at stable public URLs that satisfy Meta's app review for a Messenger bot.

## 3. Architecture
See `CLAUDE.md`.

## 4. Project-wide facts
- Owner: the user, as an individual.
- Repo: https://github.com/coleridge113/policies (public; the GitHub account is on Free, and Pages from a private repo needs a paid plan).
- Hosting: GitHub Pages, not enabled yet. Expected URL: https://coleridge113.github.io/policies/
- Fixed page URLs (pasted into Meta, never rename): `privacy.html`, `terms.html`, `data-deletion.html` under the base URL above; `index.html` and `style.css` alongside.
- Meta requires a Privacy Policy URL and a Data Deletion Instructions URL (or callback) before the app goes live; a Terms of Service URL is optional.
- Data a Messenger bot receives: page-scoped user ID (PSID), message text and attachments, and the user's name and profile picture if fetched through the Graph API.

## 5. Constraints and approver
- The user approves all published policy text. These are templates, not legal advice.

## 6. Accepted gaps
| Gap | Why | Where |
|---|---|---|
