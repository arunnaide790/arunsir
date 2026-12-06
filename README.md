# ARUN AI PHP Login (PostgreSQL)

## Features
- PHP 8.3 + Apache + PDO PostgreSQL
- Registration, login, logout and protected dashboard
- `password_hash()` / `password_verify()`
- Prepared statements, CSRF tokens, session ID regeneration
- HTTPS-aware secure session cookies

## Deploy free
1. Create a Neon PostgreSQL project and copy its pooled connection string (or direct connection string).
2. Create a GitHub repository and upload all files in this folder, including `Dockerfile` and `start.sh`.
3. On Render choose **New > Web Service**, connect the repository, select **Docker**, and choose the Free instance.
4. Add environment variable `DATABASE_URL` with the complete PostgreSQL connection string from Neon. Keep it secret; do not put it in source code or commit it to GitHub.
5. Deploy. Open the generated `https://...onrender.com/register.php` URL.

The PHP app creates the `users` table automatically on the first database connection.
Neon Free plan has usage and storage limits; check its current plan details.
Render Free web services sleep after 15 minutes without traffic and can take about a minute to wake up.

## Local setup
Requires PHP with `pdo_pgsql` enabled and PostgreSQL. Set `DATABASE_URL`, then run:
`php -S 127.0.0.1:8000`
Open `http://127.0.0.1:8000/register.php`.

## Security notes
- Use a unique strong database password.
- Never expose `DATABASE_URL`.
- Use HTTPS in production.
- Add email verification, rate limiting, password reset and monitoring before public production use.
