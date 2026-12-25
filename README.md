# RDK 1447 H Backend

Content API for the website of Ramadhan di Kampus (RDK), the Ramadan program of the RDK organization at Universitas Gadjah Mada.

**My role:** backend developer. I moved image storage to local disk on a VPS and fixed issues for production.
**Team:** [fahmiirfanfaiz](https://github.com/fahmiirfanfaiz), [0xSyam](https://github.com/0xSyam), Abdullah Afif Habiburrohman

## Features

- Articles with cover image and draft or published status
- Article and gallery categories
- Photo gallery with multiple images per entry
- Donation totals and donor count
- Image type and size validation (5 MB)

## Architecture

```mermaid
flowchart LR
  W[Website and CMS] -->|REST| A[Express API]
  A --> C[Controllers] --> M[Mongoose models] --> DB[(MongoDB)]
  A --> F[(Uploaded images on disk)]
```

## Tech stack

Node.js, Express 5, MongoDB with Mongoose, Multer, Docker.

## Run locally

Requires Node.js 22 and MongoDB.

```bash
npm install
cp .env.example .env
npm start
```

The API runs at `http://localhost:5000`, with routes under `/articles`, `/categories`, `/galleries`, and `/donations`.

## Limitations

- No authentication layer in this version.
- No automated tests.
