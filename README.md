# Lindström Program Compass

**From messy spreadsheets to a customer story worth remembering.**

Program Compass helps Lindström account managers show customers the value of their workwear service: what improved, where the risks are, and what to do next. Upload the data, choose the person you are meeting, and turn the numbers into a five-question visual Recap, a detailed dashboard, and a presentation.

[Open the live app](https://lindstromcares.life) · [Watch the demo](https://www.youtube.com/watch?v=TsM2OyQfe64)

![Customer value dashboard with service, sustainability and site metrics](docs/screenshots/overview.png)

## Demo video

[![Watch the Lindström Program Compass demo on YouTube](https://img.youtube.com/vi/TsM2OyQfe64/hqdefault.jpg)](https://www.youtube.com/watch?v=TsM2OyQfe64)

**Click the image to play the demo on YouTube.** GitHub READMEs do not support embedded YouTube players, so this linked video thumbnail is the supported alternative.

## What it does

- **One clear story.** A five-question Recap explains results, risks, next steps, and two questions tailored to the customer. Click through to the supporting dashboard data.
- **The right report for the right person.** Add a LinkedIn link, CRM file, meeting notes, or your own text. Research identifies the person's interests and shapes their report. Existing people can be updated with more information.
- **A deeper view when needed.** Compare delivery sites, explore environmental impact, review service health, and inspect assumptions and sources.
- **Practice before the meeting.** Rehearse with an AI customer who challenges your answers. ElevenLabs supplies spoken responses.
- **Take the story with you.** Download PDF or editable PowerPoint slides built from the same Recap. PowerPoint is prepared in the background and converted through CloudConvert before delivery.
- **Numbers that agree.** A deterministic calculation engine supplies the dashboard, Recap and exports. AI helps with research and conversation, not with inventing the reported figures.

## Screenshots

Screenshots below were captured from the running app using the **synthetic NorthStar Foods Group test workbook**, not private customer data. The app itself starts empty and requires uploads.

### Report studio

![Report studio with file upload and three-step workflow](docs/screenshots/studio.png)

### Delivery sites

![Wide delivery-site map with the comparison table below](docs/screenshots/sites.png)

### People

![People page with a stakeholder card and actions to add information or generate a report](docs/screenshots/people.png)

### Presentation

![Recap-based presentation preview with downloads, sections and KAM notes](docs/screenshots/presentation.png)

## Try the workflow

1. Upload up to three Excel or text-based PDF files in the report studio.
2. Choose a company, one customer role, and the relevant countries or cities.
3. Create the report and read the Recap.
4. Open the dashboard details that matter to your meeting.
5. Add or update people, rehearse the conversation, and download the presentation.

For a local demo, upload `tests/fixtures/lindstrom-synthetic-data-pack.xlsx` through the normal file picker. Fixtures are never loaded automatically. Scanned/image-only PDFs are not supported by the data-table reader.

## Run locally

### Requirements

- [Bun](https://bun.sh/) installed.
- Access to the service connections below if you want AI research, voice, company logos, or PowerPoint conversion. Core upload, calculations, dashboard and PDF generation do not require those connections.

```bash
git clone https://github.com/lykhomanruslan/lindstrom-program-compass-app.git
cd lindstrom-program-compass-app
bun install
cp .env.example .env
bun run dev
```

Open **http://localhost:8080**. Fill in the environment values only for the services you use; never commit private credentials.

### Service configuration

| Variable | Purpose | Visibility |
| --- | --- | --- |
| `LOVABLE_API_KEY` | AI gateway access and server-side connector calls | Server-only secret |
| `UDC_CLOUDCONVERT_API_KEY` | CloudConvert connector connection key for PowerPoint conversion | Server-only secret |
| `ELEVENLABS_API_KEY` | ElevenLabs connector connection key for rehearsal speech | Server-only secret |
| `VITE_LOVABLE_CONNECTOR_LOGO_DEV_API_KEY` | Logo.dev publishable client key | Browser-visible |

The CloudConvert and ElevenLabs implementations use Lovable connector connections; their values are **connection keys**, not arbitrary provider API keys. A source download does not transfer Lovable workspace connections or credentials. Connect the services in your own workspace, or adapt the integrations for your hosting environment. Missing connections do not silently fall back to fake results or unconverted PowerPoint files.

### Commands

```bash
bun run dev                    # Development server
bunx vitest run --maxWorkers=2  # Automated tests
bun run lint                   # Lint checks
bun run build                  # Production build
```

Production configuration targets Cloudflare Workers through TanStack Start and the Cloudflare Vite plugin. Use server-side environment secrets on your hosting platform, and configure browser-visible values at build time. The live deployment and this GitHub snapshot are separate; uploading source here does not change the published app.

## Technology

React 19 · TypeScript · TanStack Start / Router / Query · Tailwind CSS · GSAP · Lovable AI Gateway / AI SDK · ElevenLabs · CloudConvert · Logo.dev · SheetJS · pdf.js · pdf-lib · PptxGenJS · Leaflet

The app uses project-owned Lindström styling and UI primitives alongside an attached Ventura design-system source copy. Keep that vendor subtree intact when updating the app.

## Architecture

```text
src/routes/                 Report studio, account pages and server endpoints
src/components/             Studio, Recap, People, dashboard and presentation UI
src/lib/data/               Spreadsheet/PDF ingestion, validation and merging
src/lib/engine/             Deterministic review metrics, insights and Recap
src/lib/people/             Person research and Office/PDF text extraction
src/lib/export/             Shared slide layout, PDF/PPTX and conversion
src/lib/state/              Browser-local datasets and preferences
src/design-system/          Attached Ventura source (vendor-owned)
tests/fixtures/             Synthetic files for automated tests and local demos
docs/screenshots/           App screenshots used in this README
```

The review engine is the shared source for customer calculations and narratives. Presentation preview, PDF and PowerPoint paint the same renderer-neutral slide layout. User-selected person interests and locations affect the review through shared deterministic helpers.

## Data, privacy and limitations

- Raw **dashboard data uploads** are parsed in the browser. Datasets, people and preferences remain browser-local; there is no shared team account store.
- When requested, **person research sends extracted contact/CRM/notes text and supplied profile links to the AI research service**. Research queries, assistant/rehearsal context and speech text also reach their respective services.
- **PowerPoint conversion sends the generated presentation to CloudConvert**. Conversion jobs are deleted after the result is read. Raw dashboard uploads are not sent for conversion.
- Logos and public portrait lookup contact external services. A LinkedIn photo may remain unavailable when the profile requires sign-in or blocks automated access.
- Estimates, allocation assumptions and data-quality issues are labelled. Regulatory research is sourced context, not legal or tax advice or audit assurance.
- No private environment file, customer upload, browser session, dependency directory or generated build output is included in this public source snapshot.

## Project status and rights

This repository is a standalone source snapshot, not a new Lovable Git-sync connection. Further Lovable edits are not automatically synchronized to it.

No open-source license is granted by this repository. Third-party dependencies, design-system assets and Lindström branding remain subject to their respective owners' rights and licenses.
