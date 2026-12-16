# AGENTS.md — Launch Pad

## What this is
Launch Pad is a project status hub for product teams. One page per project shows
progress from planning to handoff, what needs attention, approvals, stakeholder
feedback, meeting notes, requirements and artifacts. AI agents (via n8n, Jira,
Confluence and Slack) keep it up to date. The first project is Reporting Manager.
Built with Lovable; every Lovable change is committed to this repo, and pushes to
`main` sync back into Lovable. Live: https://prototype-launchpad-hub.lovable.app

## How it's organised
- `public/prototype.html` — **the real app.** The project page lives here; most
  product work happens in this file.
- `public/*.js` — business rules used by the page (one file per rule set; see below).
- `src/routes/api/public/n8n.$.ts` — server proxy between the page and n8n.
- `src/routes/`, `src/components/ui/` — the app shell (the home page redirects to
  `/prototype.html`) and the shared component library.
- `src/styles.css` — shared colours, fonts and corner radius.
- `src/test/` — tests for the `public/*.js` rules.
- `roadmap.md` — what's done and what's waiting; update it when you finish something.

## Commands
- Install: `bun install`
- Run locally: `bun run dev`
- Test: `bun run test` — must pass before anything is pushed.
- Build: `bun run build`

## Look and feel
- Use the colours and fonts in `src/styles.css`. Never hard-code colours or fonts.
- Fonts: Bricolage Grotesque (headings), IBM Plex Sans (body), IBM Plex Mono (labels).
- Every new screen must work in both light and dark mode.
- Tone: plain-spoken, friendly, short sentences, no jargon. Write for business
  stakeholders, not engineers.

## Rules that must not be broken

**Requirements**
- Confluence is the source of truth. Show requirements only from the current n8n
  Requirements section (its structured list and metadata), held in memory per
  project. Never fall back to local requirements, old content or write-back logs.
- Only one master requirements doc per project (`public/requirements-docs.js`,
  `ReqDocs.canAddReqDoc`). The add form, the form handler and the Confluence
  simulation all enforce it. Deleting the linked doc lets you add a new one.

**Cards, feedback and meeting notes**
- Card folders and duplicate grouping use `public/card-folders.js`. Rebuild the
  cards from every `launchpad-items` response, keeping track of which items are
  still open and which are decided. Never take counts from saved cards.
- Prototype feedback lives in `public/prototype-feedback.js`. Keep the submission
  ID all the way through n8n and project comments into Stakeholder Feedback.
  Never store the same card twice.
- Meeting notes are merged in `public/meeting-notes.js` before approvals are
  de-duplicated. One document can produce many approvals but stays one entry in
  the repository.

**Who sees what**
- `public/n8n-visibility.js` decides who sees manual n8n controls and operational
  messages. Apply it wherever the page renders or handles events.
- Automatic project sync and feedback delivery are separate and must keep working
  for everyone, so stakeholder workflows never break.
- Personas (Viewing as…) only change what's shown. They are not real security.

**n8n and secrets**
- Owner-approved Reporting Manager link defaults live in `SHARED_RM_LINKS` in the prototype; seed and migrate missing fields on load so these links do not depend on one browser. Preserve explicit local edits and removals.
- The page talks to n8n only through the proxy `src/routes/api/public/n8n.$.ts`.
  It sits under `/api/public/` because hosted deployments require login for other
  `/api/` routes.
- The n8n address and key live only in server settings (`N8N_BASE_URL`,
  `N8N_ACCESS_KEY`). Never put them in the browser, the repo or this file.

## How to work with me
- I'm a product manager, not an engineer. Explain changes in plain English.
- Ask before saving, committing, pushing or deleting anything.
- Work on a branch; never push straight to `main` (it syncs to Lovable).
- Show me a screenshot of visual changes before saving them.
- If something is unclear, ask one focused question rather than guessing.
