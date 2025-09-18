# Backend (Serverless API)

Deploy this folder as a separate Vercel project if you want a dedicated backend origin.

Endpoints mirror the monorepo `api/` endpoints:
- /api/user/enhanced/[userId]
- /api/user/enhanced/by-username/[username]
- /api/user/compare/[user1Id]-[user2Id]
- /api/roblox/search

Deploy steps
1) Create a new Vercel project and set the project root to this `backend/` folder.
2) No build step needed (Node Functions). Just deploy.
3) Copy the deployment URL. Example: https://click-buy-reveal-backend.vercel.app
4) In the frontend project, set `VITE_API_BASE_URL` to that URL and redeploy the frontend.

Note: If you keep the monorepo functions at repo root `api/`, remove or ignore them when using this split backend to avoid confusion.
