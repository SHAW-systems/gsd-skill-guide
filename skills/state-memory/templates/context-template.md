# CONTEXT.md Template

```markdown
# [Project Name] Context

## Technology Stack

### Frontend
- **Framework**: [e.g., Next.js 14 App Router]
- **Language**: [e.g., TypeScript 5.x]
- **Styling**: [e.g., Tailwind CSS 3.x + shadcn/ui]
- **State Management**: [e.g., Zustand / React Context / Redux]
- **Forms**: [e.g., React Hook Form + Zod]

### Backend
- **Runtime**: [e.g., Node.js via Next.js API routes]
- **API Style**: [e.g., REST / tRPC / GraphQL]
- **Database**: [e.g., PostgreSQL via Prisma]
- **Auth**: [e.g., JWT with jose / NextAuth / Clerk]

### Infrastructure
- **Hosting**: [e.g., Vercel / AWS / Railway]
- **Database Host**: [e.g., Neon / Supabase / PlanetScale]
- **File Storage**: [e.g., Vercel Blob / S3 / Cloudinary]
- **Email**: [e.g., Resend / SendGrid]

## Code Preferences

### Style
- [e.g., Named exports over default exports]
- [e.g., async/await over .then() chains]
- [e.g., Early returns over nested conditionals]
- [e.g., Functional components only]

### Naming
- **Components**: [e.g., PascalCase]
- **Files**: [e.g., kebab-case]
- **Variables**: [e.g., camelCase]
- **Constants**: [e.g., UPPER_SNAKE_CASE]
- **Types/Interfaces**: [e.g., PascalCase with I prefix for interfaces]

### Organization
- [e.g., Colocate tests with source files]
- [e.g., Group by feature, not by type]
- [e.g., Barrel exports from feature directories]

## UI/UX Preferences

### Design
- [e.g., Clean, minimal aesthetic]
- [e.g., Dark mode required]
- [e.g., Mobile-first responsive]
- [e.g., Following [design system/Figma link]]

### Interactions
- [e.g., Show loading states for async operations]
- [e.g., Optimistic updates where safe]
- [e.g., Toast notifications for actions]

### Accessibility
- [e.g., WCAG 2.1 AA compliance]
- [e.g., Keyboard navigation for all interactive elements]
- [e.g., Screen reader support]

## Constraints

### Performance
- [e.g., Initial load < 3 seconds]
- [e.g., API responses < 500ms]
- [e.g., Core Web Vitals in green]

### Security
- [e.g., No credentials in client code]
- [e.g., HTTPS only]
- [e.g., Input validation on all endpoints]

### Budget
- [e.g., Free tier services preferred]
- [e.g., Max $50/month infrastructure]

## Anti-Goals (Explicitly DO NOT)

- [e.g., Don't use class components]
- [e.g., Don't add Redux]
- [e.g., Don't use CSS-in-JS]
- [e.g., Don't store sessions server-side]
- [e.g., Don't support IE11]
```

## Usage Examples

### Minimal Context

```markdown
# My App Context

## Technology Stack

### Frontend
- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS
- **State**: React useState/useContext

### Backend
- **API**: Next.js API routes
- **Database**: SQLite via Prisma (dev), PostgreSQL (prod)
- **Auth**: JWT with jose

## Code Preferences

### Style
- Named exports
- async/await
- Early returns

## Anti-Goals

- No class components
- No Redux
- No CSS-in-JS
```

### Comprehensive Context

```markdown
# Enterprise Dashboard Context

## Technology Stack

### Frontend
- **Framework**: Next.js 14.1 (App Router)
- **Language**: TypeScript 5.3 (strict mode)
- **Styling**: Tailwind CSS 3.4 + shadcn/ui
- **State**: Zustand for global, TanStack Query for server state
- **Forms**: React Hook Form 7.x + Zod validation
- **Charts**: Recharts

### Backend
- **Runtime**: Next.js API routes (Edge where possible)
- **API Style**: REST with OpenAPI spec
- **Database**: PostgreSQL 15 via Prisma 5.x
- **Auth**: Clerk (SSO requirement)
- **Background Jobs**: Inngest

### Infrastructure
- **Hosting**: Vercel Pro
- **Database**: Neon (serverless PostgreSQL)
- **File Storage**: Vercel Blob
- **Email**: Resend
- **Monitoring**: Sentry + Vercel Analytics

## Code Preferences

### Style
- Named exports (except pages)
- async/await, never .then()
- Early returns, max 2 levels of nesting
- Functional components only
- Custom hooks for shared logic
- Server components by default, client only when needed

### Naming
- **Components**: PascalCase (UserProfile.tsx)
- **Files**: kebab-case (user-profile.tsx)
- **Variables**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **Types**: PascalCase (User, UserProfile)
- **Interfaces**: PascalCase with Props suffix (UserProfileProps)

### Organization
```
src/
├── app/              # Next.js App Router pages
├── components/
│   ├── ui/           # shadcn/ui components
│   └── [feature]/    # Feature-specific components
├── lib/              # Utilities, constants
├── hooks/            # Custom React hooks
├── stores/           # Zustand stores
├── types/            # TypeScript types
└── server/           # Server-only code
    ├── db/           # Prisma client, queries
    └── actions/      # Server actions
```

## UI/UX Preferences

### Design
- Clean enterprise aesthetic
- Light and dark mode (system preference)
- Desktop-first (internal tool)
- Dense information display
- Following brand guidelines doc

### Interactions
- Loading skeletons for async content
- Optimistic updates for mutations
- Toast notifications via sonner
- Confirm dialogs for destructive actions
- Keyboard shortcuts for power users

### Accessibility
- WCAG 2.1 AA compliance required
- Keyboard navigation for all features
- Screen reader labels on all controls
- Color contrast 4.5:1 minimum

## Constraints

### Performance
- LCP < 2.5s
- FID < 100ms
- CLS < 0.1
- API responses < 200ms (p95)

### Security
- SOC 2 compliance required
- No PII in client-side logs
- All data encrypted at rest
- Audit logging for sensitive actions

### Budget
- Vercel Pro: $20/user/month
- Neon: $69/month (Pro)
- Clerk: $25/month (Pro)
- Total max: ~$200/month

## Anti-Goals

- No Redux (Zustand is sufficient)
- No CSS-in-JS (Tailwind only)
- No client-side data fetching without TanStack Query
- No console.log in production (use proper logging)
- No any types (strict TypeScript)
- No barrel exports from node_modules
- No IE11 or Safari < 14 support
```

## When to Update CONTEXT.md

| Event | Action |
|-------|--------|
| Technology decision | Add to Technology Stack |
| User states preference | Add to Code/UI Preferences |
| Constraint identified | Add to Constraints |
| "Don't do X" stated | Add to Anti-Goals |
| Version upgrade | Update version numbers |
