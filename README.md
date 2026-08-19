# RIP CREW

Full-stack Roblox-inspired crew recruitment platform.

## Includes
- Next.js + React + TypeScript
- PostgreSQL + Prisma
- 4-step application wizard
- Unique Application IDs
- Public application tracking
- Protected staff login
- Role-based ADMIN/STAFF access
- Search/filter/sort dashboard
- Approve/reject/under review actions
- Confirmation prompts
- Private staff notes
- Complete status history
- Password hashing with PBKDF2
- HttpOnly session cookie
- Same-origin checks for mutating requests
- Database-backed rate limiting
- Server-side Zod validation
- Responsive gaming/esports visual system
- Discord integration placeholder
- Roblox profile integration placeholder

## Run locally

Requirements: Node 20+ and PostgreSQL.

1. `npm install`
2. Copy `.env.example` to `.env`
3. Fill in the PostgreSQL URL and strong admin credentials.
4. `npx prisma generate`
5. `npx prisma migrate dev --name init`
6. `npm run prisma:seed`
7. `npm run dev`

Then open:
- `http://localhost:3000`
- `http://localhost:3000/apply`
- `http://localhost:3000/check`
- `http://localhost:3000/admin/login`

## Production
- Use HTTPS.
- Use a strong random SESSION_SECRET.
- Use a production PostgreSQL database.
- Keep `.env` out of source control.
- Put the app behind a WAF/reverse proxy for additional protection.
- For high-scale deployments, move rate limiting to Redis.

## Notes
This project uses an original anime-pirate-inspired visual identity and does not bundle Blox Fruits artwork.
