# Team Pulse

A live team availability board where team members can set their status to Available, Busy, or Away with a short note. Changes are synchronized across open screens using Server-Sent Events (SSE).

**Live app:** https://team-pulse-2ivr.onrender.com

**GitHub repository:** https://github.com/Bhoobika/team-pulse

**Built for:** Workora Full Stack Development – Task 5 (Team Availability Tracker)

![Screenshot of the app](screenshot.png)

## What it does

- Set your availability status and add a note of up to 80 characters.
- Synchronizes status changes across open screens without refreshing.
- Automatically reconnects after a dropped connection.
- Displays availability counts by status and team.
- Filters team members by status and team.
- Uses clearly labelled status badges with both text and colour.

## Start it on your computer

1. Install Node.js 22 or newer.
2. Open this project folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open `http://localhost:3000` in your browser.
6. To reset all statuses, stop the server and run `npm run reset`.

## API

| Method | Address | Description |
|---|---|---|
| GET | `/api/members?status=&team=` | Gets team members, optionally filtered by status and team. |
| PATCH | `/api/members/:id/status` | Updates a member's status and note. Returns 200, 400, or 404. |
| GET | `/api/summary` | Gets availability counts by status and team. |
| GET | `/api/events` | Opens a Server-Sent Events stream for live status updates. |

All API errors are returned in JSON format.

## How I checked it

- Ran `npm run check` locally and successfully passed all 14 API checks.
- Tested the deployed application using `node check-api.mjs https://team-pulse-2ivr.onrender.com` and passed all 14 checks.
- Manually checked the dashboard, status updates, and team filters.

## What this project taught me

I learned how to build REST APIs using Express and connect the frontend with the backend. Implementing Server-Sent Events was a new experience that helped me understand how to synchronize updates across multiple browsers without refreshing. I also improved my understanding of API testing, data storage, and deploying a full-stack application.