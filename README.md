# Kompi Links

Next.js 15 + Prisma + NextAuth multi-tenant link shortener.

## Setup

\`\`\bash
cp .env.example .env
pnpm install
docker compose up -d
pnpm dlx prisma migrate dev
pnpm dev
\`\`\

App runs at \`http://localhost:3002\`.

Core:
- Multi-workspace
- Short links with redirects at \`/r/[code]\`
- Click tracking & per-link analytics
- Public bio pages at \`/p/[slug]\`
