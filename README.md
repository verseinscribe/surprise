# Question for Khushi 🎀

A small static website made by Jayvansh.

## Stack
- HTML, CSS, JavaScript
- Supabase Postgres (insert-only public response)
- Vercel static hosting

## Database
Responses are stored in `public.khushi_answers`. The browser uses only the Supabase publishable key. RLS permits anonymous INSERTs only; anonymous SELECT/UPDATE/DELETE are not granted. View submitted answers in the Supabase Dashboard → Table Editor → `khushi_answers`.

## Deploy
Connect this repository to Vercel. No build command or framework is required; serve the repository root as a static site.
