# CampusFest Growth Center

An interactive growth analytics and campaign management dashboard for a fictional campus festival. Built with HTML, CSS and JavaScript, it runs entirely in the browser without an API key, backend or paid subscription.

**[Open live dashboard](https://1nfiniteparadox.github.io/campusfest-growth-center/)** · Release 4.3

## Features

| Module | Functionality |
|---|---|
| Overview | Attendance funnel, target gaps, spending, historical target revisions and daily trends |
| Campaign intelligence | Campaign comparison, target audiences, editable metadata and funnel outcomes, dated marketing ledger |
| Scenario lab | Downside, base and stretch forecasts with adjustable budget and assumed venue capacity |
| Experiments | Hypotheses, success criteria, observed results and scale/change/stop decisions |
| Execution | Tasks, owners, deadlines, KPIs and statuses |
| Growth analyst | Data-grounded comparisons, supported follow-ups, forecasts, recommendations and editable task drafts |
| Data snapshot | Historical engagement and registration-status aggregates; reset working data |

## Quick start

Open the [live dashboard](https://1nfiniteparadox.github.io/campusfest-growth-center/) in a modern browser. No installation is required.

For local use, clone or download the repository and open `index.html`. If the browser restricts local file storage, run `python -m http.server 8000` from the repository root and visit `http://localhost:8000`.

## Screenshots

![Dashboard overview](docs/Overview.png)

![Growth analyst](docs/Copilot.png)

These screenshots illustrate an earlier interface revision; the current live dashboard includes expanded campaign editing and editable in-chat task proposals.

## Try the dashboard

1. Review the Overview and Campaign intelligence screens.
2. Edit a campaign's registration or attendance counts, or update a dated marketing expenditure record. The working KPIs recalculate.
3. Adjust the prospective budget or visitor capacity in Scenario lab.
4. Ask the Growth Analyst: "Which campaign should we scale?" Follow up with "What is its conversion?"
5. Ask "Create a task for Student Referrals." Edit the title, campaign, owner, deadline and KPI in the conversation; confirm to save the task, or reject to discard it.
6. Inspect the Execution board, refresh to check saved changes, and reset the demo from Data snapshot when finished.

## Data and metric definitions

The application uses a privacy-minimized aggregate snapshot of synthetic historical event data. It does not publish the original person-level workbook.

- Attendance: distinct verified external visitors in the historical source.
- Matched show-up: registered visitors who attended divided by external registrants.
- CPA: marketing spend divided by attributed registrations.
- CPV: marketing spend divided by attributed verified visitors.
- Reported reach: summed platform reach, not deduplicated unique people.

First-touch campaign attribution is descriptive, not proof of causal impact. Campaign outcome edits are simulated changes to the working copy; historical engagement and status snapshots remain fixed. Dated traffic and spend are maintained separately to avoid double-counting. Prospective scenarios use explicit assumptions, not guaranteed outcomes.

## Architecture

- `index.html` — application shell
- `style.css` — interface styling
- `data.js` — baseline aggregate data and planning assumptions
- `engine.js` — calculations, validation, forecasts and analytical rules
- `app.js` — dashboard views, forms and chat interactions
- `test_engine.cjs` — regression test cases
- `DEPLOY.md` — GitHub Pages deployment instructions

The Growth Analyst is a deterministic analytical copilot, not a generative AI model. It calculates answers using current working data and acknowledges unsupported questions. Task creation requires explicit confirmation. It does not execute external campaigns or send messages.

## Testing

With Node.js installed, run:

```sh
node test_engine.cjs
```

See [testing notes](docs/TEST_RESULTS.md) for earlier verification. The current hosted release has been manually tested by the project user; the additional regression cases introduced after the original automated run have not been independently rerun here.

## Limitations

Browser-local storage preserves working changes and approved tasks on the same browser, not across devices. Chat history lasts for the current page session. The demo is not a production multi-user application, and the copilot cannot answer arbitrary natural-language or person-level cohort questions.

Hosted on GitHub Pages.
