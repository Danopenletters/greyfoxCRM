# Talent CRM

A white-label recruitment CRM prototype: candidates, pipeline, client portals, email and mail merge, job alerts with opt-in, interview calendar, tasks with automatic chase reminders, GDPR retention and erasure tools, and a job advert builder with an AI job spec checker.

## What's in it

| Area | Features |
| --- | --- |
| Recruit | Dashboard, drag-and-drop pipeline, candidate profiles (notes, CV upload and preview, activity log), interview calendar, tasks and auto-reminders |
| Engage | Email with templates and mail merge fields, job advert builder (preview, plain text, website HTML, schema.org JSON feed), job alerts with consent-based sign-up |
| Manage | Jobs, clients, client portal preview, Data & GDPR (retention notices, right to erasure, erasure register), white-label branding |
| AI | Upload a client's job spec (PDF, .docx, text or photo) to draft an advert; score and rewrite adverts; bias and gap checks |

## Running it

It's a single static page with no build step. Open `index.html` through any web server, for example:

```bash
npx serve .
```

PDF reading needs the page served over http(s), not opened straight from disk.

## Current limitations (prototype)

- **Storage:** all data is kept in the viewer's browser (`localStorage`). Nothing is shared between users or devices.
- **Email:** messages are composed, personalised and logged, but not delivered. Single emails can be opened in the user's mail app.
- **AI features** call Claude through the claude.ai artifact runtime (`window.claude.use("sample")`). Outside claude.ai the AI panel shows as unavailable. In production, replace this with a server-side call to the Anthropic API.
- **Client portals** are a preview of what each client sees. They are not access-controlled.
- **Job board channels** (LinkedIn, Indeed, Reed, Totaljobs, CV-Library, Google for Jobs) are placeholders. Adverts already export as a schema.org `JobPosting` feed ready for integration.

## Production roadmap

1. Backend and database with authentication and per-client tenancy (e.g. Supabase or Postgres with row-level security).
2. File storage for CVs.
3. Email delivery (e.g. Postmark, SendGrid or Microsoft 365 / Gmail) with unsubscribe handling.
4. Scheduled jobs for reminders and retention.
5. Job board integrations using the JSON feed.

## Third-party libraries

Bundled in `lib/`:

- [PDF.js](https://github.com/mozilla/pdf.js) (Apache-2.0): reading PDF job specs
- [JSZip](https://github.com/Stuk/jszip) (MIT or GPLv3): reading .docx job specs
