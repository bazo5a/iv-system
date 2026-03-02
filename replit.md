# IV Room System (IV Safe)

## Overview

IV Safe is a sterile compounding management system designed for hospital IV rooms. It streamlines IV preparation workflows, ensures patient safety, and maintains accurate compliance records following USP 797 standards. The system supports three main workflow areas: Antibiotics, IV Fluids, and TPN/Parenteral Nutrition.

Key features include:
- **Two-tier registration** — facilities register first (get facility number), then practitioners register under a facility (get employee number), pending manager approval
- **Employee authentication** with role-based access (Manager, Practitioner) and unique employee numbers (E-XXXXXX)
- **Super Admin / Project Manager** — separate admin accounts with username+PIN login, system-wide dashboard showing all facilities, user counts, and preparation statistics
- **Login flexibility** — sign in using either facility number (F-XXXXXX) or employee number (E-XXXXXX) with PIN
- **Change PIN** — users can change their PIN from within the app (practitioner sidebar, manager header, super-admin header)
- **Forgot PIN** — informational screens on login pages directing users to their manager or admin for PIN recovery
- **Email notifications** — optional email during registration; sends credentials via SendGrid if configured
- **IV preparation workflow** — drug selection, concentration calculation, diluent compatibility, volume computation, and label generation with QR codes
- **TPN label printing** — approved TPN preparations can generate printable labels with QR codes showing composition details
- **TPN Nutrition Summary** — caloric distribution bar (protein/dextrose/lipid %), per-kg values, GIR, NPC:N ratio in live calculations
- **TPN Route of Administration** — Central/Peripheral line selection in Step 2 with osmolarity-linked warnings and review display
- **TPN Osmolarity Guidance** — color-coded osmolarity with central/peripheral line recommendations (>900 central, 600-900 caution)
- **TPN CaPhos Compatibility** — real-time calcium-phosphate product calculation with precipitation risk alerts (>45 danger, >35 warning)
- **TPN Electrolyte Compatibility** — warnings for K without Mg, Ca+Bicarbonate precipitation risk
- **TPN Templates** — save/load common TPN configurations from localStorage for quick preparation
- **Antibiotics patient weight** — optional weight field with mg/kg dose calculation, max dose per kg safety alerts, automatic infusion rate (mL/hr), storage instructions display
- **Preparation history** — CompletedSection and RejectedSection reusable components (`client/src/components/preparation-history.tsx`) with time filters (All, Today, This Week, This Month, This Year), expand/collapse, and label reprint on all tabs (Entry, Preparer, Check) across Antibiotics, TPN, and IV Fluids
- **Rejection notifications** — when a preparation is rejected during verification, the preparing pharmacist receives an in-app notification with reason
- **Notification bell** — sidebar notification bell with unread count badge, expandable notification panel, mark-read/mark-all-read
- **Hood cleaning confirmation** — mandatory hood cleaning confirmation dialog with checkbox before every antibiotic preparation in the Preparer tab
- **Visual inspection** — visual inspection reminder shown in the Preparer tab (moved from Entry tab) before preparing each batch
- **Temperature monitoring** — daily temperature logging for fridges, clean rooms, ante rooms with USP 797 range validation (normal/warning/critical); Clean Room and Ante Room locations capture differential pressure (Pa) and relative humidity (%) with humidity warnings (>55% warning, >60% critical, <30% warning, <20% critical)
- **Manager temperature view** — read-only temperature log tab in the manager dashboard showing all facility readings
- **Cleaning logs (USP 797)** — cleaning documentation for ISO 5/7/8 areas with cleaning type, status tracking, frequency guidance; read-only view in manager dashboard; dropdown options (areas & types) are dynamic and managed by super admin; seeded with USP 797 defaults (ISO 5 PEC/Hood, ISO 7 Buffer Room, ISO 8 Ante Room + Daily/Monthly/Sporicidal/Batch cleaning types)
- **Statistics dashboard** — facility-level stats tab in manager dashboard showing prep counts (today/week/month/total), approval/rejection/pending counts, rejection rate, preparations by type (antibiotic/TPN/IV fluid), top 10 drugs/products bar chart, 14-day daily activity trend chart, employee productivity table, and most-rejected-orders leaderboard
- **Super admin advanced stats** — system-wide statistics tab with per-facility breakdown, global top drugs, and preparation type distribution
- **Admin activity log** — tracks all super admin modifications (drug CRUD, IV fluid changes, TPN components, electrolytes, solution presets, system config, cleaning options, admin account management) with timestamp, admin name/username, category, and action description; visible to all super admins via "Activity Log" tab; filterable by category
- **Admin account management** — only existing super admins can create new admin accounts (removed public registration); managed via "Admin Accounts" tab in super admin dashboard
- **Super admin system config** — dynamic configuration editor for TPN ranges, electrolyte ranges, and system text (grouped by category)
- **Dual verification** — preparations created by practitioners can be checked by any practitioner (with self-check warnings)
- **Audit logging** — all system activities are tracked for regulatory compliance; audit log shows patient ID (MRN) in details, expandable detail rows, action mappings for all 3-step workflow actions (Enter/Prepare/Approve/Reject for IV/TPN/IV Fluid)
- **Printable IV labels** with QR codes, BUD (Beyond Use Date), and preparation details
- **Hood cleaning timer** on the dashboard for USP 797 compliance

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight client-side router)
- **State Management**: TanStack React Query for server state; React Context for auth state
- **UI Components**: shadcn/ui (New York style) built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming (medical teal/cyan color palette)
- **Forms**: React Hook Form with Zod validation via @hookform/resolvers
- **Build Tool**: Vite with HMR in development
- **Key Libraries**: qrcode.react (QR code generation for labels), date-fns (BUD formatting)

### Backend
- **Runtime**: Node.js with Express 5
- **Language**: TypeScript, executed via tsx
- **Session Management**: express-session with MemoryStore (in-memory, not persistent across restarts)
- **API Pattern**: REST API under `/api/` prefix. Route contracts defined in `shared/routes.ts` with Zod schemas for input validation and response typing
- **Auth**: Session-based with PIN authentication. Roles: manager, practitioner. Login accepts facility number (F-xxx) or employee number (E-xxx). Middleware (`requireAuth`, `requireManager`) protects API routes

### Shared Code (`shared/`)
- **Schema** (`shared/schema.ts`): Drizzle ORM table definitions for `users`, `preparations`, and `audit_logs`. Insert schemas generated via `drizzle-zod`
- **Routes** (`shared/routes.ts`): API contract definitions with Zod schemas shared between client and server for type safety

### Data Storage
- **Database**: PostgreSQL via Drizzle ORM
- **Connection**: `node-postgres` (pg) Pool, configured via `DATABASE_URL` environment variable
- **Schema Management**: `drizzle-kit push` for schema migrations (no migration files needed in dev)
- **Storage Layer**: `server/storage.ts` implements `IStorage` interface with `DatabaseStorage` class — all DB operations go through this abstraction

### Database Tables
1. **facilities** — id, name, facilityNumber (unique, F-XXXXXX), pin, createdAt
2. **users** — id, name, email (optional), employeeNumber (unique, E-XXXXXX), pin, role (manager/practitioner), facilityId, status (pending/active/rejected), createdAt
3. **preparations** — id, facilityId, patientId, patientName, drugName, concentration (dose amount), dosageUnit (mg/g), vialSize, reconstitutionFluid (auto-set from drug data, e.g. "Sterile Water for Injection"), diluentType (IV bag diluent — NS, D5W, etc.), diluentVolume (reconstitution volume in mL — NOT a separate bag volume), totalVolume (volume to withdraw), finalConcentration, ivBagVolume (selected bag size in mL), infusionDuration (infusion time in minutes), finalBagConcentration (calculated mg/mL in bag), bud, status (pending/approved/rejected), rejectionReason, preparedById, preparedByName, checkedById, checkedByName, selfChecked, createdAt
4. **audit_logs** — id, timestamp, facilityId, userId, userName, action, details (JSONB)
5. **admins** — id, username (unique), name, pin, createdAt — Super Admin / Project Manager accounts with separate auth flow
6. **iv_fluids** — id, name, category, osmolarity, sodiumContent, chlorideContent, potassiumContent, calciumContent, lactateContent, glucoseContent, caloriesPerLiter, ph, tonicity, commonIndications (text[]), contraindications (text[]), availableVolumes (text[]), budHours, maxInfusionRate, storageConditions, notes, reference — 17 fluids seeded from accredited pharmacy references (Trissel's 18th Ed, ACLS, ASPEN 2023, WHO 2023)
7. **iv_fluid_preparations** — id, facilityId, patientId, patientName, fluidName, volume, infusionRate, infusionDuration, additiveName, additiveAmount, additiveUnit, finalOsmolarity, routeOfAdmin, bud, status (pending/approved/rejected), rejectionReason, preparedById, preparedByName, checkedById, checkedByName, selfChecked, createdAt
8. **electrolyte_drugs** — id, name, stockConcentration, stockLabel, defaultUnit, unitOptions (JSONB array of {value, label, conversionFactor}), reference, createdAt — 7 electrolyte drugs seeded (KCl, MgSO4, NaPhos, KPhos, CaGluconate, CaCl, NaHCO3)
9. **solution_presets** — id, name, concentrations (text[]), unit, category, createdAt — 8 solution presets seeded for alligation calculations (Dextrose, NaCl, KCl, etc.)

### Build & Deployment
- **Development**: `npm run dev` — runs tsx with Vite middleware for HMR
- **Production Build**: `npm run build` — Vite builds frontend to `dist/public`, esbuild bundles server to `dist/index.cjs`
- **Production Start**: `npm start` — runs the bundled server which serves static files
- **Database Push**: `npm run db:push` — pushes schema to PostgreSQL

### Project Structure
```
client/               # Frontend React app
  src/
    components/       # UI components and layout
      ui/             # shadcn/ui component library
    hooks/            # Custom hooks (auth, preparations, toast)
    lib/              # Utilities (queryClient, cn helper)
    pages/            # Route pages (login, dashboard, antibiotics, verification, audit)
server/               # Backend Express server
  index.ts            # Server entry point
  routes.ts           # API route handlers
  storage.ts          # Database access layer (IStorage interface)
  db.ts               # Database connection setup
  vite.ts             # Vite dev server integration
  static.ts           # Production static file serving
shared/               # Shared between client and server
  schema.ts           # Drizzle table definitions
  routes.ts           # API contracts with Zod schemas
```

## External Dependencies

### Required Services
- **PostgreSQL Database**: Required. Connection via `DATABASE_URL` environment variable. Used for all persistent data (users, preparations, audit logs)

### Environment Variables
- `DATABASE_URL` — PostgreSQL connection string (required)
- `SESSION_SECRET` — Express session secret (defaults to "iv-room-secret" if not set)
- `SENDGRID_API_KEY` — SendGrid API key for sending registration emails (optional)
- `SENDGRID_FROM_EMAIL` — Sender email address for SendGrid (optional, defaults to noreply@ivsafe.app)

### Key NPM Packages
- **drizzle-orm** + **drizzle-kit** — ORM and schema management for PostgreSQL
- **express** v5 — HTTP server framework
- **express-session** + **memorystore** — Session management
- **@tanstack/react-query** — Server state management on client
- **react-hook-form** + **zod** — Form handling and validation
- **qrcode.react** — QR code generation for IV preparation labels
- **date-fns** — Date formatting (BUD calculations)
- **wouter** — Client-side routing
- **shadcn/ui** (Radix UI + Tailwind) — Component library

### Replit-Specific
- `@replit/vite-plugin-runtime-error-modal` — Runtime error overlay
- `@replit/vite-plugin-cartographer` — Development tooling (dev only)
- `@replit/vite-plugin-dev-banner` — Dev banner (dev only)