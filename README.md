# Open Reel

A movie discovery site built with HTML, CSS, and JavaScript. It searches TMDB for movies across release years, shows available YouTube trailers, and links to TMDB viewing options. The home page starts with movies currently playing in Nigeria and shows an online/offline indicator.

Online accounts use Supabase Auth. Accounts cannot be created until both services are configured.

## Configure movie search

1. Create a TMDB account and request a v3 API key in account settings.
2. Open \`app.js\`.
3. Replace \`PASTE_TMDB_V3_API_KEY_HERE\` with your key.

## Configure online accounts

1. Create a Supabase project.
2. In Project Settings → API, copy the Project URL and anon/public key.
3. Replace \`PASTE_SUPABASE_PROJECT_URL_HERE\` and \`PASTE_SUPABASE_ANON_KEY_HERE\` near the top of \`app.js\`.
4. In Supabase Authentication settings, enable email sign-ups and set the site's URL and allowed redirect URLs to your deployed website.
5. Check the email confirmation setting and test sign-up from the deployed site.

Use only the anon/public key in this browser app. Never put a Supabase service_role key in HTML or JavaScript. Because this is a static site, keys embedded in JavaScript are visible to visitors; set appropriate provider restrictions and usage limits.

## Run and publish

Open \`index.html\` or serve this folder from a local web server. Search and account creation need an internet connection. GitHub Pages can publish this folder with the included workflow.

## Movie data and rights

This site links to trailers hosted on YouTube and to TMDB movie pages for viewing options. It does not host or provide movie downloads. This product uses the TMDB API but is not endorsed or certified by TMDB.

## Files

- \`index.html\` — page layout, account dialog, and trailer dialog
- \`style.css\` — responsive visual design
- \`app.js\` — TMDB search, trailers, online status, and Supabase sign-up/sign-in
