# Royal Wishes

## Overview

Royal Wishes is a full-stack web application with an elegant, luxury-themed design featuring gold and dark color schemes. The project follows a modern monorepo structure with a React frontend, Express backend, and PostgreSQL database. It appears to be a wishes or greetings platform with a sophisticated royal aesthetic.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript
- **Build Tool**: Vite for fast development and optimized production builds
- **Styling**: Tailwind CSS with custom gold/royal theme colors and CSS variables
- **UI Components**: shadcn/ui component library (new-york style) with Radix UI primitives
- **State Management**: TanStack React Query for server state management
- **Forms**: React Hook Form with Zod resolvers for validation
- **Path Aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`

### Backend Architecture
- **Framework**: Express.js running on Node.js
- **Language**: TypeScript with tsx for direct execution
- **Session Management**: connect-pg-simple for PostgreSQL-backed sessions
- **API Pattern**: REST API architecture

### Database Layer
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM with drizzle-zod for schema validation
- **Schema Location**: `shared/schema.ts` (shared between frontend and backend)
- **Migrations**: Generated to `./migrations` directory using `drizzle-kit push`

### Project Structure
```
├── client/           # React frontend application
│   └── src/          # Frontend source code
├── server/           # Express backend server
├── shared/           # Shared code (schema, types)
├── migrations/       # Database migrations
├── dist/             # Production build output
└── attached_assets/  # Static assets
```

### Build & Development
- **Development**: `npm run dev` runs tsx with NODE_ENV=development
- **Production Build**: Custom build script at `script/build.ts`
- **Type Checking**: `npm run check` for TypeScript validation
- **Database Updates**: `npm run db:push` syncs schema to database

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via `DATABASE_URL` environment variable

### Key NPM Packages
- **UI**: Radix UI component primitives, shadcn/ui, embla-carousel-react
- **Styling**: Tailwind CSS, class-variance-authority, clsx
- **Data Fetching**: TanStack React Query
- **Forms**: react-hook-form, @hookform/resolvers, zod
- **Database**: drizzle-orm, drizzle-kit, connect-pg-simple
- **Date Handling**: date-fns

### Fonts (External)
- Google Fonts: Cinzel, Playfair Display, Lora (loaded via CDN)

### Replit Integrations
- @replit/vite-plugin-runtime-error-modal
- @replit/vite-plugin-cartographer (development only)
- @replit/vite-plugin-dev-banner (development only)

### Deployment
- Vercel configuration present for static hosting with SPA routing