# RelieF Medical Appointments Application

## Overview

RelieF is a web-based medical appointments and support application with a focus on confidential healthcare scheduling. The application features a dark-themed, neon-accented interface inspired by modern design systems, emphasizing accessibility and user trust. Currently in early development, the app displays a static HTML interface embedded in a React wrapper, with plans for full React implementation and backend integration.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework:** React 18 with TypeScript
- **Routing:** Wouter (lightweight client-side routing)
- **Build Tool:** Vite for fast development and optimized production builds
- **State Management:** TanStack React Query (v5) for server state and data fetching
- **UI Components:** Radix UI primitives with custom shadcn/ui components
- **Styling:** Tailwind CSS with custom design tokens and utility classes

**Design System:**
- **Base Theme:** Apple HIG-inspired content-focused clarity combined with Pinterest/Instagram visual discovery patterns
- **Typography:** Inter font family via Google Fonts CDN
- **Color Scheme:** Dark gradient backgrounds (#000814 to #020617) with neon accent colors (cyan #00E5FF, pink #FF4DA6, green #39FF14)
- **Component Library:** New York style shadcn/ui components with custom theming
- **Responsive Strategy:** Mobile-first approach with breakpoints at 768px (tablets) and 1024px (desktop)

**Current Implementation:**
The application currently uses an iframe to embed a static HTML page (`index-relief.html`) as a temporary solution. The architecture is prepared for full React implementation with proper component hierarchy and routing.

**Component Organization:**
- Components aliased to `@/components` for clean imports
- UI components follow Radix UI composition pattern
- Custom hooks stored in `@/hooks` directory
- Shared utilities in `@/lib` directory

### Backend Architecture

**Server Framework:**
- **Runtime:** Node.js with Express.js
- **Language:** TypeScript with ES modules
- **Development:** tsx for TypeScript execution in development
- **Production:** esbuild for bundling server code

**API Design:**
- RESTful API pattern with `/api` prefix for all endpoints
- Routes registered via centralized `registerRoutes` function
- Request/response logging middleware for debugging
- JSON body parsing with raw body preservation for webhooks

**Storage Layer:**
- **Current:** In-memory storage using Map-based implementation (`MemStorage`)
- **Design Pattern:** Storage interface (`IStorage`) for easy swapping between implementations
- **Purpose:** Allows development without database dependency, easily replaceable with persistent storage

**Data Access Pattern:**
- Repository pattern with async/await interface
- Type-safe operations using TypeScript
- Prepared for database integration via Drizzle ORM

### Database Architecture

**ORM and Schema:**
- **ORM:** Drizzle ORM with PostgreSQL dialect
- **Database:** Configured for PostgreSQL (via Neon serverless driver)
- **Schema Location:** `shared/schema.ts` for isomorphic access
- **Migrations:** Managed by Drizzle Kit in `./migrations` directory

**Current Schema:**
```typescript
users table:
  - id: UUID (auto-generated primary key)
  - username: text (unique, not null)
  - password: text (not null)
```

**Schema Validation:**
- Zod schemas generated from Drizzle schemas via `drizzle-zod`
- Type-safe insert/select operations
- Shared between client and server for consistent validation

**Database Strategy:**
The application is architected to use Drizzle ORM but currently operates with in-memory storage. Database URL is expected via `DATABASE_URL` environment variable. The schema and ORM configuration are production-ready, allowing easy transition from development to production.

### External Dependencies

**UI Component Libraries:**
- Radix UI primitives (accordion, dialog, dropdown, popover, tooltip, etc.)
- Embla Carousel for carousel functionality
- cmdk for command palette/search
- react-day-picker for calendar/date selection
- Lucide React for icons
- Vaul for drawer components

**Styling and Design:**
- Tailwind CSS for utility-first styling
- class-variance-authority (cva) for component variants
- tailwind-merge and clsx for conditional class merging

**Database and Data:**
- @neondatabase/serverless for PostgreSQL connection
- Drizzle ORM for type-safe database queries
- Zod for runtime schema validation
- date-fns for date manipulation

**Development Tools:**
- Vite with React plugin
- @replit/vite-plugin-runtime-error-modal for error overlay
- @replit/vite-plugin-cartographer and dev-banner (Replit-specific development tools)
- tsx for TypeScript execution
- esbuild for production bundling

**Form Handling:**
- React Hook Form for form state management
- @hookform/resolvers for validation integration

**Session Management:**
- express-session configured but not yet implemented
- connect-pg-simple for PostgreSQL session storage (configured but not active)

**API Considerations:**
The application structure suggests future integration with external APIs or services, though none are currently implemented. The modular architecture supports easy addition of third-party service integrations.