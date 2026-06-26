# SAP Project Tracker

A self-contained, single-file web tool for tracking SAP delivery programmes, opportunities, resources, and allocation. Everything runs in the browser with no backend and no build step. Data is stored locally in the browser via `localStorage`.

## Live demo

If published with GitHub Pages, the app is available at:

```
https://<your-username>.github.io/sap-project-tracker/
```

## Features

- **Unified Projects model** — Opportunities and Active Projects in one list; a project's type is derived from its status. Setting a status of *SoW approved* automatically converts an opportunity into an active project.
- **Inline editing** — Click-to-edit status and delivery phase directly in the project table. Opportunities only offer pipeline statuses until SoW approval unlocks the active lifecycle.
- **Financials** — Forecasted and actual revenue and cost per project, captured month by month, with gross-profit roll-ups.
- **Role-based access** — Four roles with distinct permissions:
  - *SAP Delivery Lead* — full edit, approvals, delegation
  - *Project Manager* — create and edit projects, financials, resource mapping
  - *PMO* — read-only across the app
  - *TDL* — the only role that can onboard and deboard resources
- **Resource Management** — TDL-only onboarding and immediate deboarding (no approval step); all other roles see the resource list read-only.
- **Resource Mapping** — Project Managers map resources to a project month by month with S-profile, mandays, and rate. A hard cap of **30 mandays per resource per month** (across all projects) is enforced, with a clear message showing how much capacity is already booked and how much remains.
- **Resource Allocation** — Pick a resource and view the next six months of active and forecasted engagement expressed in FTE (**20 mandays = 1 FTE**), with a manday breakdown and project names per month. Over-allocation beyond the cap is flagged.
- **Authentication** — Sign up / sign in with an IBM email and password; optional password change in Settings.
- **Persistence** — All data (accounts, projects, allocations, approvals) is saved in the browser between sessions.

## Roles and the first account

The role chosen at sign-up is honoured exactly. To exercise the full workflow, create one account per role. Only a **TDL** can manage resources, and only the **SAP Delivery Lead** approves project change requests and can delegate approval authority.

## How to publish on GitHub (step by step)

### Option A — via the GitHub website (no command line)

1. Sign in at https://github.com and click **New** to create a repository.
2. Name it `sap-project-tracker`, choose **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Drag in `index.html`, `README.md`, and `LICENSE`, then **Commit changes**.
5. Go to **Settings → Pages**. Under **Build and deployment → Source**, choose **Deploy from a branch**, pick branch `main` and folder `/ (root)`, and **Save**.
6. Wait about a minute, then open `https://<your-username>.github.io/sap-project-tracker/`.

### Option B — via Git on the command line

```bash
# inside the folder that contains index.html, README.md, LICENSE
git init
git add .
git commit -m "Initial commit: SAP Project Tracker"
git branch -M main
git remote add origin https://github.com/<your-username>/sap-project-tracker.git
git push -u origin main
```

Then enable Pages: **Settings → Pages → Deploy from a branch → main → / (root) → Save**.

## Running locally

No server is required. Open `index.html` in any modern browser (double-click it, or drag it into a browser tab).

> Note: because data is stored in the browser against the file's location, keep using the same file path / URL so your accounts and data persist. Opening differently-named copies creates separate data stores.

## Tech

Plain HTML, CSS, and vanilla JavaScript in a single file. Icons via Tabler Icons (CDN) and charts via Chart.js (CDN). No framework, no build tooling.
