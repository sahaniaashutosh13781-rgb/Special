# Specail

A messaging app built with plain HTML, CSS and JavaScript on top of Supabase.
Works on desktop (sidebar + chat side by side) and mobile (full-screen pages).

## Project structure

```
specail/
├── index.html
├── css/styles.css
├── js/
│   ├── config.js      <- your Supabase URL + anon key go here
│   ├── supabase.js    <- creates the client
│   ├── ui.js          <- small helpers (toast, escapeHtml, ...)
│   ├── auth.js        <- sign in / sign up / sign out
│   └── app.js         <- session handling, app shell, conversation list
└── supabase/schema.sql
```

## Setup

1. Create a free project at https://supabase.com.
2. Open **SQL Editor -> New query**, paste all of `supabase/schema.sql`, click **Run**.
3. Open **Project Settings -> API**. Copy the **Project URL** and the **anon public** key into `js/config.js`.
4. (Easier testing) **Authentication -> Providers -> Email**: turn off "Confirm email" while developing.
5. Serve the folder locally (any one of these):
   - `npx serve .`
   - `python3 -m http.server 8000`
   - VS Code "Live Server"
6. Open the printed address, create an account, and you should land in the app shell.

## Roadmap

- [x] Step 1: project setup, database + security rules, auth, responsive shell
- [ ] Step 2: start chats by username, send messages, realtime delivery
- [ ] Step 3: unread counts, last-message previews, timestamps, group chats
- [ ] Step 4: profile editing + avatars (Supabase Storage), PWA install, deploy
