# UAWEES Online Voting Platform

Secure online voting for Unilorin Association of Water Resources and Environmental Engineering Students.

## Features

- Secure matric number + password login
- Anonymous voting
- Tamper-proof vote records with hash chains
- One vote per student per election
- Role-based access control
- Audit logging
- Mobile-first responsive design

## Tech Stack

- Next.js 14 + React + Tailwind CSS
- NextAuth.js for authentication
- PostgreSQL + Prisma ORM
- bcrypt password hashing
- SHA-256 vote hash chains

## Setup

```bash
npm install
npx prisma generate
npm run dev
```

## Default Login

| Role | Matric Number | Password |
|------|--------------|----------|
| Super Admin | 20/56ed000 | admin123 |
| Voter | 20/56ed001 | password123 |

## Security

- Vote table has no userId column (anonymity enforced at schema level)
- Each vote is cryptographically hashed and chained
- One-vote lock prevents double voting
- All admin actions are logged

## License

Confidential - UAWEES Internal Use Only
