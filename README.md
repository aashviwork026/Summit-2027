# Summit 2027 — Stage 1 prototype

A mobile-first React + TypeScript + Tailwind prototype for a playful personal goals and habit tracker.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Architecture

- `src/App.tsx` contains the prototype UI and interaction flows.
- `repository` is the persistence boundary. It currently uses `localStorage` under key `summit-2027-v1`; replace its `load`, `save`, and `clear` implementations with Supabase calls in a future stage.
- Theme colours and surfaces are CSS custom properties in `src/styles.css`; light/dark modes are switched with `data-theme` on the document root.
- Sample data is seeded on first load. Settings > Delete all local data clears the local browser data and restarts onboarding.

## Prototype scope and known limitations

- Stage 1 only. No authentication, cloud sync, Google Calendar integration, web push, external event alerts or buddy features.
- Reminders are saved preferences only; browser notifications are not sent.
- Planner supports HTML drag-and-drop on desktop and date-picker rescheduling as a touch-friendly alternative.
- Habit frequencies are captured in the data model and creation UI. This review build seeds a daily/weekly/every-three-days mix, but the full recurrence engine and custom weekday editor are not yet implemented.
- Insights currently use the current local-day snapshot and sample weekly visualisation. Range, area and status filters persist and update the filtered task list; full historical aggregation is a follow-up before production.
- Goal breakdowns support adding camps and editing goals. Task-level milestone management is a prototype-level representation.
- Holiday dates are stored and shown in planner cells. Advance alerts are not delivered in this browser-only prototype.
- Undo is provided for record deletions while the page remains open. For refresh-safe undo, a persisted trash/restore model should be added.
- This is a functional prototype, not a production-ready application. Validate recurrence edge cases, timezone behaviour, accessibility with assistive technology, and browser storage quotas before release.
