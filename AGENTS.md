# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

Net Promoter Score (NPS) REST API built during Rocketseat NLW #4 (2021).
Express + TypeORM + SQLite with Jest integration tests and Nodemailer
emails. Legacy project with era-pinned dependencies.

## Commands

```bash
yarn install
yarn typeorm migration:run
yarn dev      # http://localhost:3333
yarn test     # Jest + Supertest against database.test.sqlite
```

## Structure

- `src/app.ts`: Express app wiring; `src/server.ts`: entry point (port 3333)
- `src/routes.ts`: all routes (users, surveys, sendmail, answers, nps)
- `src/controllers`, `src/services`, `src/repositories`: layered logic
- `src/models`: TypeORM entities (User, Survey, SurveyUser)
- `src/database/migrations`: TypeORM migrations
- `src/views/emails/npsMail.hbs`: Handlebars email template
- `src/__tests__`: User and Survey integration tests

## Rules for agents

- Docs-only maintenance phase: no dependency upgrades or runtime behavior changes
- `.env` and `*.sqlite` files are gitignored; never commit them
