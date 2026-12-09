# Policy pages: design

## Goal
Publish three public pages for TestBot, a test Facebook Messenger chatbot that replies to messages using OpenAI: a privacy policy, terms of service, and data deletion instructions. Each has a stable URL on GitHub Pages that can be pasted into the Meta app settings, plus an index page linking all three.

## Decisions
| Decision | Rejected | Why |
|---|---|---|
| Name on pages: **TestBot**, operated by **Joseph Coleridge** as an individual | A business name | No entity exists; the bot is for testing. |
| Contact: **josephcoleridge@gmail.com**, as a `mailto:` link on every page | A contact form | Static site; email is enough for Meta review. |
| Governing law: **Republic of the Philippines**; venue Metro Manila | None given | User's location. |
| Messages stored up to **90 days** to keep conversations coherent, then deleted | "We store nothing" | The policy must match what the bot does; 90 days leaves room. |
| Third party named: **OpenAI**, which receives message text to generate replies | "Third-party providers" | Vague wording draws Meta review questions. |
| Name and profile picture: **not collected** | Fetching them | The bot doesn't call the profile API. |
| Rights: one short section covering access, correction, deletion and objection, citing the Philippine **Data Privacy Act of 2012 (RA 10173)** and the **National Privacy Commission**, with a line that users elsewhere (EU, California) have similar rights handled the same way | Full separate GDPR and CCPA sections | Too heavy for a basic test bot; Philippine law applies to the operator. |
| Deletion: send TestBot `delete my data` **or** email; completed within **30 days**, confirmation reply sent | A Meta data deletion callback endpoint | A server feature; Meta accepts an instructions URL instead. |
| Terms: answers may be wrong and are not professional advice; acceptable use; no warranty; liability limited to the extent the law allows; the bot may change or stop; terms may change with a "Last updated" date; minimum age 13 | An arbitration clause | Too heavy for a personal bot. |
| Pages at the repo root of `main`: `index.html`, `privacy.html`, `terms.html`, `data-deletion.html`, shared `style.css` | One page with anchors; a `docs/` folder or `gh-pages` branch | Meta asks for separate URLs; root of `main` has the fewest steps. The tracker becomes publicly reachable too, which is accepted since the repo is public. |
| English only; each page shows "Effective date: <date of publish>" | Translations | Not asked for. |

URLs once Pages is on: `https://coleridge113.github.io/policies/privacy.html`, `/terms.html`, `/data-deletion.html`.

## Behaviour
- **Privacy policy sections:** who we are; what TestBot collects (page-scoped ID, message text, attachments you send, message timestamps); what it does not collect (name, profile picture, location, contacts); how it is used (to reply, to keep conversation context, to fix problems; never sold, never used for ads); who receives it (OpenAI to generate replies; Meta, which delivers the messages under its own policy, linked); retention (90 days, then deleted); security (reasonable measures, no guarantee); your rights (above); children (not for under 13); changes (date updated on the page); contact.
- **Terms sections:** acceptance by using TestBot; test service, may change or stop at any time; answers are AI-generated and may be wrong, not professional advice (legal, medical, financial); acceptable use; your content stays yours, you let TestBot process it to reply; privacy (links the policy); no warranty; limitation of liability; minimum age 13; governing law (Philippines, courts of Metro Manila); changes; contact.
- **Data deletion page:** two ways (message `delete my data`, or email with your Messenger name or the date you messaged); what is deleted (stored messages and your ID); 30-day timeline; a confirmation reply; a note that Meta keeps its own copy of the chat, which you delete in Messenger.
- **All pages:** title, effective date, nav links to the other pages and the index, a footer with contact. Readable on a phone (a viewport meta tag, a max-width column). No scripts, no trackers, no external fonts.
- The pages are templates written for a test bot, not legal advice; this note lives in the repo README or tracker, **not** on the pages.

## Out of scope
- A deletion callback endpoint, cookie banner, analytics, translations, a custom domain.
- Changing TestBot's actual behaviour to match (e.g. building the `delete my data` command or the 90-day purge): see risk 1.

## Named risks
1. **The policy promises what the bot doesn't do** (90-day deletion, `delete my data` command). Caught by: the trial step asking the user to confirm each promise against the bot; any gap is filed as a feature in the bot's own project.
2. **Broken or moved URLs** after they're entered in Meta. Caught by: html-validate plus a link check of every internal `href` in the last task; filenames fixed in this spec.
3. **Pages not served** (Pages off, wrong source, 404). Caught by: trial step opening each live URL; enabling Pages is an ask-first action done after the user's OK.
4. **Meta rejects the URL** (needs a reachable page that mentions the app's name and data deletion). Caught by: review check that each page names TestBot and the privacy page links the deletion page.

## Trial checklist
1. Run `python3 -m http.server 8000`, open http://localhost:8000/, and follow every link on every page.
2. Read each page on a phone-width window (dev tools, ~375 px).
3. Confirm each promise against TestBot: 90-day retention, OpenAI as the only processor, no profile fetch, the `delete my data` command.
4. After Pages is enabled, open the three live URLs.
5. Paste the privacy and data deletion URLs into the Meta app's Basic settings and save without errors.
