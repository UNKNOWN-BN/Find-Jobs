# NOOR

A responsive opportunity platform for business deals, job listings, job applications and business ideas. The public site is static and deployable on GitHub Pages; Supabase provides authentication and the database.

## Contact

Public contact email: **imbiplob01@gmail.com**. Job applications and ideas are stored privately in Supabase for authorized team review; the static GitHub Pages site does not automatically email submissions.

## Features

- Public pages for business deals, jobs, ideas and About.
- Category/work-mode filters.
- Job application form and business idea submission form.
- Private team dashboard with sign-in, listing creation, publish/draft/archive status, deletion, application review and idea review.
- Row Level Security (RLS) keeps applicant and idea submissions private.
- Responsive layout for small phones (320px+), tablets, Chromebook and wide desktop screens; navigation, forms, tables and dashboard adapt to touch screens.

## 1. Create the Supabase project

1. Create a project at https://supabase.com/ and save its database password securely.
2. Open **SQL Editor** in the Supabase dashboard.
3. Paste and run `supabase/schema.sql`.
4. Open **Project Settings → API**. Copy the Project URL and the **anon/public** key.
5. In `app.js`, replace:
   - `YOUR_SUPABASE_PROJECT_URL`
   - `YOUR_SUPABASE_ANON_KEY`

   These are public browser values. Never paste the `service_role` key into `app.js`, HTML, GitHub, screenshots or chat.

## 2. Create the first team account

1. In Supabase, open **Authentication → Users** and create/invite the first account (or use the sign-up flow you manage in Supabase).
2. Confirm the account exists. Open that user and copy its **User UID**.
3. In SQL Editor, run this command after replacing the UUID with the real UID:

```sql
update public.profiles
set role = 'owner'
where id = 'PASTE-FIRST-USER-UUID-HERE';
```

The first owner can authorize teammates by creating/inviting their Supabase Auth accounts, then assigning a role:

```sql
update public.profiles
set role = 'admin'
where id = 'PASTE-TEAM-USER-UUID-HERE';
```

Use `editor` for team members who should manage listings and submissions. The current app gives owner/admin/editor the same dashboard permissions. Only trusted people should receive these roles. Role changes are intentionally done in the Supabase dashboard/SQL Editor, not from the public website.

## 3. Test locally

You can open `index.html` directly, but a local web server is more reliable. On a computer with Python installed, from the project folder run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## 4. Publish with GitHub Pages

1. Create a new GitHub repository named `noor` (or another name).
2. Upload the contents of this folder to the repository root. Keep `supabase/schema.sql` in its folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Your public URL will look like `https://YOUR-USERNAME.github.io/noor/`.
6. In Supabase **Authentication → URL Configuration**, add your GitHub Pages URL to **Site URL** and **Redirect URLs** if you later enable email-link flows.

## Security and privacy checklist

- RLS is enabled on every table in the schema.
- Public visitors can read only published deals and jobs.
- Public visitors can insert applications and ideas but cannot read them.
- Only team profiles can read/manage applications, ideas, unpublished listings and dashboard data.
- A newly registered user receives `member`, never an admin role.
- Do not add a public sign-up form unless you need one. Invite team members through Supabase.
- Never expose the Supabase service-role key. The anon key is designed for browser use only when RLS is correctly configured.
- Use strong, unique passwords and enable MFA for team accounts where available.
- Collect only information needed for an application. Publish a privacy notice and a contact method before accepting real applicants. Define a retention/deletion process for submissions.
- The current app stores CV/portfolio URLs, not uploaded CV files. Ask applicants to use links they control and avoid requesting sensitive identity documents.
- Add CAPTCHA / rate limiting before public launch to reduce spam. Supabase dashboard settings and an edge/server-side service can provide additional protection.
- Review local privacy, employment and data-protection requirements before accepting real applications.

## Important limitations / next upgrades

- GitHub Pages hosts the public frontend only. Supabase is the separate backend/database.
- Team member roles are assigned manually in Supabase SQL Editor. This avoids letting users grant themselves access.
- The dashboard currently supports creating/deleting listings, changing publication status, and updating application/idea review status. It does not include file uploads, email notifications, billing, or advanced team invitation management.
- The app is a starter platform, not a verification service. Independently check businesses, job publishers, partnership claims and any financial offer before acting on them.

## Project structure

```text
Noor/
├── index.html
├── styles.css
├── app.js
├── README.md
└── supabase/
    └── schema.sql
```
