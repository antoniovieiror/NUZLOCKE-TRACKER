# Nuzlocke Tracker

A private web app for running a Pokémon Nuzlocke competition among a group of friends. It keeps a global leaderboard across round-robin leagues played on Pokémon Showdown, validates match results through double-blind voting, and gives every player a profile showing the current state of their run.

The app was built for, and used by, a closed group of five players.

## Features

- **Global leaderboard** that adds up points from every league (win = 2, loss = 0), with tiebreakers by total points, wins, win rate and name.
- **Round-robin leagues**: when the admin creates a league, a fixture is generated automatically for every active player.
- **Double-blind match voting**: both players vote for the winner. Matching votes validate the result, and different votes mark the match as disputed for the admin to resolve. Voided matches do not count towards win rate.
- **Player profiles** with team, PC box, badges, deaths, MVP, notes and avatar. Pokémon names and sprites come from [PokéAPI](https://pokeapi.co/).
- **Save file sync**: players can upload their Pokémon Essentials save file (`.rxdata`) and the app reads their team, PC box and badge count from it, so they don't have to update their profile by hand.
- **Admin panel** to create and deactivate players, reset passwords, open and close leagues, resolve disputes, void matches and send notifications.
- **League history** with the results of every closed league.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui, lucide-react, sonner |
| Forms and validation | React Hook Form, Zod |
| Backend | Next.js Server Actions, Supabase (PostgreSQL, Auth, Storage) |
| External API | PokéAPI |
| Deployment | Vercel |

## Technical highlights

- **Save file parser** (`lib/rxdata-parser.ts`): a Pokémon Essentials save is a sequence of concatenated Ruby Marshal 4.8 streams. The parser decodes that binary format in TypeScript and extracts the party, PC box 1 and badges from the trainer and storage objects.
- **Persistent file access** (`lib/idb-file-handle.ts`): the browser's File System Access API handle for the save file is stored in IndexedDB, so a player can resync with one click on later visits.
- **Role-based access**: users have an `admin` or `player` role in the database. Admin actions check the role on the server before using the privileged Supabase client.
- **Database invariants**: a PostgreSQL function picks the next active match of a league and snapshots both teams, keeping `leagues.active_match_id` consistent (`supabase/migrations`).

## Project structure

```
app/            Routes (App Router): leaderboard, league, match, profile, history, admin, login
components/     Shared UI and layout components
lib/actions/    Server Actions (admin, matches, profiles, notifications, save sync)
lib/supabase/   Supabase clients (browser, server, admin)
supabase/       SQL migrations
docs/           Requirements and architecture specification
scripts/        Development utilities (Puppeteer screenshots)
```

## Running locally

1. Install dependencies with `npm install`.
2. Create a Supabase project and add a `.env.local` file:

   ```
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   SUPABASE_SERVICE_ROLE_KEY=...
   ```

3. Start the development server with `npm run dev` and open http://localhost:3000.

Most of the database schema was created directly in Supabase, so only part of it is in `supabase/migrations`.

## Development process

The product requirements, data model and business rules were written first as a specification (`docs/specification.md`) and the app was then built iteratively with an AI coding agent (Claude Code), reviewing each change in the running app.

## Status

Completed and no longer under active development.
