![SportsFiesta — Register teams, record scores and follow the standings.](banner.svg)

![React](https://img.shields.io/badge/React-122346?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-183a6b?logo=node.js&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-122346?logo=socket.io&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-183a6b?logo=mongodb&logoColor=white)

**[Event list](frontend/src/components/EventList.js)** · [Team registration](frontend/src/components/TeamRegistration.js) · [Scoring API](backend/routes/scores.js) · [Standings](frontend/src/components/Leaderboard.js)

SportsFiesta manages corporate tournaments from team registration to final standings. Organizers create events, team leaders register their squads and judges submit points for each event.

## From scorecard to standings

~~~mermaid
flowchart LR
  J[Judge] --> S[Score route]
  S --> D[(MongoDB)]
  D --> A[Sum points per team]
  A --> L[Event leaderboard]
~~~

The [score handler](backend/routes/scores.js) records the event, team, judge and points. The [leaderboard calculator](backend/utils/leaderboardCalculator.js) groups scores by team and sorts totals in descending order. For example, two entries of 8 and 5 give a team 13 points.

| Role | Starting point |
| --- | --- |
| Administrator | [Admin dashboard](frontend/src/pages/AdminDashboard.js) and event creation |
| Team leader | [Team registration](frontend/src/components/TeamRegistration.js) and event details |
| Judge | [Score submission](frontend/src/components/ScoreSubmission.js) |
| Viewer | [Leaderboard](frontend/src/components/Leaderboard.js) and [performance graph](frontend/src/components/PerformanceGraph.js) |

## Run locally

Install Node.js and npm and start MongoDB. Copy [`backend/.env.example`](backend/.env.example) to `backend/.env`. Check `MONGO_URI` and set `JWT_SECRET` to the output of this command. Generate a different value for each project.

~~~bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
~~~

Copy [`frontend/.env.example`](frontend/.env.example) to `frontend/.env`. Keep the socket URL aligned with the API and leave the Gemini field blank to skip AI features. Restart both processes after configuration changes.

**Terminal 1 · Express API**

~~~bash
cd backend
npm install
npm start
~~~

**Terminal 2 · React app**

~~~bash
cd frontend
npm install
npm start
~~~

Open [localhost:3000](http://localhost:3000/). The client expects the API at `http://localhost:5000/api`. Test with two teams in one event, submit scores as a judge and compare the page with `GET /api/scores/leaderboard/:eventId`.

## Integration notes

- **Live updates** — The route emits `updateLeaderboard` when a socket is available. In [app.js](backend/app.js), the middleware attaching `req.io` runs after the score routes. Verify the standings after refreshing before relying on automatic updates.
- **Gemini** — The [client integration](frontend/src/services/gemini.js) references `REACT_APP_GEMINI_API_KEY`. Browser bundles expose client configuration. Keep private keys on a server.
- **Configuration** — Keep signing secrets and database credentials in the backend only. Git ignores local environment files.
