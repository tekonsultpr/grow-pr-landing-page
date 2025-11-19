# Grow PR - Landing Page

Modern, responsive landing page for Grow PR cannabis community built with Next.js 14, TypeScript, and Tailwind CSS.

## Features

- 🎨 Cannabis-themed design with green/gold color palette
- 📱 Fully responsive layout
- ⚡ Built with Next.js 14 App Router
- 🎭 Smooth animations and transitions
- 🌿 Sections: Hero, About, Strains Gallery, CTA, Footer

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Navigate to the landing page directory:
```bash
cd grow-pr-website/landing-page
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
landing-page/
├── app/
│   ├── layout.tsx       # Root layout
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles
├── components/
│   ├── Hero.tsx         # Hero section
│   ├── About.tsx        # About section
│   ├── StrainsGallery.tsx  # Strains showcase
│   ├── CTA.tsx          # Call-to-action
│   └── Footer.tsx       # Footer
├── tailwind.config.ts   # Tailwind configuration
└── package.json
```

## Color Palette

- **Grow Green**: Primary brand color (#22c55e - #14532d)
- **Grow Gold**: Accent color (#facc15 - #713f12)
- **Dark Background**: Gray-900 to Black gradient

## Build for Production

```bash
npm run build
npm start
```

## Module 2: Membership Form ✅

The membership form is now complete with:
- Form validation (age 21+, email format)
- Supabase integration
- Success page with next steps
- API route for secure data submission

### Setup Supabase

See `SUPABASE_SETUP.md` for detailed instructions.

Quick setup:
1. Create Supabase project
2. Run SQL from `supabase/schema.sql`
3. Copy credentials to `.env.local`
4. Test at `/join`

## Module 3: Admin Dashboard ✅

Complete internal dashboard for managing subscribers:
- **KPI Cards**: Total subscribers, recent signups, preference breakdown
- **Visual Chart**: Product preference distribution
- **Subscriber Table**: Full data view with search, filter, sort
- **Pagination**: 10 items per page
- **CSV Export**: Download filtered subscriber data

### Access Dashboard

**URL:** `/admin` (e.g., `http://localhost:3000/admin`)

**Features:**
- Search by name or email
- Filter by product preference
- Sort by date (newest/oldest first)
- Export to CSV with one click

See `ADMIN_DASHBOARD.md` for detailed documentation.

## Project Routes

- `/` - Landing page
- `/join` - Membership form
- `/join/success` - Success confirmation
- `/admin` - Admin dashboard (⚠️ add auth for production)

## Next Steps

- Add authentication to `/admin` route
- Add image assets for strains
- Deploy to Vercel/Netlify
- Add analytics tracking
