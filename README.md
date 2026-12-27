# Grow / 2027 Vision Binder

A mobile-friendly personal web app with forest-green / cream / brown styling, five personalized goals, exactly three daily tasks, a savings tracker, and a journal.

## Current behavior
- Works as a static website.
- Saves goals, task checkmarks, savings, and journal entries in the current browser using `localStorage`.
- Daily tasks reset when the local calendar date changes.
- No account, server, or cloud sync is configured by default.

## Publish it as a website (free-tier options may be available)
1. Create a GitHub repository and upload `index.html`, `manifest.json`, and this README.
2. Import the repository into Vercel, or use another static host.
3. Deploy. Vercel's official docs: https://vercel.com/docs/deployments

You can also deploy a static site by uploading the folder/archive through Vercel Drop: https://vercel.com/docs/deployments (look for Vercel Drop). Keep the project claimed in your hosting account so the URL remains available.

## Important: cloud sync is NOT enabled yet
Cloud sync needs a database and authentication project. This starter intentionally does not pretend local browser storage is cloud sync. To make it sync across devices, configure Supabase Auth + a per-user database table and add authenticated read/write calls in the app. Official docs:
- Supabase + Vercel integration: https://supabase.com/docs/guides/integrations/vercel-marketplace
- Supabase auth redirect URLs: https://supabase.com/docs/guides/auth/redirect-urls
- Supabase deployment guidance: https://supabase.com/docs/guides/deployment

Do not paste a Supabase service-role/secret key into browser code. Only use a publishable/anon key in the frontend, and enforce row-level security so each signed-in user can read and write only their own data. A production cloud-sync build should add sign-in/sign-out, ownership checks, conflict handling, and backup/export.

## Mobile use
After deployment, open the website on your phone. In a supported browser, use its browser menu and choose “Add to Home screen” / “Install app” if offered. The manifest is included; for best installability, serve the app over HTTPS and add app icons plus a service worker.

## Personalization included
- Board exams: target 95%+, deadline 17 February 2027, initial progress 80% (user-reported preparation range 75–90%).
- Class 11 readiness: deadline 30 June 2027.
- Fitness: deadline 30 September 2027.
- Language learning: deadline 31 December 2027.
- AI fundamentals + first project: deadline 31 December 2027.
- Daily tasks: exactly 3.
- Budget: ₹0; savings tracker starts at ₹0.
