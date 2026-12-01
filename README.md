# Lorentrix Training Console

Run `npm install` and `npm start` with Node 22.13 or newer.

For publishing, provision a Replit PostgreSQL database and supply its DATABASE_URL environment variable. The server applies migrations automatically. Published runs require PostgreSQL. Local development uses SQLite in .data.

The application includes 30 employee accounts, 100 assigned questions per employee, practice, warning tracking, submission review, and admin approval of marking reports. Keep this repository private because it contains authentication hashes and company training content. Employee passwords are supplied separately to the owner.
