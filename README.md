# Progressa Client

Progressa is a training and activity app where you can log **any** kind of physical activity, not only the gym. This repository is the frontend, built with React. The API lives in [progressa-B](https://github.com/siemteaghesogubay-git/progressa-B).

The design is mobile first, and from 1024 px the pages get a wider layout for desktop.

## Features

- **Login and registration**, and password reset
- **Home**: a week overview, goal cards, today's summary and the Log today button
- **Plan**: a calendar where you plan sessions and mark them as done
- **Log**: log a workout, tick off nutrition goals and log sleep for a day
- **Goals**: all your goals, split into in progress and finished, with progress per goal
- **Activity**: charts of your sessions or training time per week, and a list per sport
- **Settings**: units, time format, week start, favorite sports and what you want to log

The settings, favorite sports and sport pictures are saved in the browser (`localStorage`) for now, not in the backend.

## Tech stack

- React 19 and Vite, written in JavaScript
- Axios for API calls (`src/services/api.js` adds the login token to every request)
- Recharts for the charts on the Activity page
- dnd-kit for reordering favorite sports by dragging them
- oxlint to check the code for mistakes
- GitHub Actions deploys to Azure App Service

## Folder structure

```
src/
  components/   shared components such as Sheet and Icon
  features/     one folder per area: auth, home, plan, logging, goals, activity, settings
  services/     the Axios client and the auth service
```

Pages are switched with hash routing (`#/goals` and so on) in `useRoute.js`.

## Running it locally

You need [Node.js](https://nodejs.org) (we use version 24) and the backend running.

1. Start the backend as described in its README. It should listen on `https://localhost:7064`.
2. In this folder, install and start:

   ```
   npm install
   npm run dev
   ```

3. Open `http://localhost:5173`. The backend only accepts calls from this address, so if Vite picks another port because 5173 is busy, the calls will be blocked by CORS.

The API address is set in `.env.development`:

```
VITE_API_BASE_URL=https://localhost:7064/api/
```

No secrets are stored in the frontend.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run oxlint |

## Deployment

Every push to `main` is built and deployed to Azure App Service by GitHub Actions (`.github/workflows/main_progressafrontend.yml`). The API address is read from `VITE_API_BASE_URL` when the app is built, so it has to be set for the production build.

## User feedback

We tested the app with people outside the group who train in different ways and do different activities. They told us what worked and what felt unclear or missing.

The clearest result was that testers cared more about how many times they trained than about how long, so we shifted the focus from time to sessions:

- The Activity page now shows **Sessions** first, and the chart can switch between Sessions and Time. The weeks are labelled with week numbers, and a list shows sessions or time per sport
- The weekly overview on Home ("A week in motion") can switch between Sessions and Time in the same way
- We added the Progressa logo to the app, including the login page
