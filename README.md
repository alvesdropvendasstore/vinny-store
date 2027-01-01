# Vinny Store — Curated Affiliate Storefront

Premium dark editorial storefront built with React, TypeScript, Vite, Tailwind CSS, Framer Motion and Lucide.

## Run locally
```bash
npm install
npm run dev
```
Production build: `npm run build`.

## GitHub + Lovable workflow
- `src/config/store.ts`: brand, logo URL, coupon, hero/campaign copy, marketplace labels and disclosure.
- `src/data/deals.ts`: typed product catalogue. Replace demo product data, images and placeholder affiliate URLs.
- Reusable UI components live in `src/components/`.
- This implementation is on `feat/luxury-affiliate-storefront` to keep `main` untouched. Review and merge the branch into `main` to synchronize via the connected Lovable GitHub integration. Keep Lovable and GitHub on the same repository/branch to avoid divergent edits.

## Before launch
Catalogue data is illustrative and affiliate URLs are placeholders. Request form and favorites are client-side only; connect a backend/auth provider to persist requests and favorites. Verify prices, stock and ratings before publishing.
