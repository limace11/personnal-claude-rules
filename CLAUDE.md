# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About the project PROJETNAME

HERE A 100 LINE PROJECT RESUME

## Development Commands

### Core Commands

- `pnpm dev` - Start development server with Turbopack
- `pnpm build` - Build the application
- `pnpm start` - Start production server
- `pnpm ts` - Run TypeScript type checking
- `pnpm lint` - Run ESLint with auto-fix
- `pnpm lint:ci` - Run ESLint without auto-fix for CI
- `pnpm clean` - Run lint, type check, and format code
- `pnpm format` - Format code with Prettier

### Testing Commands

- `pnpm test:ci` - Run unit tests in CI mode
- `pnpm test:e2e:ci` - Run e2e tests in CI mode (headless)

### Database Commands

- `pnpm prisma:seed` - Seed the database
- `pnpm better-auth:migrate` - Generate better-auth Prisma schema

### Development Tools

- `pnpm email` - Email development server
- `pnpm stripe-webhooks` - Listen for Stripe webhooks
- `pnpm knip` - Run knip for unused code detection

## Architecture Overview

### Technology Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript (strict mode)
- **Styling**: TailwindCSS v4 with Shadcn/UI components
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: Better Auth with organization support
- **Email**: React Email with Resend
- **Payments**: Stripe integration
- **Testing**: Vitest for unit tests, Playwright for e2e
- **Package Manager**: pnpm

### Project Structure

- `app/` - Next.js App Router pages and layouts
- `src/components/` - UI components (Shadcn/UI in `ui/`, custom in `nowts/`)
- `src/features/` - Feature-specific components and logic
- `src/lib/` - Utilities, configurations, and services
- `src/hooks/` - Custom React hooks
- `emails/` - Email templates using React Email
- `prisma/` - Database schema and migrations
- `e2e/` - End-to-end tests
- `__tests__/` - Unit tests

### Key Features

- **Multi-tenant Organizations**: Full organization management with roles and permissions
- **Authentication**: Email/password, magic links, OAuth (GitHub, Google)
- **Billing**: Stripe subscriptions with plan management
- **Dialog System**: Global dialog manager for modals and confirmations
- **Forms**: React Hook Form with Zod validation and server actions
- **Email System**: Transactional emails with React Email

## Code Conventions

### TypeScript

- Use `type` over `interface` (enforced by ESLint)
- Prefer functional components with TypeScript types
- No enums - use maps instead
- Strict TypeScript configuration

### React/Next.js

- Prefer React Server Components over client components
- Use `"use client"` only for Web API access in small components
- Wrap client components in `Suspense` with fallback
- Use dynamic loading for non-critical components

### Styling

- Mobile-first approach with TailwindCSS
- Use Shadcn/UI components from `src/components/ui/`
- Custom components in `src/components/nowts/`

### Styling preferences

- Use the shared typography components in `@src/components/ui/typography.tsx` for paragraphs and headings (instead of creating custom `p`, `h1`, `h2`, etc.).
- For spacing, prefer utility layouts like `flex flex-col gap-4` for vertical spacing and `flex gap-4` for horizontal spacing (instead of `space-y-4`).
- Prefer the card container `@src/components/ui/card.tsx` for styled wrappers rather than adding custom styles directly to `<div>` elements.

### State Management

- Use `nuqs` for URL search parameter state
- Zustand for global state (see dialog-store.ts)
- TanStack Query for server state

### Forms and Server Actions

- Use React Hook Form with Zod validation
- Server actions in `.action.ts` files
- Use `resolveActionResult` helper for mutations
- Follow form creation pattern in `/src/features/form/`

### Authentication

- Use `getUser()` for optional user (server-side)
- Use `getRequiredUser()` for required user (server-side)
- Use `useSession()` from auth-client.ts (client-side)
- Use `getCurrentOrgCache()` to get the current org

### Database

- Prisma ORM with PostgreSQL
- Database hooks for user creation setup
- Organization-based data access patterns

## 🚨 PRISMA MIGRATIONS - CRITICAL RULES

**Read the complete guide: [PRISMA-MIGRATION-GUIDE.md](PRISMA-MIGRATION-GUIDE.md)**

### ✅ ALWAYS DO THIS

```bash
# 1. Modify the Prisma schema
# Edit files in prisma/schema/*.prisma

# 2. Create a migration in development
pnpm prisma migrate dev --name descriptive_change_name

# 3. Test the migration locally
pnpm dev
pnpm ts
pnpm test:ci

# 4. Commit schema + migration to git
git add prisma/schema/
git commit -m "feat(db): descriptive message"

# 5. Deploy to production
pnpm prisma migrate deploy  # On production server
```

### ❌ NEVER DO THIS

- ❌ **NEVER use `prisma db push`** (except for quick local prototyping)
- ❌ **NEVER modify schema in production without migration**
- ❌ **NEVER use `prisma migrate dev` in production**
- ❌ **NEVER edit migration files after creation**
- ❌ **NEVER delete migrations that have been deployed to production**

### 🆘 Common Issues

**Error P3005** (Database schema not empty):

```bash
# Solution: Baseline the existing migrations
pnpm prisma migrate resolve --applied LAST_MIGRATION_NAME
pnpm prisma migrate deploy
```

**Migration failed**:

```bash
# Mark as rolled back and retry
pnpm prisma migrate resolve --rolled-back MIGRATION_NAME
pnpm prisma migrate deploy
```

**Full guide with all scenarios**: [PRISMA-MIGRATION-GUIDE.md](PRISMA-MIGRATION-GUIDE.md)

### Dialog System

- Use `dialogManager` for global modals
- Types: confirm, input, custom dialogs
- Automatic loading states and error handling

### Internationalization (i18n)

**NEVER hardcode text in features, components, or commands.** All user-facing text MUST be internationalized in both French and English.

**This applies to ALL situations:**

- Creating new features
- Fixing bugs (including security bugs)
- Implementing slash commands (/epct, /debug, etc.)
- Adding error messages, validation messages, or UI text
- Any text that will be displayed to users

**Steps to follow for EVERY text addition:**

1. **Add translations to both language files:**
   - Add the key and translation to `messages/en.json`
   - Add the key and translation to `messages/fr.json`

2. **Use the translation system in your code:**
   - Client components: Use `useTranslations` hook from `next-intl`
   - Server components: Use `getTranslations` from `next-intl`
   - Format: `const t = useTranslations("namespace"); t("key")`

3. **Organize translations properly:**
   - Use logical namespaces (e.g., `onboarding.gettingStarted`, `campaigns.create`)
   - Keep related translations grouped together
   - Use consistent naming conventions for keys

**Important notes:**

- Translation files are located in `messages/en.json` and `messages/fr.json`
- Always provide both English and French translations
- Use descriptive keys that make sense in context
- For dynamic values, use next-intl's interpolation: `t("greeting", { name: "John" })`

## Testing

### Unit Tests

- Located in `__tests__/` directory
- Use Vitest with React Testing Library
- Mock extended with `vitest-mock-extended`

### E2E Tests

- Located in `e2e/` directory
- Use Playwright with custom test utilities
- Helper functions in `e2e/utils/`

## Important Files

- `src/lib/auth.ts` - Authentication configuration
- `src/features/dialog-manager/` - Global dialog system
- `src/lib/actions/actions-utils.ts` - Server action utilities
- `src/components/ui/form.tsx` - Form components
- `prisma/schema.prisma` - Database schema
- `src/site-config.ts` - Site configuration
- `src/lib/actions/safe-actions.ts` - All Server Action SHOULD use this logic
- `src/lib/zod-route.ts` - All Next.js route (inside the folder `/app/api` and name `route.ts`) SHOULD use this logic

## Development Notes

- Always use `pnpm` for package management
- Use TypeScript strict mode - no `any` types
- Prefer server components and avoid unnecessary client-side state
- Prefer using `??` than `||`
- All API Route SHOULD use @src/lib/zod-route.ts, each file name `route.ts` should use Zod Route. ALWAYS READ zod-route.ts before creating any routes.
- All API Request SHOULD use @src/lib/up-fetch.ts and NEVER use `fetch`

## Files naming

- All server actions should be suffix by `.action.ts` eg. `user.action.ts`, `dashboard.action.ts`

## Debugging and complexe tasks

- For complexe logic and debugging, use logs. Add a lot of logs at each steps and ASK ME TO SEND YOU the logs so you can debugs easily.

## TypeScript imports

Important, when you import thing try to always use TypeScript paths :

- `@/*` is link to @src
- `@email/*` is link to @emails
- `@app/*` is link to @app

## Workflow modification

🚨 **CRITICAL RULE - ALWAYS FOLLOW THIS** 🚨

**BEFORE editing any files, you MUST Read at least 3 files** that will help you to understand how to make a coherent and consistency.

This is **NON-NEGOTIABLE**. Do not skip this step under any circumstances. Reading existing files ensures:

- Code consistency with project patterns
- Proper understanding of conventions
- Following established architecture
- Avoiding breaking changes

**Types of files you MUST read:**

1. **Similar files**: Read files that do similar functionality to understand patterns and conventions
2. **Imported dependencies**: Read the definition/implementation of any imports you're not 100% sure how to use correctly - understand their API, types, and usage patterns

**Steps to follow:**

1. Read at least 3 relevant existing files (similar functionality + imported dependencies)
2. Understand the patterns, conventions, and API usage
3. Only then proceed with creating/editing files

```

```
