# Memap

Memap is a private travel memory application that helps you save and relive your journeys. Plot routes on an interactive map, attach photos to your trips, and revisit your memories without the distractions of social media.

## Features

- **Interactive Map Routes**: Draw precise routes with map-powered interactions
- **Photo-First Memories**: Attach photos to points along your route
- **Private & Focused**: No public profiles, no feeds—just your personal travel memories
- **Trip Management**: Create trips with dates, descriptions, and multiple waypoints
- **Image Processing**: Automatic image processing and optimization

## Tech Stack

### Backend

- **Framework**: [Hono](https://hono.dev/) - Fast web framework
- **Database**: PostgreSQL with [Drizzle ORM](https://orm.drizzle.team/)
- **Authentication**: [Better Auth](https://www.better-auth.com/)
- **Storage**: S3 Compatible for image storage (Cloudflare R2)
- **Queue**: BullMQ with Redis for background jobs
- **Image Processing**: Sharp for image optimization

### Frontend

- **Framework**: React 19 with TypeScript
- **Routing**: [TanStack Router](https://tanstack.com/router)
- **State Management**: TanStack Query, Zustand
- **Maps**: Mapbox GL
- **UI**: Tailwind CSS + Shadcn UI components
- **Forms**: TanStack Form
- **Build Tool**: Vite

## Short Project Structure

```
memap/
├── backend/          # Backend API server
│   ├── src/
│   │   ├── controllers/  # Request handlers
│   │   ├── db/           # Database schemas and connection
│   │   ├── lib/          # Shared utilities (auth, S3, queue)
│   │   ├── middleware/   # Hono middleware
│   │   ├── routes/       # API route definitions
│   │   └── workers/      # Background job workers
│   └── drizzle/      # Database migrations
│
└── front/            # Frontend React application
    ├── src/
    │   ├── api/          # API client hooks
    │   ├── components/   # React components
    │   ├── routes/       # TanStack Router routes
    │   └── state/        # Global state management
    └── dist/         # Production build output
```

## Getting Started

### Prerequisites

- Node.js (v22 or higher)
- PostgreSQL 18
- Redis 8
- S3 Comatible bucket (for image storage)
- Docker & Docker Compose (optional, for local database/Redis)

### Quick Start

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd memap
   ```

2. **Configure .env files** (Both frontend and backend)

3. **Start infrastructure services** (PostgreSQL & Redis)

   ```bash
   cd backend
   docker compose up -d
   ```

4. **Run database migrations**

   ```bash
   cd backend
   npx drizzle-kit migrate
   ```

5. **Set up the backend**

   ```bash
   cd backend
   npm install
   npm run dev
   ```

6. **Set up the frontend**

   ```bash
   cd front
   npm install
   npm run dev
   ```

7. **Start the image processing worker** (in a separate terminal)
   ```bash
   cd backend
   npm run worker:dev
   ```

The application will be available at:

- Frontend: http://localhost:3000
- Backend API: http://localhost:4000

## Environment Variables

### Backend

See `backend/README.md` for detailed environment variable configuration.

### Frontend

See `front/README.md` for frontend-specific configuration.

## Development

- Backend development: See `backend/README.md`
- Frontend development: See `front/README.md`
