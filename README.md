# Pomodoro Timer

A Pomodoro timer app inspired by [pomofocus.io](https://pomofocus.io), built with React + Vite.

## Features

- 🍅 Pomodoro / Short Break / Long Break modes
- ⏱ Start, Pause, Reset timer
- 🎨 Background color changes with mode
- ✅ Task list with add/delete/complete
- 🔔 Sound notification when timer ends
- 🔐 User authentication (sign up / sign in)
- ☁️ Tasks saved to database — persist across sessions

## Tech Stack

- React
- Vite
- CSS
- Supabase (Auth + Database)

## Getting Started

1. Create a project on [Supabase](https://supabase.com) and run this SQL:

```sql
create table tasks (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users not null,
  text text not null,
  done boolean default false,
  created_at timestamp with time zone default now()
);

alter table tasks enable row level security;

create policy "Users can only see own tasks"
  on tasks for all
  using (auth.uid() = user_id);
```

2. Copy `.env.example` to `.env` and fill in your project credentials
   (Supabase dashboard → Project Settings → API):

```bash
cp .env.example .env
```

```env
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

`.env` is git-ignored, so your keys stay out of the repository.

3. Install dependencies and run:

```bash
npm install
npm run dev
```