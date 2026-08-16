# Khmer Wedding Invitation — Admin / Viewer

This version is designed for GitHub Pages + Supabase.

1. Create a Supabase project.
2. Run `supabase-schema.sql` in Supabase SQL Editor.
3. Create the Admin account in Supabase Dashboard → Authentication → Users.
4. Open `index.html` and replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY`.
5. Upload `index.html`, `.nojekyll`, and `supabase-schema.sql` to GitHub.
6. Enable GitHub Pages from `main` / root.

Viewer: normal GitHub Pages URL.
Admin: same URL with `#admin`.

The password is handled by Supabase Auth. Viewer has read-only access; only authenticated users can update the wedding row through Row Level Security.
