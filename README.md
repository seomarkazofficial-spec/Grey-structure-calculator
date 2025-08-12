# Grey Structure Home Cost Calculator (Pakistan)

Next.js + Tailwind CSS app to estimate grey structure costs for 5 Marla, 10 Marla, and 1 Kanal homes in Pakistan, with an admin panel for updating rates by region.

## Development

1. Copy `.env.example` to `.env` and set `ADMIN_PASSWORD`.
2. Install dependencies: `npm install`
3. Run dev server: `npm run dev`

## Admin

- Visit `/admin` and login with the password from `ADMIN_PASSWORD`.
- You can edit unit rates, material factors, marla sqft per region, contingency and contractor margin.
- Data is persisted to `data/rates.json` on the server. On immutable hosts (like Vercel), this will not persist across deploys. Consider swapping to a database for production.

## PDF Export

Use the Download PDF button in the results to export the current estimate with assumptions and date.

## Tests

- Unit tests (formulas): `npm run test:unit`
- E2E (Playwright): `npm run test:e2e`


