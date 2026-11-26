# CloudWings Web

Browser-based conversion starter for the supplied Qt/C++ CloudWings Airline Management System. It keeps the original product identity and core workflows: sign in/register, admin dashboard, flight management, passenger flight search, bookings, passenger list, and reports.

## 1. Run locally

Install Node.js 20 or newer. In this folder run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

### Preview mode

If Supabase is not configured, the app runs in browser-only preview mode. Demo data is stored in that browser's local storage, so it is **not shared between devices** and is not suitable for real users.

Demo administrator:
- Username: `admin`
- Password: `admin123`

This demo login is only for preview. Do not use it as a real production administrator account.

## 2. Set up shared online database (Supabase)

1. Create a Supabase project at https://supabase.com/.
2. Open **SQL Editor → New query**.
3. Copy all contents of `supabase/schema.sql` and run it.
4. In Supabase **Project Settings → API**, copy the Project URL and anon/public key.
5. Copy `.env.example` to `.env` and fill in:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

6. Restart the dev server. New registrations create passenger accounts.
7. Register your own account, confirm the email if Supabase asks, then sign in once.
8. In Supabase SQL Editor, promote only your account to admin:

```sql
update public.profiles
set role = 'admin'
where email = 'YOUR_REGISTERED_EMAIL';
```

Sign out and sign in again. The Admin workspace should now appear.

**Important:** Never put the Supabase `service_role` key in this frontend or in Vercel environment variables. Only use the anon/public key. Row Level Security is enabled in the supplied schema.

## 3. Deploy to Vercel

1. Push this folder to a new GitHub repository.
2. In Vercel choose **Add New → Project** and import that repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Add Environment Variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. Deploy. Vercel will provide a public `https://...vercel.app` link.

The included `vercel.json` supports client-side route fallback.

## Notes / current scope

- This is a web reimplementation, not a direct compilation of the Qt Widgets executable. Browser apps cannot directly reuse the desktop SQLite database.
- Supabase mode shares accounts, flights, and bookings online. The demo mode is local-only.
- The current web version includes the primary workflows. PDF/print receipts, advanced date-range report exports, password-change UI, and some of the original desktop validation/report details still need a follow-up implementation pass.
- For production use, configure Supabase email confirmation and SMTP, review RLS policies, add backups, and test all admin/passenger workflows with separate accounts before sharing publicly.
