GLOBAL BUSINESS — SUPABASE CONNECTED PACKAGE

Files
- index.html: combined Dashboard + Marketplace + business management pages.
- supabase_setup.sql: database table and Row Level Security policies.

SETUP (do these steps in order)
1. Open your Supabase project: https://supabase.com/dashboard/project/qjpxbgeltxzykvrfbkvj
2. Open SQL Editor > New query. Open supabase_setup.sql, copy all its contents, paste into SQL Editor and click RUN.
3. Deploy index.html (and this folder if desired) to your Netlify site. The Supabase project URL and publishable key are already configured in index.html.
4. Open the deployed site, create an account with your email and a password of at least 8 characters. If email confirmation is enabled, confirm the email first, then sign in.
5. Sign in on another device with the same account. Your private workspace records will load from Supabase.

SECURITY / IMPORTANT LIMITS
- Browser code contains only the Supabase publishable key. Never put a Supabase secret/service-role key in index.html or send it in chat. A secret key was previously exposed; rotate/revoke it in Supabase API Keys before production use.
- The SQL enables Row Level Security: each signed-in user can access only their own workspace.
- This version synchronizes each user's private workspace as JSON. It does NOT yet publish products from all users into one shared public marketplace, provide admin moderation, KYC, payment collection, automatic 5% commission collection, or delivery integrations. Customer payments remain directly with sellers. 5% is a tracking calculation only.
- Test using a new account before relying on it. Export a backup before replacing an older deployment.
