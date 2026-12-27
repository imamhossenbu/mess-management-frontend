<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Mess Management cover with a sample of its code">

# Mess Management

**Web dashboard for shared-mess management with admin, manager and member roles**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/React%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" alt="React Query">
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion">

<a href="https://github.com/imamhossenbu/mess-management-backend"><b>mess-management-backend</b></a>

</div>

---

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
