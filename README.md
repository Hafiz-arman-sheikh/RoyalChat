# RoyalChat

A messenger-style realtime chat web app built with vanilla HTML, CSS and JavaScript, backed by Supabase.

## What it does

- Sign up and log in with Supabase Auth (session kept in session storage)
- Browse people and start one-to-one chats
- Send and receive messages in realtime via Supabase Realtime channels
- Read receipts and message timestamps
- Responsive chat layout with a red-gradient visual style

## Tech stack

- HTML, CSS, JavaScript (no build step)
- Supabase Auth, PostgreSQL and Realtime (`@supabase/supabase-js` via esm.sh)
- SQL setup in `setup.sql` (`rc_profiles` and message tables)

## Setup

1. Create a Supabase project and run `setup.sql` in its SQL Editor.
2. Set the Supabase project URL and publishable key in `app.js` (`SUPABASE_URL` and `SUPABASE_KEY`). Never use a service-role key in the browser.
3. Open `index.html` in a browser (or serve the folder with any static server) and create an account.

## Files

- `index.html` — chat UI
- `app.js` — auth, profiles, chats, messages and realtime subscriptions
- `style.css` — layout and styling
- `setup.sql` — database tables and policies
- `cleanup-test-data.sql` — remove test data

## Status

Personal project by Arman Sheikh. Realtime messaging depends on a configured Supabase project; without it the app cannot connect.
