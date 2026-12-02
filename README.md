# Secret Santa — Festive Elegance
For an existing deployment, replace only index.html in the GitHub repository root. Keep config.js and the Supabase database unchanged. The bundled config.js is the original configured file. No SQL migration is required.

The six illustrated segments are decorative and do not correspond to recipients or participant count. The existing santa_reveal RPC returns the server-assigned name; repeating authentication returns the same recipient. The progress counter polls every two seconds. Participants can hide the result and clear their private code. Test with a fresh dummy group across two devices, including repeat authentication and concurrent draws, before sharing an actual invitation.

Do not commit private codes or secret keys. This update has been syntax checked, not tested against the live database.
