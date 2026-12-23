# HireUP (first version)
Needs Node 22.13 or newer.
1. npm install
2. Copy .env.example to .env and fill it in.
3. node --env-file=.env server.js
4. Open http://localhost:3000 (any username, your ADMIN_PASSWORD).

Data is in hireup.db; back it up. For the webhook, use an HTTPS tunnel or reverse proxy to /webhook.
