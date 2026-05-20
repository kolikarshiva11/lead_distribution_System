# Lead Distribution System

A real-time lead generation and distribution platform with fair allocation, built with Next.js, PostgreSQL, and Prisma.

## Features

- **Mandatory Assignment Rules**: Specific providers always receive certain service leads
- **Fair Allocation**: Round-robin distribution for remaining provider slots
- **Monthly Quota**: Providers limited to 10 leads per month
- **Duplicate Prevention**: Database-level constraint on phone + service
- **Real-Time Updates**: Dashboard updates automatically via Server-Sent Events
- **Webhook Idempotency**: Duplicate webhook calls don't cause issues
- **Concurrency Safe**: Handles simultaneous lead creation correctly

## Prerequisites

- Node.js 18+ 
- PostgreSQL database
- npm or yarn

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Database

Create a `.env` file in the root directory:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/lead_db?schema=public"
```

Replace `username`, `password`, and `lead_db` with your PostgreSQL credentials.

### 3. Set Up Database

Run Prisma migrations to create the database schema:

```bash
npx prisma migrate dev --name init
```

### 4. Seed the Database

Run the seed script to create services and providers:

```bash
npm run seed
```

This will create:
- 3 Services (Service 1, Service 2, Service 3)
- 8 Providers (Provider 1-8, each with monthly quota of 10)
- Mandatory assignment rules
- Allocation states for fair distribution

### 5. Start Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to access the application.

## Application Routes

- `/` - Home page with navigation
- `/request-service` - Public customer form to submit service enquiries
- `/dashboard` - Provider dashboard with real-time updates
- `/test-tools` - Testing panel for webhook idempotency and concurrency

## Business Rules

### Mandatory Assignments
- Service 1 → Provider 1 (mandatory)
- Service 2 → Provider 5 (mandatory)
- Service 3 → Provider 1 AND Provider 4 (mandatory)

### Fair Allocation Pools
- Service 1 pool: Providers 2, 3, 4
- Service 2 pool: Providers 6, 7, 8
- Service 3 pool: Providers 2, 3, 5, 6, 7, 8

Each lead is assigned to exactly 3 providers total.

### Duplicate Prevention
Same phone number cannot create another lead for the SAME service. This is enforced at the database level.

## Testing

### Test Real-Time Updates
1. Open `/dashboard` in one tab
2. Open `/request-service` in another tab
3. Submit a new lead
4. Dashboard should update automatically within a few seconds

### Test Webhook Idempotency
1. Navigate to `/test-tools`
2. Click "Call Webhook 5 Times (Same ID)"
3. Only the first call should reset quotas; subsequent calls should be idempotent

### Test Concurrency
1. Navigate to `/test-tools`
2. Click "Generate 10 Leads Instantly"
3. All leads should be distributed fairly without conflicts

## API Endpoints

- `POST /api/leads` - Create a new lead (triggers automatic distribution)
- `GET /api/leads` - Get all leads
- `GET /api/providers` - Get all providers with their assignments
- `GET /api/services` - Get all services
- `POST /api/webhook/quota-reset` - Reset provider quotas (webhook endpoint)
- `GET /api/events` - SSE endpoint for real-time updates

## Database Schema

- `Service` - Available services
- `Provider` - Service providers with quota tracking
- `Lead` - Customer enquiries
- `LeadAssignment` - Mapping of leads to providers
- `MandatoryAssignment` - Mandatory provider assignments per service
- `AllocationState` - State for fair round-robin allocation
- `WebhookEvent` - Webhook event tracking for idempotency

## Tech Stack

- **Frontend**: Next.js 16 with App Router
- **Database**: PostgreSQL
- **ORM**: Prisma 5
- **Styling**: Tailwind CSS 4
- **Real-Time**: Server-Sent Events (SSE)
- **Language**: TypeScript

## Deployment

To deploy this application:

1. Set up a PostgreSQL database (e.g., on Supabase, Railway, or AWS RDS)
2. Update `DATABASE_URL` environment variable
3. Run `npx prisma migrate deploy`
4. Run `npm run seed` to populate initial data
5. Deploy the Next.js app (Vercel, Railway, or any Node.js host)
