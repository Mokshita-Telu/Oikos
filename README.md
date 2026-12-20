# Oikos — personal finance
The existing Oikos interface migrated to Vite + Supabase Auth/Postgres/Storage, ready for Vercel. Sign in with the manually created Supabase user; public signup is intentionally not provided.

## Deployment
1. Use your own Supabase project with the ledger_state RLS schema and private receipts bucket policies created during setup.
2. Upload this repository's contents to GitHub (not the ZIP itself). Do not upload personal records or secrets.
3. Import the repository into Vercel. Framework Vite; build command npm run build; output dist.
4. Add VITE_SUPABASE_URL and VITE_SUPABASE_PUBLISHABLE_KEY as environment variables. Use only the publishable key; never a database password, secret API key or service-role key.
5. Deploy and sign in with your Oikos email/password. Disable public signup in Supabase and test with sample transactions before real financial data.

## Data handling
Financial calculation units are paise. Database access is governed by Supabase RLS and each save uses a revision filter. Receipts are stored privately under the authenticated user's ID. JSON backups contain ledger records and attachment references, not attachment file contents. If moving from original Oikos, export a JSON backup there and import via Settings; reattach receipts manually. Demo mode is fictional, in-memory only. This is not a bank connection or a security-audited financial service.
