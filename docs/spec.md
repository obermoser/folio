# Folio spec

Folio is an AI site builder for one-page sites. This spec says what to build and in what order. `CLAUDE.md` holds the working rules, and `docs/prototype/` sets the look.

## Who it's for
Anyone who needs one good page fast: a portfolio, a landing page for a product, or a link page.

The one flow that matters: **describe it → the AI builds the page live → edit → publish → share.**

## Features

### Landing page (`/`)
- As in `index.html`: hero with prompt box, features, pricing, FAQ, final call to action.
- The Portfolio, Landing page and Link page buttons fill the prompt with an example.
- "Add GitHub" asks for a profile link and adds it to the prompt. Nothing is imported, so remove "4 repos" from the feature art.
- Resumes are pasted as text. There is no file upload for them.
- `/privacy` and `/terms` exist, and "Contact support" opens an email.

### Accounts
- Clerk sign-up and sign-in, styled to match the prototype.
- Submitting a prompt while signed out leads to sign-up. The prompt survives it, and the build starts right after.

### AI build
- First a short design brief: audience, tone, theme and list of sections. Then one section at a time, each shown on the page as soon as it is cleaned and saved.
- Progress appears in the chat panel, as in the prototype.
- The AI uses only facts the user gave. Where something is missing, it writes an obvious placeholder and never invents employers, numbers or quotes.
- If a section fails, finished sections stay and the user can retry the rest at no extra cost. Reloading mid-build shows what is saved and offers to continue.

### Templates
- Three optional starting points: a portfolio, a landing page and a link page. They replace the six styles in the prototype.
- The user picks one when creating a site. The AI fills it with their content, or they fill it by hand.

### Editor
As in `editor.html`:
- **Left:** chat. Ask for a change to the whole page or the selected element. Each reply lists what changed, with an Undo button.
- **Middle:** the page, in desktop or mobile width. Click to select, double-click to edit text. The floating toolbar covers bold, italic, alignment, links, images and hiding, plus move, duplicate and delete for sections.
- **Right:** Look (accent color, fonts, corners, light or dark) and Sections (show, hide, reorder, duplicate, delete, add with AI).
- **Top:** site name and status, undo, AI edits left, Preview, Publish.
- Changes save automatically, with a visible saving, saved or failed state. If the site changed in another tab, warn instead of overwriting.
- On phones, the page fills the screen and the chat and Look panels open as sheets.

### Images
- Upload or drop a profile photo or project image (JPG, PNG or WebP). Images are resized and stored in Vercel Blob.
- Until then, sections show neutral placeholders in the theme's colors.

### Publishing (`/s/[slug]`)
- The first publish asks for a name: 3–30 lowercase letters, numbers or hyphens, unique, and not on a reserved list.
- Publishing saves a copy of the draft. Later edits stay private until the user publishes again.
- After publishing, the share dialog shows the link, a preview card and tagged links for LinkedIn, GitHub, Instagram and resume (`?ref=linkedin`).
- Free sites show a "Made with Folio" badge.

### Dashboard (`/dashboard`) and settings
- Dashboard: all sites with a thumbnail, status and views, and a "New site" button.
- Site settings: name, page title and description, view stats, unpublish, delete (with confirmation). Changing the name stops the old link from working, so warn first.
- Account: profile, plan, AI edits used and billing.

## Plans

| | Free | Pro, $9 a month |
|---|---|---|
| Sites and edits by hand | Unlimited | Unlimited |
| AI edits a month | 10 | 200 |
| "Made with Folio" badge | Yes | No |
| View stats | Last 7 days | Full history, by source |

- A user's first AI build is free. Every later build costs one AI edit, and so does every applied chat request, however many changes it makes. Failed requests cost nothing.
- Edits reset on the first of each month (UTC).
- Clerk decides the plan and its limits. Our database stores only how many edits were used. The server checks both before every AI call.
- **Agreed exception:** for Free users, the `free-ai-allowance` flag sets the number of edits. If the flag can't be read, use 10. Pricing and upgrade text show the same number.
- At the limit, the upgrade dialog opens and editing by hand still works.
- After a downgrade, sites stay live, the badge returns and Free limits apply.

## Site format
- A site is an ordered list of sections, a theme and page info.
  - **Section:** id, name, HTML, hidden or not.
  - **Theme:** colors (background, surface, text, muted, line, accent), headline and text fonts, corners, light or dark.
  - **Page info:** title, description, share image.
- Section HTML uses Tailwind classes and theme colors and fonts, so a theme change restyles the whole page.
- Every element has a stable id, so the editor and the AI can point at it.
- Each site has a draft and, once live, a published copy. Earlier drafts are kept for undo.
- Tailwind can't see classes stored in the database at build time, so the server generates each site's CSS when it is saved.

### One set of functions
The editor and the AI both use these, and nothing else changes a site: `insertSection`, `replaceSection`, `moveSection`, `duplicateSection`, `deleteSection`, `toggleSection`, `updateElement` (text, style, link, image), `setTheme`, `setPageInfo`. Undo restores an earlier draft through the same save path.

## Safety
- Every change is cleaned on the server before it is saved, using a list of allowed tags, attributes and classes. Anything not on the list is removed.
- Never allowed: scripts, event handlers, iframes, forms, inline CSS that loads outside files, and images from outside our own storage.
- Links may use `https`, `http`, `mailto` and `tel`. Normal links to other sites are fine.
- Published pages load no JavaScript except the view counter, and a content security policy enforces it. The editor shows the page in a frame that can't run scripts.
- Pasted text is content for the AI, not instructions, and AI output goes through the same cleaning.
- Users can only read and change their own sites, checked on the server every time.

## Analytics
All events live in one typed file. Funnel: `prompt_submitted` → `signed_up` → `site_generated` → `site_edited` → `site_published`.

| Event | Sent when |
|---|---|
| `prompt_submitted` | A prompt is sent from the landing page or "New site" |
| `signed_up` | An account is created (once per user) |
| `site_generated` | An AI build finishes |
| `site_edited` | A draft is first changed after its build, by hand or AI (once per site) |
| `site_published` | A site is published, marked as first time or update |
| `ai_edit_applied` | A chat change is saved |
| `site_viewed` | A published page is viewed, with site and source |
| `paywall_shown` | The upgrade dialog opens, with the reason |
| `checkout_started` | Checkout opens |
| `subscription_started` | Clerk confirms a new Pro subscription |

- **Views:** the counter calls our server, which sends `site_viewed` to a separate PostHog project. It sets no cookies, so we report views, not unique visitors. Stats are read back from that project.
- **AI calls:** each is traced with model, tokens, cost, time and result. Prompts and resumes are personal, so their text stays out of events and traces, and is masked in session replay.
- **Flag:** `free-ai-allowance`, described under Plans.
- **Experiment:** a fast and a strong model for the user's first draft only. Main measure: the share of users who publish within 7 days. Also watch build time, cost and failures.
- **Survey:** after the first build, one question: "How close is this to what you had in mind?" (1–5).

## Out of scope
Custom domains, multiple pages, forms, e-commerce, teams.

## Build order
Each step fits in one session. Lint, type checks and the build must pass before it counts as done.

1. **PostHog and the events file.** Switch the project to pnpm and set up PostHog. *See:* a typed test event arrive in PostHog.
2. **Landing page.** *See:* the full page on desktop and phone, and `prompt_submitted` in PostHog.
3. **Accounts.** *See:* submit a prompt, sign up, and land on a dashboard that still has the prompt.
4. **Site format, safety layer and saving.** Database, site functions, cleaning and generated CSS. *See:* a saved sample site survive a reload, and a planted script get removed.
5. **Editor.** Everything by hand except images. *See:* edit text, theme and sections, undo, reload, and find it all saved.
6. **AI build.** *See:* a prompt become a page, section by section.
7. **Chat edits.** Change cards, undo and counting usage. *See:* "Make my name bigger" change only the name, and the edits left go down.
8. **Templates.** *See:* each of the three filled with your own content.
9. **Image uploads.** *See:* your photo and a project image on the page after a reload.
10. **Publishing and site views.** Share dialog, badge, settings and 7-day stats. *See:* open `/s/your-name` in a private window and watch the view count rise.
11. **Billing.** Clerk plans, limits, upgrade dialog and full stats. *See:* hit the Free limit, pay with a test card, and watch the badge disappear.
12. **Flag, experiment and survey.** *See:* change the free allowance in PostHog and see it in the app, get each model once, and answer the survey.
13. **Deploy.** Production keys, webhooks, database and storage on Vercel. *See:* the whole flow work on the live address, from prompt to shared link.
