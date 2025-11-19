# Admin Dashboard Guide

## Overview

The Admin Dashboard provides a comprehensive view of all Grow PR subscribers with analytics, filtering, and export capabilities.

## Access

**URL:** `http://localhost:3000/admin` (development) or `https://yourdomain.com/admin` (production)

**Authentication:** Currently no authentication required (POC). See "Adding Authentication" section below.

## Features

### 1. Summary Statistics (KPI Cards)

At the top of the dashboard, you'll see 5 key metrics:
- **Total Subscribers** - All-time member count
- **Last 7 Days** - New subscribers in the past week
- **Flower Preference** - Count of members who prefer flower
- **Cartridges Preference** - Count of members who prefer cartridges
- **Edibles Preference** - Count of members who prefer edibles

### 2. Product Preference Chart

Visual bar chart showing the distribution of product preferences with:
- Color-coded bars (Green for Flower, Blue for Cartridges, Purple for Edibles)
- Percentage breakdown
- Total response count

### 3. Subscriber Table

Full table view with columns:
- **Name** - Full name of subscriber
- **Email** - Email address
- **Age** - Age (validated 21+)
- **Preference** - Product preference with color-coded badge
- **Joined** - Date and time of registration

### 4. Search & Filter

**Search Bar:**
- Search by name or email
- Real-time filtering as you type

**Product Filter:**
- Filter by: All, Flower, Cartridges, or Edibles
- Shows filtered count vs total

**Sort:**
- Toggle between newest first (default) and oldest first
- Click the sort button to switch

### 5. Pagination

- 10 subscribers per page
- Page navigation buttons
- Shows current range (e.g., "Showing 1 to 10 of 25 results")

### 6. Export to CSV

**Export Button** (top right):
- Downloads all filtered subscribers as CSV
- Includes all database fields: ID, Full Name, Email, Age, Product Preference, Created At
- Filename format: `grow-pr-subscribers-YYYY-MM-DD.csv`
- Respects current filters and search

## Environment Variables

The dashboard uses the same Supabase configuration as the membership form:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

No additional configuration needed!

## Adding Authentication (Production)

For production, you should protect the `/admin` route. Here's how:

### Option 1: Next.js Middleware (Recommended)

Create `middleware.ts` in the root:

```typescript
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // Check for admin session/token
  const isAuthenticated = request.cookies.get('admin-token')
  
  if (!isAuthenticated) {
    return NextResponse.redirect(new URL('/admin/login', request.url))
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: '/admin/:path*',
}
```

### Option 2: Supabase Auth

1. Update the RLS policy in `supabase/schema.sql`:

```sql
-- Replace the current read policy with:
CREATE POLICY "Allow authenticated reads" ON subscribers
  FOR SELECT
  USING (auth.role() = 'authenticated');
```

2. Create an admin login page at `/app/admin/login/page.tsx`

3. Use Supabase Auth to sign in admin users

4. The dashboard will automatically respect RLS policies

### Option 3: Simple Password Protection

For a quick POC protection, add a password check in the admin page:

```typescript
// In app/admin/page.tsx
const [isAuthorized, setIsAuthorized] = useState(false)

useEffect(() => {
  const password = prompt('Enter admin password:')
  if (password === 'your-secret-password') {
    setIsAuthorized(true)
  } else {
    window.location.href = '/'
  }
}, [])

if (!isAuthorized) return null
```

## Troubleshooting

**"Failed to fetch subscribers"**
- Verify Supabase credentials in `.env.local`
- Check that the `subscribers` table exists
- Ensure RLS policy allows reads (see `supabase/schema.sql`)

**Empty dashboard**
- Add test subscribers via `/join` form
- Check Supabase Table Editor to verify data exists

**CSV export not working**
- Check browser console for errors
- Ensure pop-ups are not blocked
- Try a different browser

## Performance Notes

- Dashboard loads all subscribers at once (client-side filtering)
- For 1000+ subscribers, consider server-side pagination
- Current implementation is optimized for POC with <500 subscribers

## Future Enhancements

- [ ] Add authentication/authorization
- [ ] Server-side pagination for large datasets
- [ ] Date range filters
- [ ] Email subscribers directly from dashboard
- [ ] Bulk actions (delete, export selected)
- [ ] Real-time updates with Supabase subscriptions
- [ ] Advanced analytics (growth charts, retention metrics)
