# LedgerPoint Tax Advisory — Booking Website Prototype

## Preview locally
Open `index.html` in a modern web browser.

## Deploy to Vercel
1. Create a new GitHub repository and upload `index.html` to the repository root.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Deploy. Vercel will serve the static page.
4. Add your existing domain in the Vercel project settings.

## Important prototype limitations
- Booking records are stored only in the visitor's browser (`localStorage`).
- The demo admin dashboard is public and has no login.
- No email notifications, shared database, real-time slot availability, or calendar integration are connected.
- Do not use this prototype to collect real client tax, financial, identity, or other sensitive information.

A production version should connect a Supabase database, enforce server-side booking validation, add administrator authentication and role permissions, and integrate email/calendar notifications.
