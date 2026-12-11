# EarlySignal AI — Solution Explainer

A responsive React + Vite explainer website and interactive local demo for the ServiceNow Virtual Co-Innovation Day, Team 24 student wellbeing challenge.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). To build the production bundle, run `npm run build`; preview it with `npm run preview`.

## Demo notes

- All student and dashboard data is synthetic and illustrative.
- Student guided chat uses a fixed supportive response; it is not a live AI or clinical service.
- Staff alert decisions and case progress persist in the browser's local storage.
- A student chat is held in the page session only and is never copied into staff workflow. Only a submitted support request creates a staff alert.
- No external APIs, keys, or ServiceNow account are required.
