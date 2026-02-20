# Problem Market

Simple Node/Express/MongoDB app for posting/adopting/solving problems. Includes JWT auth and bcrypt password hashing.

Quick start

1. Copy `.env.example` to `.env` and set values (database file, `JWT_SECRET`, `PORT`).
2. Install dependencies:

```bash
npm install
```

3. Start the server:

```bash
npm run dev
```

4. Open http://localhost:5000

API endpoints

- `POST /api/auth/register` {name,email,password}
- `POST /api/auth/login` {email,password}
- `GET /api/problems`
- `POST /api/problems` (auth) {title,description,tags}
- `GET /api/problems/mine` (auth)
- `PUT /api/problems/:id/adopt` (auth)
- `PUT /api/problems/:id/solve` (auth)
- `DELETE /api/problems/:id` (auth, author only)

Notes

- The frontend is minimal static HTML under `public/` and uses `localStorage` to store the JWT.
- Tested with Node 24+.
