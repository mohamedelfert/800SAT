# 800SAT

Laravel content/portfolio-style website with a public frontend and admin-managed articles, projects, FAQs, contacts and settings.

## Confirmed scope

Front controller and dashboard controllers cover articles, contacts, FAQs, projects, roles, settings and users. Request classes validate article, FAQ, project and setting writes. Models exist for these content types.

## Technology

PHP, Laravel, Laravel Mix/Vite (confirm package.json), permission middleware

## Local setup

composer install; configure .env; php artisan key:generate; php artisan migrate --seed; npm install; build assets according to package.json; php artisan serve.

## Configuration and security

- Keep credentials, API tokens, SMTP passwords, database passwords and production URLs out of Git.
- Use environment variables or the application's documented secret-management mechanism.
- Review upload paths, file permissions, authentication and authorization before production deployment.
- Do not use production data or live payment credentials in a local development environment.

## Verification status

This README is based on the tracked repository structure and source files reviewed for this documentation pass. It does not claim that the application was installed, that migrations or tests were executed, or that external integrations were verified. Confirm version-specific commands and environment requirements against the current checkout before deployment.

## Repository

- GitHub: https://github.com/mohamedelfert/800SAT
- Default branch observed during review: `main`
