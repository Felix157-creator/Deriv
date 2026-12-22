# DERIV TRADERS X — Netlify deployment starter

Domain target: https://derivtraderx.co.ke

## Included now
- Responsive public landing page, registration/login UI and member dashboard shell.
- Supabase Auth integration (email/password); successful sign-in opens the dashboard.
- Netlify Functions directory, health function, SPA routing and basic security headers.
- No secrets embedded in the repository.

## Required setup
1. Create a Supabase project. In Authentication > URL Configuration, set Site URL to `https://derivtraderx.co.ke` and add that URL to allowed redirect URLs.
2. In Supabase Authentication settings, decide whether email confirmation should be enabled. If you require instant access after signup, turn off email confirmations deliberately; otherwise users must confirm their email before first login. Apply appropriate abuse protections and rate limits.
3. Copy `public/config.js.example` to `public/config.js`, then enter the Supabase project URL and anon/publishable key. This key is intended for browser use; protect all tables with Row Level Security. Never use service_role in the browser.
4. Push the project contents to a private Git repository. In Netlify choose Add new project > Import an existing project, connect the repository, and deploy. No build command is required; publish directory is `public`.
5. In Netlify, add `derivtraderx.co.ke` under Domain management and follow the DNS records Netlify provides. Wait for HTTPS provisioning.
6. Test `/api/health`, registration, sign-in, sign-out and mobile layout.

## Supabase database security
This starter currently uses Supabase Auth only and does not create user profile tables. If you add profile tables, enable RLS and policies restricting each member to their own row (`auth.uid() = user_id`). Do not expose privileged service keys.

## Deriv integration status
Deriv OAuth and trading are NOT active in this starter. Before enabling them, register the exact callback URI with Deriv, implement server-side OAuth state + PKCE, securely store tokens, validate account ownership, and test demo account flows. The callback URL should be selected and documented consistently before registering it with Deriv. Do not collect Deriv passwords or store access tokens in browser storage.

Live order placement is intentionally disabled. A production trading release still needs a complete, tested proposal/buy/sell/contract monitoring lifecycle, explicit order confirmation, risk limits, audit logging, error handling, and demo testing. Do not advertise this starter as a functioning live-trading terminal.

## Environment variables
Supabase public URL and anon/publishable key are placed in `public/config.js` because they are designed for browser clients; database access must be protected by RLS. Any future private OAuth credentials and encryption keys must be set in Netlify UI under Site configuration > Environment variables, scoped to Functions, never committed to Git or placed in public files.
