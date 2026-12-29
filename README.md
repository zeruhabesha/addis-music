# Addis Music

A music catalog app for adding, editing and browsing songs, with a dashboard of statistics.

**Live site:** https://addis-music-lemon.vercel.app

## Features

- Add, edit, delete and list songs
- Statistics dashboard with charts

## Built with

React, TypeScript, Vite, Redux Toolkit, Redux-Saga, Emotion, Tailwind CSS, Express, MongoDB (Mongoose)

## Getting started

You need Node.js 18 or later.

```bash
git clone https://github.com/zeruhabesha/addis-music.git
cd addis-music
npm install
npm run dev
```

The client calls a hosted API. To use your own, change `API_URL` in `src/store/sagas/songsSaga.ts` and `src/store/sagas/statisticsSaga.ts`.

To run the API and MongoDB with Docker:

```bash
docker compose up
```

To run the API without Docker, set these variables in `server/.env`, then run `npm install` and `npm run dev` in `server/`:

| Variable | What it is for |
| --- | --- |
| `MONGODB_URI` | MongoDB connection string. Always set this to your own database. |
| `PORT` | API port (default 5000) |
| `NODE_ENV` | `development` or `production` |

## Project structure

| Path | Contents |
| --- | --- |
| `src/pages/` | Dashboard, song list and song form |
| `src/store/` | Redux store and sagas |
| `server/` | Express API |

## Related

- [addis-music-backend](https://github.com/zeruhabesha/addis-music-backend): the API on its own
