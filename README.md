# Secure Notes (Cloudflare Workers + D1)

Upload these files to the top level of your GitHub repository.
Cloudflare build settings: build command empty, deploy command `npx wrangler deploy`.
The database is created on deploy, and the tables on the first visit.
Use Workers Paid: password hashing exceeds the Free plan CPU limit.
