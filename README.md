# Mini ERP/CRM

Internal ERP/CRM built with Next.js, Prisma, PostgreSQL, Auth.js, Tailwind CSS, and shadcn/ui.

## Local Setup

1. Copy `.env.example` to `.env`.
2. Set `DATABASE_URL`, `AUTH_SECRET`, and `AUTH_URL`.
3. Run `npm install`.
4. Run `npm run db:migrate`.
5. Run `npm run db:seed`.
6. Run `npm run dev`.

## Demo User

- User: `Bruno`
- Email: `bruno@demo.local`
- Password: `1234`

## Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Deploy on Vercel

1. Push this repository to GitHub.
2. Create a Vercel project from the repository.
3. In Vercel Storage, create a **Neon** database from Marketplace Database Providers. This ERP uses Prisma with PostgreSQL, so Neon is the most direct Vercel-ready option.
4. Add these environment variables in Vercel:
   - `DATABASE_URL`
   - `AUTH_SECRET`
   - `AUTH_URL`
5. Set `AUTH_URL` to the production URL, for example `https://your-app.vercel.app`.
6. Vercel will run `npm run vercel-build`, which applies `prisma migrate deploy` before `next build`.
7. Do not run the demo seed in production unless you intentionally want sample data.

## Useful Commands

```bash
npm run prisma:validate
npm run db:migrate
npm run db:seed
npm run lint
npm run build
```

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
