# Video Player App

Vimeo video streaming app with search, favorites, watch history and autoplay.

## Features

- Trending feed, search and categories
- Related videos with optional autoplay
- Favorites and watch history without an account
- Light and dark themes

## Stack

- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS 3, shadcn/ui, TanStack Query 5
- **Database:** MongoDB
- **Tooling:** ESLint, Prettier

## Setup

Requires Node.js 18, Yarn, MongoDB and a Vimeo access token.

```bash
git clone git@github.com:IgrPhillipe/video-player-app.git
cd video-player-app
yarn install
yarn dev
```

App: `http://localhost:3000`.

Variables in `.env`:

- `NEXT_PUBLIC_VIDEOS_API_URL`: Vimeo API base URL
- `NEXT_PUBLIC_VIDEOS_API_KEY`: Vimeo access token, exposed to the browser
- `MONGODB_URI`: MongoDB connection string
- `NEXT_PUBLIC_DB_NAME`: MongoDB database name

## Scripts

| Command | Description |
| --- | --- |
| `yarn validate` | Prettier formatting, types and lint |
