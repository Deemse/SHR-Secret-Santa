# Shared Secret Santa
1. Create a Supabase project. Open SQL Editor, paste setup.sql and run it once.
2. In config.js set SANTA_URL to your project URL and SANTA_KEY to your public anon (legacy JWT) or publishable key. Never use a service-role key.
3. Upload index.html and config.js to a GitHub repository and enable Pages from the main branch root (or deploy to a static host). Open the published URL.
4. Edit the sample names, create the group, save the private codes, share the same group link with everyone, and send each colleague only their own code. Keep the codes private.
5. Participants select their own name, enter their private code and spin. Repeating a reveal returns the same assignment. Progress refreshes every two seconds across devices.

The database preassigns a randomized cycle, with unique recipient and no-self database constraints. The wheel is an animated reveal, not the source of randomness. No direct browser table access. Codes are randomly generated 64-bit secrets stored as bcrypt hashes. This small-group prototype allows public room creation and has no rate limiting or cleanup; add abuse controls before broad public use. No Supabase account or hosting is configured by this package. SQL has not been executed against a live Supabase project.
