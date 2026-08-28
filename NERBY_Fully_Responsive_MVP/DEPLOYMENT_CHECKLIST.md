# NERBY launch checklist

## A. Domain and hosting
- Buy a domain after checking trademark availability.
- Deploy the Vite build to Vercel, Netlify or Cloudflare Pages.
- Add the production domain to Supabase Auth settings if authentication is enabled.

## B. Supabase
- Create project.
- Run `supabase/schema.sql`.
- Add environment variables.
- Configure storage bucket for business images (private by default, or public only for intended public assets).
- Add owner/admin role strategy.
- Turn on database backups and monitoring.

## C. Google Maps
- Create a Google Cloud project.
- Enable Maps JavaScript API if you want the embedded map.
- Restrict the browser API key to your production domain and required APIs.
- Keep billing/usage limits and alerts enabled.
- Google Maps links/directions already work without the JavaScript API key.

## D. Real business data
Start with one city and 3–5 categories.
- Get owner consent before publishing business details/photos where required.
- Verify phone/address.
- Create a process for owner claims, corrections and removals.
- Never invent ratings/reviews.

## E. Launch safety
- Add Privacy Policy, Terms, Cookie/consent notices where applicable.
- Add reporting and moderation.
- Rate-limit forms and reviews.
- Add CAPTCHA/anti-spam before public launch.
- Validate phone numbers and user-generated content.
- Create admin audit logs.

## F. Monetization
Launch free listings first. After you prove business value:
- Premium listing subscription
- Qualified leads
- Clearly labelled sponsored placement
- Booking commission
- Business SaaS

## G. Metrics
Track:
- Searches
- Result clicks
- Calls
- Directions clicks
- Business claims
- Leads
- Reviews
- Weekly/monthly active users
- Retention
- Paid conversion
