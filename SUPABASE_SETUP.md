# Supabase Setup Guide

## Step 1: Create Supabase Project

1. Go to [https://supabase.com](https://supabase.com)
2. Sign up or log in
3. Click "New Project"
4. Fill in:
   - Project name: `grow-pr`
   - Database password: (create a strong password)
   - Region: Choose closest to Puerto Rico (e.g., US East)
5. Click "Create new project" and wait for setup to complete

## Step 2: Create Database Table

1. In your Supabase dashboard, go to **SQL Editor**
2. Click "New Query"
3. Copy and paste the contents of `supabase/schema.sql`
4. Click "Run" to execute the SQL

This will create:
- `subscribers` table with all required fields
- Indexes for performance
- Row Level Security policies
- Age validation (must be 21+)

## Step 3: Get API Credentials

1. In Supabase dashboard, go to **Settings** → **API**
2. Copy these values:
   - **Project URL** (looks like: `https://xxxxx.supabase.co`)
   - **anon/public key** (starts with `eyJ...`)

## Step 4: Configure Environment Variables

1. In the `landing-page` directory, create `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_project_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key_here
```

2. Replace the placeholder values with your actual credentials from Step 3

## Step 5: Test the Setup

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Visit `http://localhost:3000/join` and test the form

## Verify Database

After submitting a test form, check your Supabase dashboard:
1. Go to **Table Editor**
2. Select `subscribers` table
3. You should see your test entry

## Security Notes

- ✅ Row Level Security (RLS) is enabled
- ✅ Public can only INSERT (sign up)
- ✅ Only authenticated users can SELECT (read data)
- ✅ Age validation enforced at database level
- ✅ Email uniqueness enforced
- ⚠️ Never commit `.env.local` to git (already in .gitignore)

## Troubleshooting

**Error: "Failed to create subscription"**
- Check that your Supabase credentials are correct in `.env.local`
- Verify the table was created successfully
- Check Supabase logs in dashboard

**Error: "This email is already registered"**
- This is expected behavior - each email can only register once
- Check the subscribers table to see existing entries

**Age validation error**
- Database enforces age >= 21
- Frontend also validates before submission
