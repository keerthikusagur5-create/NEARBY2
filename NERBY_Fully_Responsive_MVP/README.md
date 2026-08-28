# NERBY Fully Responsive MVP

This version combines the earlier NERBY prototype with a richer business-profile experience.

Included: responsive search, categories, restaurant menus with food photos/prices, scrollable service/price sections, reviews, hospital doctors and consultation UI, call/WhatsApp/Google Maps links, owner listing form, Supabase-ready schema.

Important: real doctor payments require a secure backend/payment provider with server-side order creation and verification. The frontend only demonstrates the flow; do not collect payment credentials here.

Run: install Node 20+, copy `.env.example` to `.env`, add Supabase keys, run `npm install`, `npm run dev`, then `npm run build`.

Run `supabase/schema.sql` in Supabase before connecting real data. For the first Ranebennur pilot, use 30–40 real businesses with permission/verification.
