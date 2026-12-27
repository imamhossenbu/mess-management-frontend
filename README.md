# Mess Management

Web dashboard for shared-mess management with admin, manager and member roles. Next.js, TanStack Query and Zustand.

## Features

- Separate dashboards for super admin, admin, manager and member
- Meals, shopping, payments and utility bills
- Inventory and shop debts
- Monthly summary and notifications

## Tech stack

Next.js, TypeScript, Tailwind CSS, TanStack Query, Zustand, React Hook Form, Zod

## Run locally

```bash
git clone https://github.com/imamhossenbu/mess-management-frontend.git
cd mess-management-frontend
npm install
```

Create a `.env.local` file with your own values:

```env
NEXT_PUBLIC_API_URL=
```

Then start it:

```bash
npm run dev
```

## Related repositories

- [mess-management-backend](https://github.com/imamhossenbu/mess-management-backend): API for a shared-mess management system with JWT and Google sign-in and role-based access. NestJS and Prisma.
