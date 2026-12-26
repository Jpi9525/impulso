# Impulso

Responsive web app for managing habits, tasks and mentoring relationships. Functional prototype; the interface is in Spanish.

## Features

- Habits and tasks with recurring schedules and a calendar view
- Inbox for capturing pending items, with voice input
- Mentoring: invite a mentor or mentee, assign tasks and grade them
- User accounts, with each user's data protected by row-level security policies
- Several visual themes

## Stack

React 18, Vite 5, Supabase (authentication and PostgreSQL)

## Run locally

1. Create a Supabase project and run `supabase/schema.sql` in its SQL editor.
2. Copy `.env.example` to `.env` and add your project URL and anon key.
3. Install and start:

```bash
npm install
npm run dev
```

The app runs at http://localhost:5173.

## Structure

| File | Purpose |
| --- | --- |
| `src/App.jsx` | Screens and application state |
| `src/mentorApi.js` | Mentoring and shared-task queries |
| `src/supabase.js` | Supabase client |
| `supabase/schema.sql` | Tables and security policies |
