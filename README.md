# Court & Rail Prep

Practice & mock test PWA for **Supreme Court Junior Court Attendant (SC)** and **RRB Station Master (RRB)** exams, with per-user cloud sync.

## Links & IDs
- **Live App (GitHub Pages):** https://nikhilk1014725.github.io/court-rail-prep/
- **GitHub Repo:** https://github.com/nikhilk1014725/court-rail-prep
- **Supabase Project Ref:** `yghgnwmfahefpadnbhfx` (`https://yghgnwmfahefpadnbhfx.supabase.co`)
- **Local Workspace:** `/Users/nikhilkumar/Projects/Court-Rail-Prep/court-rail-prep`

---

## Reminder: Turn Off After 31 Dec 2026

> **Active Window:** Needed only until **31 December 2026**.
> After **31 Dec 2026**, shut down both the website and Supabase project:

1. **Turn off the website (GitHub Pages):**
   - Go to `https://github.com/nikhilk1014725/court-rail-prep/settings/pages`
   - Under **Build and deployment → Branch**, set it to **None** (or unpublish the site / make the repo private).
2. **Turn off the Supabase backend (`yghgnwmfahefpadnbhfx`):**
   - Go to `https://supabase.com/dashboard/project/yghgnwmfahefpadnbhfx/settings/general`
   - Click **Pause project** (to keep data dormant) or **Delete project** (to remove everything permanently).
3. **Cancel the Antigravity reminder (if still active):**
   - Scheduled cron job: `0 10 1 1 *` (1 Jan at 10:00 AM).

---

## Features & Content
- **Question Bank:** 1,253 questions across 6 subjects and 103 topics (`questions.json`).
- **Study & Test Modes:** 15-day study plan, keyword/ID search, bookmarks (`★ Save`), 15-question timed sprint, full 100-question SC/RRB mocks, weak-topic drill (`<60%`), dark/light theme toggle, and JSON export/import.
- **Offline PWA:** `manifest.json`, `icon.svg`, and `sw.js` (currently `crp-v5`).

## Cloud Sync & Database (`public.user_progress`)
- **Auth:** Supabase Email/Password auth with separate **Sign in** and **Sign up** buttons in the header.
- **Table:** `public.user_progress` (1 row per `user_id`, FK to `auth.users(id) ON DELETE CASCADE`), storing `email`, `display_name`, `attempted`, `correct`, `accuracy`, `plan_days`, `mocks_count`, `state` (`jsonb`), and `updated_at`.
- **RLS:** Enabled with policy `"Users can manage own progress"` (`for all`, `using (auth.uid() = user_id)`, `with check (auth.uid() = user_id)`).
- **Low-Usage Batched Sync:** Writes are debounced by **15 seconds** (`scheduleCloudSync`) and flushed immediately on tab switch/minimize (`visibilitychange`), page close (`pagehide`), or **Sign out** (`flushCloudSync`), avoiding per-click database writes.

## Updating & Deploying
1. Add new questions to `questions.json` using **new unique `id`s** (never rename or reuse existing IDs).
2. Bump `CACHE` in `sw.js` (e.g., `crp-v5` → `crp-v6`).
3. Commit and push:
   ```bash
   git add .
   git commit -m "Update app"
   git push origin main
   ```
