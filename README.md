# العربية التفاعلية — Interactive Arabic Educational Platform

A complete bilingual (Arabic RTL / English LTR) educational portal featuring:
- **Interactive Arabic Games (A1–C2)**, **Illustrated Stories**, and **Listening Comprehension (A1–C2)**.
- **Al-Arabiyyah Bayna Yadayk (العربية بين يديك)** Book 1 Part 1 (8 units, 72 lessons, 693 interactive exercises, 4 «اختبر نفسك» reviews, and Midterm Exam).
- **Real User Authentication & Role-Based Access Control (RBAC)** (`student`, `admin`, extensible to `teacher` & `supervisor`).
- **Student Portal** (My Profile, My Learning, My Progress & Attempt History, Revision Recommendations, My Achievements & Certificates).
- **Admin Dashboard** (Student Management, Content Management CMS + PDF Upload, Progress & Analytics + CSV Export, Platform Settings).

## Production Deployment (GitHub + Vercel + Supabase)

1. **Create a free Supabase project** at [supabase.com](https://supabase.com).
2. **Initialize the database & Row-Level Security (RLS)**:
   - Open **SQL Editor** in Supabase and run `supabase/schema.sql`.
   - Next, run `supabase/seed_book1a.sql` to populate Book 1 Part 1 (8 units, 72 lessons, 693 exercises).
3. **Configure Frontend & Vercel Environment Variables**:
   - Copy `config.example.js` to `config.js` and add your `supabaseUrl` and `supabaseAnonKey` (or enter them in the app's **Backend Setup** dialog).
   - In **Vercel Project Settings → Environment Variables**, add:
     - `SUPABASE_URL`
     - `SUPABASE_SERVICE_ROLE_KEY` (used securely by `/api/admin-actions.js` for admin-only password resets and account status updates).
4. **Promote your Administrator Account**:
   - Register your account through the platform's Sign Up form.
   - In Supabase SQL Editor, run:
     ```sql
     update public.profiles set role = 'admin' where email = 'your-admin-email@example.com';
     ```

## Local Full-Stack Mode (Python 3 + SQLite)

You can also run the full platform locally with real SQLite database persistence and PBKDF2-SHA256 authentication:
```bash
python3 server/portal_server.py
# Open http://127.0.0.1:8787
```
Default local admin credentials can be overridden with `PORTAL_ADMIN_EMAIL` and `PORTAL_ADMIN_PASSWORD`.
