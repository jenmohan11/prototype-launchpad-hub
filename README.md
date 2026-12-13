# Launch Pad

A project status hub for product teams. Each project gets one page showing
progress from planning to handoff, what needs attention, approvals, stakeholder
feedback, meeting notes, requirements and artifacts — kept up to date by AI
agents connected through n8n, Jira, Confluence and Slack.

**Live app:** https://prototype-launchpad-hub.lovable.app

## Where things are
- `public/prototype.html` — the project page itself
- `public/*.js` — the page's business rules (folders, feedback, meeting notes,
  requirements docs, who sees what)
- `src/routes/api/public/n8n.$.ts` — secure server connection to n8n
- `src/styles.css` — shared colours and fonts
- `roadmap.md` — what's done and what's next
- `AGENTS.md` — instructions for AI agents working on this repo

## Editing
This project is built with [Lovable](https://lovable.dev/projects/a71bbbd4-e217-4a76-b955-8e95b495726f).
Changes made in Lovable are committed here automatically, and anything pushed to
`main` on GitHub syncs back into Lovable.

## Running it locally
Requires [Bun](https://bun.sh).

```sh
bun install
bun run dev     # start the app
bun run test    # run the tests
```

The n8n connection needs two server settings, `N8N_BASE_URL` and
`N8N_ACCESS_KEY`. Without them the page loads, but live n8n data won't.
