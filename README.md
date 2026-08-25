# nps-api

![TypeScript](https://img.shields.io/badge/TypeScript-4.x-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-0.2-FE0803?logo=typeorm&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-26-C21325?logo=jest&logoColor=white)

Net Promoter Score (NPS) REST API built during [Rocketseat NLW #4](https://rocketseat.com.br)
(February 2021): register users and surveys, email surveys to users, collect
score answers through a link, and calculate the NPS per survey.

## Features

- Users and surveys management
- Survey delivery by email (Nodemailer with Handlebars template)
- Answer collection via public GET link (`/answers/:value`)
- NPS calculation per survey: promoters, passives, detractors and final score
- Jest + Supertest integration tests with an isolated test database

## Tech stack

| Layer | Tools |
|---|---|
| Language | TypeScript |
| HTTP | Express 4 |
| ORM / DB | TypeORM 0.2 + SQLite |
| Email | Nodemailer + Handlebars |
| Testing | Jest 26, Supertest, cross-env |

## REST endpoints

| Method | Route | Purpose |
|---|---|---|
| POST | `/users` | Create user |
| POST | `/surveys` | Create survey |
| GET | `/surveys` | List surveys |
| POST | `/sendmail` | Send survey by email |
| GET | `/answers/:value` | Register score answer |
| GET | `/nps/:survey_id` | Calculate NPS for a survey |

## How to run

```bash
# requirements: Node.js 14-16 era runtime (see legacy note)
yarn install

# run migrations
yarn typeorm migration:run

# start dev server on http://localhost:3333
yarn dev

# run tests (uses database.test.sqlite)
yarn test
```

## Legacy note

Educational project from February 2021. Dependencies are pinned to that era
(TypeScript 4.1, TypeORM 0.2, Node 14-16 runtimes); expect friction on
current Node versions without upgrades. Estimated modernization effort if
picked up later: small (half-day), bumping dependencies to current majors.
No fixes are planned as part of this cleanup phase.

## License

[MIT](LICENSE)

## Author

Built by [Tiago Gonçalves de Castro](https://github.com/tiagogcastro)
· [LinkedIn](https://www.linkedin.com/in/tiagogcastro)
