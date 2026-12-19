# Five apps, one home

One app for **Projects**, **Clients**, **Finance**, **Hiring**, and **Sales** — built with React, Vite, Tailwind CSS v4, and React Router. Every screen uses the same design system, so all five areas feel like one product.

- **Repo:** https://github.com/YOUR-USERNAME/YOUR-PART-2-REPO
- **Live:** https://YOUR-DEPLOYED-URL

## The two screens

- **Home** (`/`) — *What needs my attention today*. Shows everything open across all five areas, split into two clear groups: **Waiting on us** and **Waiting on client**. A short alert at the top summarises the counts.
- **Before the client call** (`/clients/:id/call`) — *What we need for a call in 10 minutes*. One client page that pulls from every part of the app: open projects, unpaid invoices, active deals, hiring linked to that client, and the full message thread. The last thing the client said is shown at the top of the page, above the fold.

## How the five parts fit together

Every area (Projects, Finance, Hiring, Sales) produces a **common row shape** — `{ id, title, sub, due, waitingOn, closed }`. That single shape lets Home, the per-area page, and the client call page all render the same `TableRow` + `StatusTag` components.

The `waitingOn` field (`"us"` or `"client"`) is the single source of truth for the two-group layout everywhere in the app. **What is waiting on the client** and **what is waiting on us** is always visible, on every screen.

Client-linked data (projects, invoices, deals, hiring, messages) carries a `clientId`. The client call page simply filters every dataset by that ID.

## Roles — one app, two views

`RoleContext` defines two roles:

- **Studio lead** — sees all five areas.
- **Editor** — sees only **Projects** and **Clients**.

The role switch in the sidebar / mobile header changes:

- which areas appear in the nav
- which items appear on Home
- which tabs appear on the client call page

Switching to **Editor** shows how the same app looks for someone who only uses two of the five parts.

## Design system

Every screen uses only the components documented on `/design-system`:

- Colors (light + dark) — all defined as CSS variables in `src/index.css`
- Type scale (5 sizes)
- Spacing scale (6 steps)
- 8 core components: **Button, Input, StatusTag, Card, Tabs, EmptyState, Alert, TableRow**

If a new screen is added, it must use these components — no ad-hoc styling.

## Project structure
src/
├── components/
│ ├── Layout.jsx # sidebar (desktop) / top bar (mobile), role + theme switch
│ └── ui.jsx # the 8 design system components
├── context/
│ ├── RoleContext.jsx # studio lead / editor
│ └── ThemeContext.jsx # light / dark, persisted to localStorage
├── data/
│ ├── data.js # sample data for all five areas + messages
│ └── nav.js # nav items
├── pages/
│ ├── Home.jsx # what needs attention today
│ ├── ClientCall.jsx # before the client call
│ ├── AreaPage.jsx # generic page for Projects, Finance, Hiring, Sales
│ ├── Clients.jsx # client list
│ └── DesignSystem.jsx # colors, type scale, spacing, components
├── utils.js # daysFromToday, dueLabel, money, clientName
├── App.jsx # routes
├── main.jsx # providers + router
└── index.css # theme variables + component classes


## Sample data

`src/data/data.js` holds:

- 3 clients with a contact name
- 4 projects, 3 invoices, 2 hiring items, 2 deals
- 4 messages across the 3 clients

`today` is a fixed date (`2026-12-18`) so overdue calculations are deterministic. Every page computes overdue and "waiting on" state from this data — nothing is hard-coded in the UI.

## How I used AI

- **AI tools used:** Claude (Anthropic)
- **Helped with:** planning the component structure and design system, reviewing the role-based filtering logic, checking that every screen uses the design system components, reviewing code before commits, and explaining React Router and Tailwind v4 setup details.
- **Not AI-generated:** the data model, the two-screen layout, the design decisions (how the five areas map to a common row shape, how "waiting on us / waiting on client" is modelled), and the final code were written and verified by me. AI was used for review, explanation, and catching bugs.

## Run locally

```bash
npm install
npm run dev       # http://localhost:5173
npm run build
npm run preview