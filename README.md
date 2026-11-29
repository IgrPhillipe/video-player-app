# Video Player App

Video streaming web app that pulls videos from the Vimeo API. Users can browse, search and watch videos, keep favorites and a watch history, and turn on autoplay, all saved in MongoDB without creating an account.

## Features
- Trending feed, title search and category shortcuts, with infinite scroll on a responsive grid
- Video page with the embedded Vimeo player, a related-videos playlist and optional autoplay of the next video
- Favorites, watch history and the autoplay setting saved in MongoDB per anonymous user (identified by an httpOnly cookie)
- Private and password-protected Vimeo videos are filtered out
- Light and dark themes, share-link copying, toasts and skeleton loaders
- Server-side prefetching with TanStack Query, client-side caching and invalidation, and Framer Motion transitions

## Tech Stack
- **Frontend:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, shadcn/ui, Radix UI, Framer Motion, TanStack Query 5, nuqs, next-themes
- **Backend:** Next.js Server Actions and Route Handlers, ky, Vimeo API
- **Database:** MongoDB
- **Tooling:** ESLint, Prettier, Husky, Yarn

## Getting Started

### Prerequisites
- Node.js 18 or later, Yarn
- A MongoDB database (for example MongoDB Atlas)
- A Vimeo API access token

### Installation
```bash
git clone git@github.com:IgrPhillipe/video-player-app.git
cd video-player-app
yarn install
```

Create a `.env` file in the project root:

```bash
NEXT_PUBLIC_VIDEOS_API_URL=   # Vimeo API base URL
NEXT_PUBLIC_VIDEOS_API_KEY=   # Vimeo access token
MONGODB_URI=                  # MongoDB connection string
NEXT_PUBLIC_DB_NAME=          # MongoDB database name
```

### Running
```bash
yarn dev
```

The app runs at http://localhost:3000. Other scripts:
- `yarn build` / `yarn start`: build and serve for production
- `yarn lint`: run ESLint
- `yarn type-check`: type-check with `tsc`
- `yarn format`: format with Prettier
- `yarn validate`: format, type-check and lint

## Project Structure
```text
src/
  app/          Routes: home, /video/[id], /favoritos, /assistidos and the user init route
  api/          Vimeo requests, Server Actions for MongoDB, TanStack Query hooks
  modules/      Page components and their content sections
  components/   Shared UI: player, playlist, sidebar, cards, skeletons
  hooks/        Vimeo player, favorites and media-query hooks
  lib/          ky, MongoDB client, React Query and motion setup
  config/       Environment variables and allowed categories
```

## Context
Built in May and June 2025. The first version used the Pexels API with a native video player; it later moved to the Vimeo API and its embedded player. The interface is in Brazilian Portuguese.
