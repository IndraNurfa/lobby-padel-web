# lobby-padel-web

Frontend for Lobby Padel court booking: Next.js 15 (App Router), TypeScript strict, Tailwind CSS, NextAuth v4 as a server-side session carrier. It talks to [`lobby-padel-api`](https://github.com/IndraNurfa/lobby-padel-api) through a server-side proxy.

Status: **M0 skeleton** (the default Next.js page). The real app starts at M10. Design lives in [`docs/planning`](docs/planning) (see `04-lld/07-frontend.md`).

## Requirements

- Node.js 22 or newer, pnpm (`corepack enable`)
- [gitleaks](https://github.com/gitleaks/gitleaks) (`brew install gitleaks`)

## Local setup

```bash
git clone https://github.com/IndraNurfa/lobby-padel-web.git
cd lobby-padel-web
pnpm install
pnpm hooks                  # enable the gitleaks pre-commit hook
cp .env.example .env.local  # fill in locally; env files are git-ignored
pnpm dev                    # http://localhost:3000
pnpm check                  # lint, typecheck, format check, test, build
```

## Rules

- Nothing is committed to `main` directly. One branch and one pull request per feature, small conventional commits.
- Secrets live only in local, git-ignored env files. `.env.example` holds variable names only. Only the Midtrans client key and Snap URL may be `NEXT_PUBLIC_`.
- CI (lint, typecheck, format, test, build, secret scan) must pass before merge.
