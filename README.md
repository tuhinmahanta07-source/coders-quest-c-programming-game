# Coder's Quest — run and publish

## Run locally with a real C compiler
Requirements: Node.js 18+ and GCC.

Install Node.js from https://nodejs.org/.
- Windows: install GCC via MSYS2 (https://www.msys2.org/) or MinGW-w64 and add GCC to PATH.
- macOS: run `xcode-select --install`.
- Ubuntu/Debian: `sudo apt update && sudo apt install build-essential`.

Check `node --version` and `gcc --version`, then:
```bash
npm install
npm start
```
Open http://127.0.0.1:3000. Enter program input in the stdin box and press **Run & test with GCC**. The app shows compile errors, output, stderr, exit code and stops execution after 3 seconds.

## Progress transfer
Export my save downloads a JSON save. Import it on another device. Automatic cloud sync is optional; configure Supabase URL and public anon key in app.js and create this table/policies in Supabase SQL Editor:
```sql
create table public.quest_progress (
 user_id uuid primary key references auth.users(id) on delete cascade,
 progress jsonb not null default '{}'::jsonb,
 updated_at timestamptz not null default now()
);
alter table public.quest_progress enable row level security;
create policy "Read own save" on public.quest_progress for select using (auth.uid()=user_id);
create policy "Insert own save" on public.quest_progress for insert with check (auth.uid()=user_id);
create policy "Update own save" on public.quest_progress for update using (auth.uid()=user_id) with check (auth.uid()=user_id);
```
Set `SUPABASE_URL` and `SUPABASE_ANON_KEY` at the top of app.js. Never use a service_role key in browser code.

## Publish the shareable game
1. Create a GitHub repository and upload the *contents* of this folder to its root.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Share the GitHub Pages URL once it is published.

Important: GitHub Pages hosts only static files. It does not run Node.js or GCC, so the hosted link provides the game interface and local browser save/export/import, but not real C execution. For a public compiler, deploy a dedicated hardened sandbox (e.g. self-hosted Piston/Judge0 with isolation and resource limits). Do not expose this basic local compiler server to the public internet: user-submitted C code is untrusted and can damage or exhaust a server.

The Share button shares the game URL, not your personal progress. Each player has a separate save. Cloud sync requires Supabase setup. The current mission pass logic rewards successful compilation/execution; it is not a full hidden unit-test grader for all 33 algorithms.
