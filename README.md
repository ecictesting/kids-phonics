# 小朋友 Phonics 練習 (Kids Phonics)

A kids phonics practice game playable in any browser — no Muse needed.
Elsa/Rumi animated interface, 1,182 built-in words
(962 Elsa phonics in 67 word families + 220 Rumi sight words),
natural British English audio, school worksheet sentences (Lesson 2 + Lesson 3 story),
word-status marking (unlearned/learning/known/review), daily 10,
sentence reading, parent progress page and single-word segmentation lookup,
sight words read once with a 0.35×–1.00× speed slider (default 0.55×),
parent area for adding/editing/deleting custom words, stars/progress and
spaced repetition (Leitner boxes 1–5), and an i-Learner Magic Phonics
Level 2 school-sync mode (Lesson 1–13, default Lesson 3).

Live site (GitHub Pages): https://ecictesting.github.io/kids-phonics/

## How progress is stored

- **Now (phase 1):** progress, custom words, spaced-repetition records and
  settings are saved in the browser's `localStorage`
  (key `kids-phonics-state-v1`) on each device.
- **Phase 2 (shared sync):** fill in `config.js` with a Supabase project
  (see below) and every device that enters the family password shares the
  same progress and word bank. Code updates never wipe the data, because
  data lives in the database, not in this repo.

## Updating the app

1. Edit the files in this repo (or ask RUMI in Muse to edit and push).
2. Commit/push to `main`.
3. GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root)
   redeploys automatically, usually within a couple of minutes.
4. To roll back, revert the commit and push again.

Note: `index.html` is a self-contained export (audio/images embedded as
text) because the push route used to publish this repo only accepts UTF-8
text files. The app bundle is split into `parts/rm-*.txt` chunks that `index.html`
fetches and reassembles in order; keep them together when editing.

## Phase 2: enable shared sync with Supabase (free)

1. Create a free project at https://supabase.com (sign in with GitHub).
2. In the Supabase SQL editor, run:

   ```sql
   create table public.family_state (
     family_id text primary key,
     state jsonb not null default '{}'::jsonb,
     updated_at timestamptz not null default now()
   );
   alter table public.family_state enable row level security;
   -- Family-password model: the app only reads/writes the row whose
   -- family_id matches the password-derived id entered in the app.
   create policy "family read"  on public.family_state
     for select using (true);
   create policy "family write" on public.family_state
     for insert with check (true);
   create policy "family update" on public.family_state
     for update using (true) with check (true);
   ```

   Security note: with the anon key public in `config.js`, anyone who
   finds the site could in principle read/write rows if they guess a
   `family_id`. Use a long, unguessable family password (it is hashed in
   the browser to derive `family_id` and is never stored in this repo).
   For stronger protection, switch to Supabase Auth email login later.
3. In Supabase: Project Settings → API, copy the Project URL and the
   `anon` public key into `config.js`:

   ```js
   window.KIDS_PHONICS_CONFIG = {
     SUPABASE_URL: "https://YOUR-PROJECT.supabase.co",
     SUPABASE_ANON_KEY: "YOUR-ANON-PUBLIC-KEY",
     FAMILY_ID: ""
   };
   ```

   The anon key is a public client key (safe to commit); never commit the
   `service_role` key or any password.
4. Commit/push `config.js`. The site redeploys automatically; on first
   open each device asks for the family password, then pulls/pushes the
   shared state.

## Privacy

This repo is public. It contains only game code, word lists, images and
audio — no personal data, no child data, no tokens or passwords.
