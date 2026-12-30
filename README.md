# RescueGrid

**A disaster-response platform that connects victims, volunteers and disaster-management (DMA) operators through one live database, and keeps working when the internet doesn't.**

**Live demo:** [rescuegrid-india.vercel.app](https://rescuegrid-india.vercel.app/) · **Status:** [/api/health](https://rescuegrid-india.vercel.app/api/health)

<p align="center">
  <img src="./Rescue-Grid--main/rescuegrid/README/RESCUEGRID%20BANNER.jpeg" alt="RescueGrid banner" width="100%">
</p>

| App | Link | Who it's for |
| --- | --- | --- |
| Victim PWA | [rescuegrid-india.vercel.app](https://rescuegrid-india.vercel.app/) | Anyone in distress. Report food, water, medical, rescue, shelter or missing-person needs, or send an SOS. No account needed. |
| Volunteer PWA | [/volunteer/login](https://rescuegrid-india.vercel.app/volunteer/login) | Registered responders. Sign in with phone number + PIN (no paid SMS). |
| DMA dashboard | [/dma/login](https://rescuegrid-india.vercel.app/dma/login) | Disaster-management operators. Accounts are created by the owner. |

## The problem

During floods, mine waterlogging or stampedes, emergency operations centres lose track of who needs help, volunteers duplicate effort, and victims with weak connectivity or low literacy are left out. RescueGrid puts every report, volunteer and mission into one real-time data layer and gives each group an interface built for its situation.

## Features

- **Victim reporting in English and Hindi:** large icon buttons, a Mapbox location picker with GPS, people affected and a callback number. Each report gets a private reference link so the victim can track it.
- **SOS without internet:** with no data connection, the SOS button opens the phone's SMS app with the GPS location, emergency type and note pre-filled. A Supabase Edge Function (Twilio webhook) turns the SMS into a live report and replies with a reference number.
- **Duplicate protection:** retries or double taps within 10 minutes, by web or SMS, attach to the existing report instead of creating a new one.
- **Volunteer app:** assigned missions with the victim's location and distance, status updates (en route, arrived, completed), task-force group chat, allocated resources and web-push notifications even when the app is closed.
- **DMA command dashboard:** live map of reports and volunteers, mission and task-force creation, resource inventory with low-stock alerts, direct messaging and a full mission timeline.
- **AI analyst (DRIS):** an agent built with the **OpenAI Agents SDK** that answers operators' questions ("Which critical medical reports in Dhanbad have no volunteer yet?") by querying the live database through the **Supabase MCP server** in read-only mode. It recommends actions; operators decide.
- **Security:** per-user Row Level Security on every table, server-granted operator role for the dashboard, rate limits on public endpoints and signature checks on the SMS webhook.

## Architecture

<p align="center">
  <img src="./Rescue-Grid--main/rescuegrid/README/RESCUEGRID%20ARCHITECTURE.jpeg" alt="RescueGrid architecture" width="100%">
</p>

- **Frontend:** Next.js 16 (App Router), React 19, Tailwind CSS 4, installable PWAs with a service worker.
- **Backend:** Next.js route handlers (64 API route files covering victim, volunteer and DMA flows) on Vercel.
- **Data:** Supabase Postgres with Realtime, Auth and Storage; schema and migrations in [`supabase/`](./Rescue-Grid--main/rescuegrid/supabase).
- **AI:** OpenAI Agents SDK with a hosted Supabase MCP tool (`execute_sql`, `list_tables`), read-only.
- **Maps:** Mapbox GL JS through react-map-gl.
- **Notifications:** Web Push (VAPID); optional Twilio number for SMS reports.

## Tech stack

TypeScript · Next.js 16 · React 19 · Tailwind CSS 4 · Supabase (Postgres, Realtime, Auth) · OpenAI Agents SDK · Model Context Protocol (MCP) · Mapbox · Web Push · Bun · Vercel

## Run it locally

The app lives in [`Rescue-Grid--main/rescuegrid`](./Rescue-Grid--main/rescuegrid). Full setup steps, including database provisioning, the SMS gateway and push notifications, are in its [README](./Rescue-Grid--main/rescuegrid/README.md).

```bash
cd Rescue-Grid--main/rescuegrid
bun install
cp .env.example .env.local   # Supabase, Mapbox and OpenAI keys
bun run db:setup -- --seed   # create the schema and load demo data
bun dev                      # http://localhost:3000
```

Quality checks: `bun run check` runs the TypeScript compiler, ESLint and the unit tests in `tests/`.

## Uptime

Vercel serverless functions don't sleep, and `/api/health` runs a small database query once a day (Vercel cron) and every 6 hours (GitHub Actions, [`keep-alive.yml`](./.github/workflows/keep-alive.yml)), so the free Supabase database is not paused for inactivity.

## Roadmap

- Background sync (IndexedDB queue) so volunteer actions made offline upload automatically
- "Last synced" indicators on the DMA dashboard
- USSD menu for feature phones
- Integration with state disaster-management and early-warning systems

## Project documents

Product requirements, UI spec, build plan and the database ERD are in [`project_detail/`](./Rescue-Grid--main/project_detail).

## Team

- Ayushman Jha
- Kaushik Kumar Sinha
