# Adri Garrido — Portfolio

A collection of selected projects and the thinking behind them.

## My Cinema

**My Cinema** is a private, mobile-first film archive for keeping a personal record of films watched. It is designed to be straightforward to use on iPhone and comfortable on Mac, including with a large collection.

### Product features

- One archive entry per film, with optional viewing dates for rewatches.
- Personal ratings from 1 to 10 and multiple optional genres.
- Title search and quick editing from the archive.
- Manual film entry that works without external movie database services.

### Technology

- Next.js and React
- Supabase Auth and PostgreSQL
- PostgreSQL Row Level Security (RLS)
- Vercel

### Engineering decisions

- Film details and viewing dates are stored separately, so rewatches don’t create duplicate film entries.
- Database changes are tracked in version-controlled Supabase migrations.
- Database access is protected with authentication and RLS policies.
- The browser uses a Supabase publishable key; private service credentials are not included in the app.

**Access:** The source repository and film collection are private. The deployed app requires owner sign-in, so it is not a public demo.

This is an ongoing personal project, developed in small slices with regular checks on mobile usability, security, and maintainability.
