# Human Anatomy Explorer

**"Explore the Human Body. Understand Health. Discover Anatomy."**

One human body. One centralized anatomical knowledge base. Three personalized experiences: **Student**, **Doctor**, and **Patient**.

## Quick Start (Zero External Credentials)

```bash
npm install
npm run dev
```

- Client runs on `http://localhost:5173`
- Server runs on `http://localhost:5000`
- If no local MongoDB is running on `MONGODB_URI`, the server automatically starts `mongodb-memory-server` in development and seeds the knowledge base.

## Workspace Scripts

- `npm run dev` — Start both client and server concurrently
- `npm run build` — Build server TypeScript and client Vite production bundle
- `npm run seed` — Run the database seed script
- `npm run test` — Run server test suite
- `npm run typecheck` — Type-check server and client
