# REZELLA Web Frontend (`rezella-fe`)

Public landing website and authenticated responsive web application for **REZELLA — Health that fits your life**.

- Stack: React 19 + TypeScript + Vite + Tailwind CSS + React Router + TanStack Query.
- Connects to `rezella-be` REST API (`/api/v1`). Never connects directly to MySQL.

## Local Development

```powershell
cp .env.example .env
npm install
npm run dev
```

## Checks

```powershell
npm run typecheck
npm run lint
npm run test
npm run build
```
