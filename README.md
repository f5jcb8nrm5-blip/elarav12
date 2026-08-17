# Elara V9 — Staffing Intelligence + Reports

Elara V8 keeps all V7 workforce features and adds the owner peace-of-mind layer:

## Added
- Staffing templates for Slow / Regular / Peak / custom seasons
- Staffing Confidence score and live coverage health
- Conflict detection for overlaps, availability, daily/weekly limits and rest rules
- Factual employee reliability dashboard (on-time rate, late arrivals, call-outs, completed shifts, pickups)
- Employee call-out flow that immediately reopens the staffing position and urgently alerts the owner
- Company schedule rules for weekly/daily hours, minimum rest, breaks and OT thresholds
- Labor budget visibility directly inside Staffing Planner
- Weekly / biweekly / monthly publishing choice


## Fresh install
Run `supabase.sql` in a new Supabase project.


## V9 Reports Center

Owner Reports adds Week / Biweekly / Month workforce analytics with employee and location filters. It calculates worked hours net of recorded breaks, scheduled-vs-worked variance, overtime, break adherence, late starts, call-outs, coverage, labor budgets, and estimated wages. Owners can download a landscape PDF for the selected period and filters. No database migration is required when upgrading from V8 because Reports uses existing V8 tables.


## V11 accountability additions
- Change History audit timeline
- Employee schedule acknowledgement with owner completion tracking
- Availability deadlines with submission progress




# Fresh GitHub / Fresh Supabase / Fresh Vercel Setup

Use this package for a completely new Elara deployment.

1. Create a brand-new Supabase project.
2. In Supabase → SQL Editor, run `fresh-install.sql`.
3. Create a brand-new GitHub repository.
4. Upload the contents of this folder exactly as shown.
5. Create a brand-new Vercel project and import the GitHub repo.
6. Add these environment variables in Vercel:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY` (use your Supabase publishable key as the value)
7. Deploy.
8. In Supabase → Authentication → URL Configuration, set the Site URL and Redirect URL to the new Vercel URL.
9. Test Create Account, Create Company, Company Join Key, Join Company, Staffing Planner, Team Chat, and Sign out.
