# IPTV Admin Panel (Full Next.js Scaffold)

This archive contains a full Next.js (App Router) admin panel scaffold with:

- Frontend pages (Dashboard, Users, Packages, Streams, VOD)
- Mock API routes under `app/api/*`
- Prisma schema for MySQL (replace DATABASE_URL in .env)
- Simple FFmpeg engine script (`engine/engine.py`) that demonstrates launching ffmpeg processes (for demo only)
- MAG/Stalker portal endpoint stub (`app/api/stalker/route.ts`)
- NextAuth stub in `app/api/auth/[...nextauth]/route.ts` (placeholder)

## Quick start (development)

1. Unzip the project:
   ```
   unzip iptv-admin-panel-full.zip -d iptv-admin-panel-full
   cd iptv-admin-panel-full
   ```

2. Install dependencies:
   ```
   npm install
   ```

3. Create a `.env` in the project root. Example:
   ```
   DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/iptv_panel"
   NEXTAUTH_SECRET="change_this_to_a_secure_random_value"
   ```

4. Generate Prisma client & migrate (if using a DB):
   ```
   npx prisma generate
   npx prisma migrate dev --name init
   ```

5. Start the simple FFmpeg engine (optional demo):
   ```
   npm run engine
   ```

6. Run Next.js:
   ```
   npm run dev
   ```

Open http://localhost:3000

## Notes
- API routes use in-memory arrays for demo; replace with Prisma DB operations (I included `prisma/schema.prisma`).
- The FFmpeg engine script is a simple Python demo and **not** production-ready — use systemd/supervisor and careful process management in production.
- MAG/Stalker endpoint is a stub to help integrate MAG devices; it returns sample JSON. Replace with production logic.

If you want, I can:
- Convert API routes to use Prisma + MySQL directly
- Harden the FFmpeg engine, include systemd and healthchecks
- Add NextAuth fully with providers and role-based access

