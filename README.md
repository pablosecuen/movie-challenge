# Movie Search & Favorites

## 🚀 Local Setup

### Prerequisites

- **Node.js 20+** installed (required for NestJS 11)
- PostgreSQL installed and running

### Setup Instructions

```bash
# 1. Clone repository
git clone <repository-url>
cd movie-challenge

# 2. Install dependencies
npm install

# 3. Setup PostgreSQL database
# Option A: Using psql
psql -U postgres -c "CREATE DATABASE movies_db;"

# Option B: Using createdb command
createdb movies_db

# Verify database exists
psql -l | grep movies_db

# 4. Start development servers
npm run dev  # Starts backend + frontend in parallel

# Frontend: http://localhost:3000
# Backend:  http://localhost:3001
```

**Notes**:

- The backend `.env` file is already configured with `OMDB_API_KEY=e5dee788`
- Database credentials in `backend/.env` use default PostgreSQL settings (user: postgres, password: postgres)
- Adjust `backend/.env` if your PostgreSQL setup uses different credentials

---

## ✨ Features

### 🎨 Frontend

- **Server-Side Rendering (SSR)**: Initial server rendering with Next.js App Router for SEO and performance
- **Optimistic Updates**: Instant UI updates before backend confirmation (React Query)
- **Client-Side Navigation**: Fast transitions without page reloads
- **Responsive Design**: Adaptive breakpoints with CSS custom properties
- **Debugging Console**: `/debugging` page with live Sentry logs (frontend + backend)
- **Error Boundaries**: Error capture with fallback UI and Sentry reporting
- **Custom Hooks**: 8 reusable hooks (debounce, localStorage, mediaQuery, etc.)
- **Type Safety**: TypeScript strict mode throughout the application

### 🔧 Backend

- **RESTful API**: Endpoints for movie search and favorites management
- **Database Persistence**: Favorites stored in PostgreSQL with Sequelize ORM
- **External API Integration**: Movie search via OMDb API
- **Structured Logging**: Structured logs with Pino + Sentry integration
- **Validation & DTOs**: Request validation with class-validator
- **Health Checks**: Health endpoints for monitoring

### 🧪 Testing

- **54 tests** passing (Frontend: 35 | Backend: 16 | Integration: 3)
- **Frontend**: Tests for hooks, server actions, components, and operators
- **Backend**: Tests for services, controllers, and modules
- **Coverage**: Negative paths, errors, edge cases, and Sentry capture

---

## 🏗️ Architecture

### Frontend - 5 Layers

```
┌─────────────────────────────────────────────┐
│ 1. COMPONENTS (Presentation)                │
│    - Pure UI without business logic         │
│    - Typed props, delegated events          │
└─────────────────────────────────────────────┘
              ↓ uses
┌─────────────────────────────────────────────┐
│ 2. OPERATORS (Business Logic)               │
│    - React Query mutations/queries          │
│    - Optimistic updates + cache invalidation│
│    - Navigation and side effects            │
└─────────────────────────────────────────────┘
              ↓ invokes
┌─────────────────────────────────────────────┐
│ 3. ABSTRACTORS (Data Transformation)        │
│    - Normalization API → internal types     │
│    - Type safety at boundaries              │
└─────────────────────────────────────────────┘
              ↓ uses
┌─────────────────────────────────────────────┐
│ 4. SERVICES (HTTP Client)                   │
│    - Axios configured with interceptors     │
│    - Headers, timeouts, Sentry integration  │
└─────────────────────────────────────────────┘
              ↓ calls
┌─────────────────────────────────────────────┐
│ 5. BACKEND API                               │
└─────────────────────────────────────────────┘
```

**Frontend Layers:**

1. **Components** (`/src/components`, `/src/app`) - Presentational UI, event delegation
2. **Operators** (`/src/operators`) - React Query, optimistic updates, navigation, cache
3. **Abstractors** (`/src/abstractors`) - API ↔ internal types transformation and garage data filtering
4. **Services** (`/src/services`) - HTTP client (Axios + interceptors)
5. **Hooks** (`/src/hooks`) - Reusable utilities (debounce, localStorage, etc.)

### Backend - NestJS Modules

```
┌─────────────────────────────────────────────┐
│ CONTROLLERS (HTTP Routes)                   │
│    - DTO validation                         │
│    - Delegation to services                 │
└─────────────────────────────────────────────┘
              ↓ calls
┌─────────────────────────────────────────────┐
│ SERVICES (Business Logic)                   │
│    - Repository orchestration               │
│    - External API integration               │
└─────────────────────────────────────────────┘
              ↓ uses
┌─────────────────────────────────────────────┐
│ REPOSITORIES (Data Access)                  │
│    - CRUD with Sequelize ORM                │
│    - Optimized queries with indexes         │
└─────────────────────────────────────────────┘
              ↓ persists
┌─────────────────────────────────────────────┐
│ DATABASE (PostgreSQL)                        │
└─────────────────────────────────────────────┘
```

**Backend Modules:**

1. **Movies** - Movie search (OMDb API) + DB cache
2. **Favorites** - CRUD for favorites persisted in PostgreSQL
3. **Database** - Sequelize configuration + migrations
4. **Health** - Health checks and monitoring
5. **Sentry** - Error tracking and performance monitoring

---

## 🧪 Testing

```bash
# Frontend
cd frontend && npm test

# Backend
cd backend && npm test
# All tests
npm test
```

---

## 🔧 Troubleshooting

### Backend fails to start with Node.js version error

**Error:** `UnknownDependenciesException` or `Unsupported engine` warnings

**Solution:** Upgrade to Node.js 20+

```bash
# Using nvm (recommended)
nvm install 20
nvm use 20

# Verify version
node --version  # Should show v20.x.x or higher
```

### Database connection error

**Error:** `ECONNREFUSED` or `password authentication failed`

**Solution:**

1. Verify PostgreSQL is running: `pg_isready`
2. Check credentials in `backend/.env` match your PostgreSQL setup
3. Ensure database exists: `psql -l | grep movies_db`

### Port already in use

**Error:** `EADDRINUSE: address already in use :::3000` or `:::3001`

**Solution:**

````bash
# Find and kill process using the port
lsof -ti:3000 | xargs kill -9  # Frontend
lsof -ti:3001 | xargs kill -9  # Backend
``` test
````

**Coverage:** Server actions, hooks, operators, services, controllers, edge cases, and error handling.

---

## 📦 Stack

**Frontend:** Next.js 15, React 18, React Query, Axios, Sentry, TypeScript  
**Backend:** NestJS, Sequelize, PostgreSQL, Pino, class-validator, Sentry

---

## 🐛 Debugging

Visit **`http://localhost:3000/debugging`** to see real-time Sentry logs (frontend + backend) in a console-style terminal.
