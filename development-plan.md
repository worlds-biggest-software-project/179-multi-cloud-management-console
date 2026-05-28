# Multi-Cloud Management Console — Phased Development Plan

> Project: 179-multi-cloud-management-console · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | TypeScript 5.x (strict mode) | Full-stack type safety; cloud SDK ecosystem (AWS SDK v3, Azure SDK, Google Cloud client libraries) all have first-class TypeScript support; shared types between API and frontend eliminate drift |
| Runtime | Node.js 22 LTS | Native ESM, built-in test runner fallback, stable LTS; all three major cloud provider SDKs target Node.js as primary runtime |
| API framework | Next.js 15 App Router + tRPC v11 | App Router provides SSR/RSC for dashboard pages; tRPC gives end-to-end type-safe RPC for internal console API; REST routes co-exist for external integrations and MCP server |
| Database | PostgreSQL 16 | Hybrid relational+JSONB model (data-model-suggestion-3) handles provider-specific resource attributes without provider-specific tables; partitioning for cost_records, policy_evaluations, audit_logs; GIN indexes for JSONB querying; pgcrypto for credential encryption |
| ORM | Drizzle ORM | Type-safe schema-as-code with zero-overhead SQL generation; native JSONB column support; migration generation from schema diffs; lightweight compared to Prisma for JSONB-heavy multi-cloud schemas |
| Task queue | BullMQ 5.x on Redis 7 | Handles cloud account sync jobs, billing data ingestion, policy evaluation scans, anomaly detection pipelines, alert dispatch; repeatable jobs for scheduled discovery; rate limiting for cloud API quotas |
| Frontend | React 19 + Next.js 15 App Router | Server Components reduce client JS bundle; Suspense boundaries for progressive loading of resource inventory tables, cost charts, and compliance dashboards |
| UI components | shadcn/ui + Tailwind CSS 4 | Accessible, composable component library; data tables via TanStack Table v8 for resource inventory and cost breakdowns; Recharts for cost and compliance visualisations |
| Charts | Recharts + TanStack Table v8 | Recharts for cost trend lines, pie charts, compliance score gauges; TanStack Table for sortable/filterable resource inventory, cost detail, and policy evaluation tables |
| Authentication | Auth.js v5 (NextAuth) | Built-in OIDC/SAML providers for enterprise SSO (Okta, Azure AD, Google Workspace); JWT session strategy for API routes; workspace-scoped sessions |
| Policy engine | OPA (Open Policy Agent) via WASM | OPA compiled to WASM for in-process policy evaluation without sidecar; Rego policies stored in database; OPA REST API for advanced evaluation scenarios |
| AI / LLM | Anthropic Claude SDK + Vercel AI SDK 4 | Claude for natural language policy authoring (English to Rego), anomaly explanation, remediation suggestions; Vercel AI SDK for streaming responses and structured output |
| Cloud SDKs | AWS SDK v3, Azure SDK (@azure/*), Google Cloud Client Libraries | Official SDKs for resource discovery, billing data export, and credential management; OIDC federation for keyless authentication where supported |
| Cost data format | FOCUS 1.3 (FinOps Foundation) | Open billing data standard supported by AWS, Azure, and GCP; normalised schema eliminates provider-specific billing transformation; future-proofed for FOCUS 1.4 |
| MCP server | @modelcontextprotocol/sdk | Official MCP TypeScript SDK; exposes cloud resources, policy evaluation, and cost queries as MCP tools for AI IDE integration |
| Testing | Vitest + Playwright | Vitest for unit/integration (fast, ESM-native); Playwright for E2E browser tests of dashboards and configuration flows |
| Containerisation | Docker + docker-compose | Single `docker compose up` for PostgreSQL, Redis, OPA, and app; multi-stage Dockerfile for production image |
| Code quality | ESLint 9 (flat config) + Prettier | TypeScript strict mode enforced; no-explicit-any rule; consistent formatting |
| Package manager | pnpm 9 | Strict dependency resolution; workspace support for monorepo if needed later; faster installs than npm |
| Credential management | HashiCorp Vault (optional) or encrypted JSONB | Cloud account credentials encrypted at rest in PostgreSQL; optional Vault integration for enterprise deployments; short-lived OIDC federation tokens preferred over static secrets |

### Project Structure

```
multi-cloud-management-console/
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── drizzle.config.ts
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── src/
│   ├── app/                              # Next.js App Router
│   │   ├── layout.tsx
│   │   ├── page.tsx                      # Landing / dashboard redirect
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── callback/route.ts
│   │   ├── (console)/
│   │   │   ├── layout.tsx                # Sidebar + header shell
│   │   │   ├── dashboard/page.tsx        # Executive summary dashboard
│   │   │   ├── inventory/
│   │   │   │   ├── page.tsx              # Multi-cloud resource inventory
│   │   │   │   └── [id]/page.tsx         # Resource detail with config + compliance
│   │   │   ├── costs/
│   │   │   │   ├── page.tsx              # Cost dashboard (FOCUS-aligned)
│   │   │   │   ├── breakdown/page.tsx    # Service/account/tag cost breakdown
│   │   │   │   └── budgets/page.tsx      # Budget management
│   │   │   ├── compliance/
│   │   │   │   ├── page.tsx              # Compliance posture dashboard
│   │   │   │   ├── policies/page.tsx     # Policy management
│   │   │   │   ├── policies/[id]/page.tsx
│   │   │   │   ├── frameworks/page.tsx   # CIS/SOC2/ISO framework scores
│   │   │   │   └── evaluations/page.tsx  # Policy evaluation results
│   │   │   ├── anomalies/page.tsx        # Anomaly feed
│   │   │   ├── accounts/
│   │   │   │   ├── page.tsx              # Cloud account management
│   │   │   │   └── [id]/page.tsx         # Account detail + sync status
│   │   │   ├── settings/
│   │   │   │   ├── organisation/page.tsx
│   │   │   │   ├── members/page.tsx
│   │   │   │   ├── sso/page.tsx
│   │   │   │   ├── api-keys/page.tsx
│   │   │   │   ├── notifications/page.tsx
│   │   │   │   └── cost-centres/page.tsx
│   │   │   └── ai/
│   │   │       └── policy-builder/page.tsx  # NL policy authoring
│   │   └── api/
│   │       ├── trpc/[trpc]/route.ts      # tRPC handler
│   │       ├── mcp/route.ts              # MCP server HTTP transport
│   │       ├── webhooks/
│   │       │   └── alerts/route.ts       # Outbound webhook dispatch
│   │       └── v1/                       # Public REST API
│   │           ├── resources/route.ts
│   │           ├── costs/route.ts
│   │           ├── policies/route.ts
│   │           ├── evaluations/route.ts
│   │           ├── accounts/route.ts
│   │           └── anomalies/route.ts
│   ├── server/
│   │   ├── db/
│   │   │   ├── index.ts                  # Drizzle client
│   │   │   ├── schema/
│   │   │   │   ├── organisations.ts
│   │   │   │   ├── users.ts
│   │   │   │   ├── organisation-memberships.ts
│   │   │   │   ├── cloud-accounts.ts
│   │   │   │   ├── resources.ts
│   │   │   │   ├── cost-records.ts
│   │   │   │   ├── cost-centres.ts
│   │   │   │   ├── budgets.ts
│   │   │   │   ├── policies.ts
│   │   │   │   ├── policy-evaluations.ts
│   │   │   │   ├── compliance-frameworks.ts
│   │   │   │   ├── anomalies.ts
│   │   │   │   ├── alert-rules.ts
│   │   │   │   └── audit-logs.ts
│   │   │   └── migrations/
│   │   ├── trpc/
│   │   │   ├── router.ts                 # Root tRPC router
│   │   │   ├── context.ts
│   │   │   └── routers/
│   │   │       ├── dashboard.ts
│   │   │       ├── resources.ts
│   │   │       ├── costs.ts
│   │   │       ├── policies.ts
│   │   │       ├── compliance.ts
│   │   │       ├── anomalies.ts
│   │   │       ├── accounts.ts
│   │   │       ├── ai.ts
│   │   │       ├── alerts.ts
│   │   │       └── settings.ts
│   │   ├── services/
│   │   │   ├── discovery/
│   │   │   │   ├── aws-discovery.ts
│   │   │   │   ├── azure-discovery.ts
│   │   │   │   ├── gcp-discovery.ts
│   │   │   │   ├── resource-normaliser.ts  # Provider → unified resource model
│   │   │   │   └── sync-orchestrator.ts
│   │   │   ├── billing/
│   │   │   │   ├── aws-billing.ts
│   │   │   │   ├── azure-billing.ts
│   │   │   │   ├── gcp-billing.ts
│   │   │   │   ├── focus-transformer.ts    # Raw billing → FOCUS 1.3 schema
│   │   │   │   └── cost-aggregator.ts
│   │   │   ├── policy/
│   │   │   │   ├── opa-engine.ts           # OPA WASM evaluation wrapper
│   │   │   │   ├── policy-scanner.ts
│   │   │   │   ├── cis-benchmarks.ts       # Built-in CIS rules
│   │   │   │   └── compliance-scorer.ts
│   │   │   ├── anomaly/
│   │   │   │   ├── cost-anomaly.ts
│   │   │   │   ├── drift-detector.ts
│   │   │   │   └── anomaly-pipeline.ts
│   │   │   ├── ai/
│   │   │   │   ├── policy-authoring.ts     # NL → Rego via Claude
│   │   │   │   ├── remediation.ts          # AI remediation suggestions
│   │   │   │   └── prompts.ts
│   │   │   ├── mcp/
│   │   │   │   ├── server.ts
│   │   │   │   ├── resources.ts
│   │   │   │   └── tools.ts
│   │   │   ├── alert-dispatch.ts
│   │   │   └── audit.ts
│   │   ├── workers/
│   │   │   ├── index.ts                    # BullMQ worker bootstrap
│   │   │   ├── discovery.worker.ts
│   │   │   ├── billing-ingest.worker.ts
│   │   │   ├── policy-scan.worker.ts
│   │   │   ├── anomaly-detection.worker.ts
│   │   │   └── alert-dispatch.worker.ts
│   │   └── lib/
│   │       ├── auth.ts                     # Auth.js configuration
│   │       ├── queue.ts                    # BullMQ queue definitions
│   │       ├── redis.ts
│   │       ├── encryption.ts               # Credential encryption at rest
│   │       ├── cloud-credentials.ts        # OIDC federation + credential resolver
│   │       └── validators.ts               # Zod schemas shared with tRPC
│   ├── components/
│   │   ├── ui/                             # shadcn/ui components
│   │   ├── layout/
│   │   │   ├── sidebar.tsx
│   │   │   ├── header.tsx
│   │   │   └── command-palette.tsx
│   │   ├── dashboard/
│   │   │   ├── cost-summary-card.tsx
│   │   │   ├── compliance-score-card.tsx
│   │   │   ├── anomaly-feed.tsx
│   │   │   └── account-status-card.tsx
│   │   ├── inventory/
│   │   │   ├── resource-table.tsx
│   │   │   ├── resource-detail.tsx
│   │   │   └── resource-filters.tsx
│   │   ├── costs/
│   │   │   ├── cost-trend-chart.tsx
│   │   │   ├── cost-breakdown-table.tsx
│   │   │   ├── budget-gauge.tsx
│   │   │   └── cost-allocation-view.tsx
│   │   ├── compliance/
│   │   │   ├── compliance-dashboard.tsx
│   │   │   ├── policy-editor.tsx
│   │   │   ├── evaluation-table.tsx
│   │   │   └── framework-score-card.tsx
│   │   ├── accounts/
│   │   │   ├── account-wizard.tsx
│   │   │   ├── account-card.tsx
│   │   │   └── sync-status-badge.tsx
│   │   ├── ai/
│   │   │   ├── policy-builder-chat.tsx
│   │   │   └── remediation-panel.tsx
│   │   └── shared/
│   │       ├── cloud-provider-icon.tsx
│   │       ├── severity-badge.tsx
│   │       ├── tag-filter.tsx
│   │       └── empty-state.tsx
│   └── lib/
│       ├── trpc-client.ts
│       └── utils.ts
├── policies/                               # Built-in OPA/Rego policies
│   ├── aws/
│   │   ├── s3-encryption.rego
│   │   ├── s3-public-access.rego
│   │   ├── ec2-imdsv2.rego
│   │   ├── iam-mfa-root.rego
│   │   └── security-group-unrestricted.rego
│   ├── azure/
│   │   ├── storage-https-only.rego
│   │   ├── nsg-unrestricted.rego
│   │   └── sql-auditing-enabled.rego
│   ├── gcp/
│   │   ├── bucket-uniform-access.rego
│   │   ├── compute-oslogin.rego
│   │   └── firewall-unrestricted.rego
│   └── cross-cloud/
│       ├── encryption-at-rest.rego
│       ├── public-access-blocked.rego
│       └── logging-enabled.rego
├── scripts/
│   ├── seed.ts                             # Development seed data
│   └── generate-cis-policies.ts            # Generate Rego from CIS benchmark definitions
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/
│       ├── aws-resources.json
│       ├── azure-resources.json
│       ├── gcp-resources.json
│       └── focus-billing-sample.json
└── public/
```

---

## Phase 1: Foundation & Project Scaffold

### Purpose
Establish the project skeleton, database connection, authentication, and development environment. After this phase, a developer can run the app locally with Docker, authenticate via SSO or email, and hit an empty authenticated API.

### Tasks

#### 1.1 — Project Initialisation

**What**: Scaffold the Next.js 15 project with TypeScript, Tailwind CSS, ESLint, and pnpm.

**Design**:

```bash
pnpm create next-app@latest multi-cloud-management-console --typescript --tailwind --eslint --app --src-dir
cd multi-cloud-management-console
pnpm add drizzle-orm postgres @auth/core @auth/drizzle-adapter
pnpm add -D drizzle-kit @types/node vitest
```

`tsconfig.json` strict mode settings:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": false,
    "moduleResolution": "bundler",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

`.env.example`:
```env
DATABASE_URL=postgresql://mcmc:mcmc@localhost:5432/multi_cloud_console
REDIS_URL=redis://localhost:6379
AUTH_SECRET=<random-32-bytes>
AUTH_OIDC_ISSUER=
AUTH_OIDC_CLIENT_ID=
AUTH_OIDC_CLIENT_SECRET=
ANTHROPIC_API_KEY=
ENCRYPTION_KEY=<random-32-bytes-hex>
AWS_ROLE_ARN=
AZURE_TENANT_ID=
AZURE_CLIENT_ID=
GCP_WORKLOAD_IDENTITY_PROVIDER=
```

**Testing**:
- Unit: `pnpm build` succeeds with zero errors
- Unit: `pnpm lint` passes with no warnings
- Unit: TypeScript strict mode catches missing null checks

#### 1.2 — Docker Compose Environment

**What**: Docker Compose configuration for PostgreSQL 16, Redis 7, and the app in development mode.

**Design**:

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: multi_cloud_console
      POSTGRES_USER: mcmc
      POSTGRES_PASSWORD: mcmc
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    command: >
      postgres
        -c shared_preload_libraries=pg_stat_statements
        -c pg_stat_statements.track=all

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: development
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgresql://mcmc:mcmc@postgres:5432/multi_cloud_console
      REDIS_URL: redis://redis:6379
    depends_on: [postgres, redis]
    volumes: ["./src:/app/src"]

volumes:
  pgdata:
```

Multi-stage `Dockerfile`:
```dockerfile
FROM node:22-alpine AS base
RUN corepack enable pnpm

FROM base AS development
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
CMD ["pnpm", "dev"]

FROM base AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM base AS production
WORKDIR /app
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
CMD ["node", "server.js"]
```

**Testing**:
- Integration: `docker compose up -d postgres redis` starts services; `psql` connects successfully
- Integration: `docker compose up app` starts Next.js dev server at localhost:3000

#### 1.3 — Database Schema & Migrations (Core Tables)

**What**: Drizzle ORM schema definitions for organisations, users, memberships, and cloud accounts. Based on data-model-suggestion-3 (Hybrid Relational+JSONB).

**Design**:

```typescript
// src/server/db/schema/organisations.ts
import { pgTable, uuid, text, jsonb, timestamp } from "drizzle-orm/pg-core";

export const organisations = pgTable("organisations", {
  id: uuid("id").primaryKey().defaultRandom(),
  name: text("name").notNull(),
  slug: text("slug").notNull().unique(),
  billingEmail: text("billing_email"),
  settings: jsonb("settings").notNull().default({}),
  // settings: { data_residency, default_currency, discovery_interval_minutes, sso_enforcement, notification_preferences }
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

// src/server/db/schema/users.ts
export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  email: text("email").notNull().unique(),
  displayName: text("display_name").notNull(),
  isActive: boolean("is_active").notNull().default(true),
  profile: jsonb("profile").notNull().default({}),
  // profile: { avatar_url, timezone, notification_preferences, sso_provider, sso_subject }
  lastLoginAt: timestamp("last_login_at", { withTimezone: true }),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

// src/server/db/schema/organisation-memberships.ts
export const organisationMemberships = pgTable("organisation_memberships", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id, { onDelete: "cascade" }),
  userId: uuid("user_id").notNull().references(() => users.id, { onDelete: "cascade" }),
  role: text("role").notNull(), // 'owner' | 'admin' | 'editor' | 'viewer'
  permissions: jsonb("permissions").notNull().default([]),
  // permissions: ["cost:read", "policy:write", "resource:read", "account:admin"]
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex("uq_org_membership").on(table.organisationId, table.userId),
  index("idx_org_memberships_org").on(table.organisationId),
  index("idx_org_memberships_user").on(table.userId),
]);

// src/server/db/schema/cloud-accounts.ts
export const cloudAccounts = pgTable("cloud_accounts", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id, { onDelete: "cascade" }),
  cloudProvider: text("cloud_provider").notNull(), // 'aws' | 'azure' | 'gcp'
  accountIdentifier: text("account_identifier").notNull(),
  displayName: text("display_name").notNull(),
  status: text("status").notNull().default("pending"), // 'pending' | 'connected' | 'error' | 'disconnected'
  credentialConfig: jsonb("credential_config").notNull(),
  // AWS: { type: "oidc_federation", role_arn, external_id }
  // Azure: { type: "service_principal", tenant_id, client_id, client_secret_ref }
  // GCP: { type: "workload_identity_federation", project_id, pool_id, provider_id }
  syncConfig: jsonb("sync_config").notNull().default({ interval_minutes: 60, resource_types: ["all"] }),
  lastSyncAt: timestamp("last_sync_at", { withTimezone: true }),
  lastSyncError: text("last_sync_error"),
  metadata: jsonb("metadata").notNull().default({}),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex("uq_cloud_account").on(table.organisationId, table.cloudProvider, table.accountIdentifier),
  index("idx_cloud_accounts_org").on(table.organisationId),
]);
```

Drizzle config:
```typescript
// drizzle.config.ts
import { defineConfig } from "drizzle-kit";
export default defineConfig({
  schema: "./src/server/db/schema/*",
  out: "./src/server/db/migrations",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL! },
});
```

**Testing**:
- Unit: Drizzle schema compiles with zero type errors
- Integration: `pnpm drizzle-kit push` applies schema to local PostgreSQL; `\dt` lists organisations, users, organisation_memberships, cloud_accounts
- Integration: Insert an organisation and user; verify foreign key constraint holds
- Integration: Unique constraint on (organisation_id, cloud_provider, account_identifier) rejects duplicate cloud accounts

#### 1.4 — Authentication with Auth.js

**What**: Auth.js v5 configuration with OIDC provider for enterprise SSO, email/password fallback for development, and organisation-scoped sessions.

**Design**:

```typescript
// src/server/lib/auth.ts
import NextAuth from "next-auth";
import { DrizzleAdapter } from "@auth/drizzle-adapter";
import { db } from "@/server/db";

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: DrizzleAdapter(db),
  providers: [
    // OIDC provider configured per-deployment
    {
      id: "enterprise-sso",
      name: "Enterprise SSO",
      type: "oidc",
      issuer: process.env.AUTH_OIDC_ISSUER,
      clientId: process.env.AUTH_OIDC_CLIENT_ID,
      clientSecret: process.env.AUTH_OIDC_CLIENT_SECRET,
    },
  ],
  session: { strategy: "jwt" },
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.organisationId = user.organisationId;
        token.role = user.role;
      }
      return token;
    },
    async session({ session, token }) {
      session.user.organisationId = token.organisationId as string;
      session.user.role = token.role as string;
      return session;
    },
  },
});

// Type augmentation
declare module "next-auth" {
  interface User {
    organisationId: string;
    role: string;
  }
  interface Session {
    user: User & { organisationId: string; role: string };
  }
}
```

**Testing**:
- Integration: Login flow redirects to OIDC provider and returns JWT with organisationId claim
- Unit: Unauthenticated requests to `/api/trpc/*` return 401
- Unit: Session callback correctly populates organisationId and role
- Integration: `/api/auth/session` returns valid session with organisation context

#### 1.5 — tRPC Router Skeleton & API Middleware

**What**: tRPC v11 setup with authentication middleware, organisation-scoped context, and health check procedure.

**Design**:

```typescript
// src/server/trpc/context.ts
import { auth } from "@/server/lib/auth";
import { db } from "@/server/db";

export async function createContext() {
  const session = await auth();
  return { db, session, organisationId: session?.user?.organisationId };
}

export type Context = Awaited<ReturnType<typeof createContext>>;

// src/server/trpc/router.ts
import { initTRPC, TRPCError } from "@trpc/server";
import type { Context } from "./context";

const t = initTRPC.context<Context>().create();

export const publicProcedure = t.procedure;

export const protectedProcedure = t.procedure.use(async ({ ctx, next }) => {
  if (!ctx.session?.user) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({
    ctx: {
      ...ctx,
      session: ctx.session,
      organisationId: ctx.session.user.organisationId,
    },
  });
});

export const appRouter = t.router({
  health: publicProcedure.query(() => ({ status: "ok", timestamp: new Date() })),
});

export type AppRouter = typeof appRouter;
```

**Testing**:
- Unit: `health` procedure returns `{ status: "ok" }` without authentication
- Unit: Protected procedure rejects unauthenticated requests with UNAUTHORIZED
- Integration: tRPC client can call health endpoint through Next.js API route

---

## Phase 2: Cloud Account Connection & Resource Discovery

### Purpose
Implement cloud account connection (AWS, Azure, GCP), credential validation, and resource discovery. After this phase, users can connect cloud accounts and see a unified multi-cloud resource inventory.

### Tasks

#### 2.1 — Cloud Credential Manager

**What**: Service for encrypting, storing, and resolving cloud credentials. Supports OIDC federation (keyless) and static credentials.

**Design**:

```typescript
// src/server/lib/cloud-credentials.ts
import { createCipheriv, createDecipheriv, randomBytes } from "crypto";

interface AWSCredentialConfig {
  type: "oidc_federation" | "role_arn";
  roleArn: string;
  externalId?: string;
}

interface AzureCredentialConfig {
  type: "service_principal";
  tenantId: string;
  clientId: string;
  clientSecretRef: string; // vault reference or encrypted value
}

interface GCPCredentialConfig {
  type: "workload_identity_federation" | "service_account_key";
  projectId: string;
  poolId?: string;
  providerId?: string;
}

type CloudCredentialConfig = AWSCredentialConfig | AzureCredentialConfig | GCPCredentialConfig;

export class CredentialManager {
  async encrypt(config: CloudCredentialConfig): Promise<Buffer> { /* ... */ }
  async decrypt(encrypted: Buffer): Promise<CloudCredentialConfig> { /* ... */ }
  async resolveAWSCredentials(config: AWSCredentialConfig): Promise<AWSTemporaryCredentials> { /* ... */ }
  async resolveAzureCredentials(config: AzureCredentialConfig): Promise<AzureTokenCredential> { /* ... */ }
  async resolveGCPCredentials(config: GCPCredentialConfig): Promise<GoogleAuthClient> { /* ... */ }
}
```

**Testing**:
- Unit: encrypt-then-decrypt round-trip preserves credential config exactly
- Unit: Invalid encryption key throws descriptive error
- Unit: AWS OIDC federation resolves short-lived STS credentials (mocked STS)
- Unit: Azure service principal obtains bearer token (mocked Azure AD)
- Unit: GCP workload identity federation exchanges token (mocked Google IAM)
- Integration: Real AWS AssumeRole with test role succeeds and returns temporary credentials

#### 2.2 — AWS Resource Discovery Service

**What**: Discover AWS resources (EC2 instances, S3 buckets, RDS instances, Lambda functions, VPCs, security groups, IAM roles) using AWS SDK v3.

**Design**:

```typescript
// src/server/services/discovery/aws-discovery.ts
import { EC2Client, DescribeInstancesCommand } from "@aws-sdk/client-ec2";
import { S3Client, ListBucketsCommand } from "@aws-sdk/client-s3";
import { RDSClient, DescribeDBInstancesCommand } from "@aws-sdk/client-rds";

interface DiscoveredResource {
  resourceIdentifier: string;    // ARN
  resourceType: string;          // normalised: 'compute:instance'
  providerResourceType: string;  // native: 'aws:ec2:instance'
  serviceCategory: string;       // FOCUS ServiceCategory
  serviceName: string;           // FOCUS ServiceName
  region: string;
  displayName: string | null;
  status: string;
  tags: Record<string, string>;
  attributes: Record<string, unknown>;  // provider-specific
  configurationHash: string;     // SHA-256 of full config
  lastConfiguration: Record<string, unknown>;
  relationships: Array<{ type: string; target: string }>;
}

export class AWSDiscoveryService {
  async discoverAll(credentials: AWSTemporaryCredentials, regions: string[]): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverEC2(client: EC2Client, region: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverS3(client: S3Client): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverRDS(client: RDSClient, region: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverLambda(client: LambdaClient, region: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverVPCs(client: EC2Client, region: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverSecurityGroups(client: EC2Client, region: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverIAMRoles(client: IAMClient): Promise<DiscoveredResource[]> { /* ... */ }
}
```

**Testing**:
- Unit: EC2 instance response mapped to DiscoveredResource with correct ARN, type, tags, and attributes
- Unit: S3 bucket without region defaults to us-east-1
- Unit: Security group relationships extracted (VPC, attached instances)
- Unit: Configuration hash is deterministic for identical configs
- Unit: Empty describe responses return empty arrays without error
- Integration: Discovery against LocalStack returns expected resources

#### 2.3 — Azure Resource Discovery Service

**What**: Discover Azure resources (Virtual Machines, Storage Accounts, SQL Databases, Functions, VNets, NSGs) using Azure SDK.

**Design**:

```typescript
// src/server/services/discovery/azure-discovery.ts
import { ResourceManagementClient } from "@azure/arm-resources";
import { ComputeManagementClient } from "@azure/arm-compute";

export class AzureDiscoveryService {
  async discoverAll(credential: AzureTokenCredential, subscriptionId: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverVMs(client: ComputeManagementClient): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverStorageAccounts(client: StorageManagementClient): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverSQLDatabases(client: SqlManagementClient): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverNetworkSecurityGroups(client: NetworkManagementClient): Promise<DiscoveredResource[]> { /* ... */ }
  private normaliseAzureResourceId(azureId: string): string { /* ... */ }
}
```

**Testing**:
- Unit: Azure VM mapped to DiscoveredResource with correct resource_identifier, vm_size in attributes
- Unit: Azure Resource ID normalised to consistent case format
- Unit: Tags from Azure response preserved in resource tags JSONB
- Unit: NSG rules extracted as security group relationships
- Integration: Discovery against Azure emulator returns expected resources

#### 2.4 — GCP Resource Discovery Service

**What**: Discover GCP resources (Compute instances, Cloud Storage buckets, Cloud SQL, Cloud Functions, VPC networks, firewall rules) using Google Cloud client libraries.

**Design**:

```typescript
// src/server/services/discovery/gcp-discovery.ts
import { InstancesClient } from "@google-cloud/compute";
import { Storage } from "@google-cloud/storage";

export class GCPDiscoveryService {
  async discoverAll(auth: GoogleAuthClient, projectId: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverComputeInstances(client: InstancesClient, projectId: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverStorageBuckets(client: Storage): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverCloudSQL(client: SqlAdminClient, projectId: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverVPCNetworks(client: NetworksClient, projectId: string): Promise<DiscoveredResource[]> { /* ... */ }
  async discoverFirewallRules(client: FirewallsClient, projectId: string): Promise<DiscoveredResource[]> { /* ... */ }
  private buildSelfLink(projectId: string, zone: string, resourceType: string, name: string): string { /* ... */ }
}
```

**Testing**:
- Unit: GCP Compute instance mapped with machine_type, zone, network in attributes
- Unit: Self-link correctly constructed for resource_identifier
- Unit: GCP labels mapped to resource tags
- Unit: Firewall rule relationships link to VPC network
- Integration: Discovery against GCP emulator returns expected resources

#### 2.5 — Resource Normaliser & Sync Orchestrator

**What**: Unified normalisation layer that maps provider-specific resources to the common schema, and an orchestrator that manages sync jobs per cloud account.

**Design**:

```typescript
// src/server/services/discovery/resource-normaliser.ts
export const SERVICE_CATEGORY_MAP: Record<string, string> = {
  "aws:ec2:instance": "Compute",
  "aws:s3:bucket": "Storage",
  "aws:rds:instance": "Database",
  "azure:compute:vm": "Compute",
  "azure:storage:account": "Storage",
  "gcp:compute:instance": "Compute",
  "gcp:storage:bucket": "Storage",
  // ... extensible map
};

export function normaliseResourceType(providerType: string): string {
  // "aws:ec2:instance" → "compute:instance"
  // "azure:compute:vm" → "compute:instance"
  // "gcp:compute:instance" → "compute:instance"
}

// src/server/services/discovery/sync-orchestrator.ts
export class SyncOrchestrator {
  async syncAccount(accountId: string): Promise<SyncResult> { /* ... */ }
  async upsertResources(orgId: string, accountId: string, discovered: DiscoveredResource[]): Promise<{ created: number; updated: number; deleted: number }> { /* ... */ }
  private detectDrift(existing: Resource, discovered: DiscoveredResource): boolean { /* ... */ }
  private markStaleResources(accountId: string, seenIds: Set<string>): Promise<number> { /* ... */ }
}

interface SyncResult {
  accountId: string;
  provider: string;
  resourcesCreated: number;
  resourcesUpdated: number;
  resourcesDeleted: number;
  driftDetected: number;
  durationMs: number;
  errors: string[];
}
```

**Testing**:
- Unit: normaliseResourceType maps all supported provider types to unified categories
- Unit: Unknown provider resource type returns "other:unknown" with warning
- Unit: upsertResources creates new resources and updates existing by resource_identifier
- Unit: Stale resources (not seen in latest sync) get deleted_at set (soft delete)
- Unit: Drift detection compares config hashes and flags changed resources
- Integration: Full sync cycle for AWS account creates resources in database with correct attributes

#### 2.6 — Resource Inventory Schema

**What**: Drizzle schema for the resources table with JSONB columns for tags, attributes, relationships, and configuration.

**Design**:

```typescript
// src/server/db/schema/resources.ts
export const resources = pgTable("resources", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id, { onDelete: "cascade" }),
  cloudAccountId: uuid("cloud_account_id").notNull().references(() => cloudAccounts.id, { onDelete: "cascade" }),
  cloudProvider: text("cloud_provider").notNull(),
  resourceIdentifier: text("resource_identifier").notNull(),
  resourceType: text("resource_type").notNull(),       // normalised: 'compute:instance'
  providerResourceType: text("provider_resource_type").notNull(), // native: 'aws:ec2:instance'
  serviceCategory: text("service_category").notNull(),  // FOCUS ServiceCategory
  serviceName: text("service_name").notNull(),          // FOCUS ServiceName
  region: text("region"),
  displayName: text("display_name"),
  status: text("status").notNull().default("active"),
  tags: jsonb("tags").notNull().default({}),
  attributes: jsonb("attributes").notNull().default({}),
  configurationHash: text("configuration_hash"),
  lastConfiguration: jsonb("last_configuration"),
  relationships: jsonb("relationships").notNull().default([]),
  discoveredAt: timestamp("discovered_at", { withTimezone: true }).notNull().defaultNow(),
  lastSeenAt: timestamp("last_seen_at", { withTimezone: true }).notNull().defaultNow(),
  deletedAt: timestamp("deleted_at", { withTimezone: true }),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex("uq_resource_account_identifier").on(table.cloudAccountId, table.resourceIdentifier),
  index("idx_resources_org").on(table.organisationId),
  index("idx_resources_type").on(table.resourceType),
  index("idx_resources_status").on(table.status),
  // GIN indexes for JSONB columns
  index("idx_resources_tags").on(table.tags).using("gin"),
  index("idx_resources_attributes").on(table.attributes).using("gin"),
]);
```

**Testing**:
- Unit: Schema compiles with zero type errors
- Integration: Insert resource with JSONB tags; query with @> containment operator returns match
- Integration: GIN index on tags enables efficient tag-based filtering
- Integration: Unique constraint prevents duplicate resources per account

#### 2.7 — Discovery Worker & Account Connection UI

**What**: BullMQ worker for background discovery and a cloud account connection wizard in the frontend.

**Design**:

```typescript
// src/server/workers/discovery.worker.ts
import { Worker, Queue } from "bullmq";

const discoveryQueue = new Queue("discovery", { connection: redisConnection });

// Schedule repeatable sync jobs
async function scheduleAccountSync(accountId: string, intervalMinutes: number) {
  await discoveryQueue.add("sync-account", { accountId }, {
    repeat: { every: intervalMinutes * 60 * 1000 },
    jobId: `sync-${accountId}`,
  });
}

const worker = new Worker("discovery", async (job) => {
  const { accountId } = job.data;
  const orchestrator = new SyncOrchestrator();
  const result = await orchestrator.syncAccount(accountId);
  await auditLog("resource.sync_completed", { ...result });
  return result;
}, { connection: redisConnection, concurrency: 3 });
```

**Testing**:
- Integration: Adding a cloud account triggers initial discovery job
- Integration: Discovery worker processes job and populates resources table
- Integration: Repeatable job fires at configured interval
- E2E: Account connection wizard accepts AWS Role ARN, validates connection, shows sync progress
- E2E: Resource inventory page shows discovered resources after sync completes

---

## Phase 3: Cost Management & FOCUS Billing

### Purpose
Implement billing data ingestion from all three cloud providers, normalise to FOCUS 1.3 schema, and provide cost dashboards with breakdown views. After this phase, users see unified cross-cloud cost data.

### Tasks

#### 3.1 — Cost Records Schema

**What**: Drizzle schema for FOCUS-aligned cost records with time-based partitioning and cost centres.

**Design**:

```typescript
// src/server/db/schema/cost-records.ts
export const costRecords = pgTable("cost_records", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id),
  cloudAccountId: uuid("cloud_account_id").notNull().references(() => cloudAccounts.id),
  resourceId: uuid("resource_id").references(() => resources.id),

  // Core FOCUS columns (relational for fast aggregation)
  chargeCategory: text("charge_category").notNull(),  // 'Usage' | 'Purchase' | 'Tax' | 'Credit' | 'Adjustment'
  serviceName: text("service_name").notNull(),
  serviceCategory: text("service_category"),
  billedCost: numeric("billed_cost", { precision: 20, scale: 10 }).notNull(),
  effectiveCost: numeric("effective_cost", { precision: 20, scale: 10 }),
  listCost: numeric("list_cost", { precision: 20, scale: 10 }),
  billingCurrency: text("billing_currency").notNull().default("USD"),
  usageQuantity: numeric("usage_quantity", { precision: 20, scale: 10 }),
  usageUnit: text("usage_unit"),
  chargePeriodStart: timestamp("charge_period_start", { withTimezone: true }).notNull(),
  chargePeriodEnd: timestamp("charge_period_end", { withTimezone: true }).notNull(),
  resourceIdentifier: text("resource_identifier"),
  resourceName: text("resource_name"),

  // Extended FOCUS fields in JSONB
  focusExtended: jsonb("focus_extended").notNull().default({}),
  // { charge_class, charge_frequency, commitment_discount_id, commitment_discount_type,
  //   service_provider, host_provider, pricing_quantity, pricing_unit, sub_account_id, sub_account_name }

  ingestedAt: timestamp("ingested_at", { withTimezone: true }).notNull().defaultNow(),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("idx_cost_org").on(table.organisationId),
  index("idx_cost_period").on(table.chargePeriodStart, table.chargePeriodEnd),
  index("idx_cost_service").on(table.serviceCategory, table.serviceName),
  index("idx_cost_resource").on(table.resourceId),
]);

// src/server/db/schema/cost-centres.ts
export const costCentres = pgTable("cost_centres", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id, { onDelete: "cascade" }),
  name: text("name").notNull(),
  code: text("code").notNull(),
  parentId: uuid("parent_id").references(() => costCentres.id),
  allocationRules: jsonb("allocation_rules").notNull().default([]),
  // [{ type: "tag_match", tag_key: "cost-centre", tag_value: "CC-1234", percentage: 100 }]
  isActive: boolean("is_active").notNull().default(true),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex("uq_cost_centre_code").on(table.organisationId, table.code),
]);

// src/server/db/schema/budgets.ts
export const budgets = pgTable("budgets", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id, { onDelete: "cascade" }),
  name: text("name").notNull(),
  scope: jsonb("scope").notNull(),
  // { cost_centre_id: "uuid" } or { cloud_account_id: "uuid", service_category: "Compute" }
  amount: numeric("amount", { precision: 14, scale: 2 }).notNull(),
  currency: text("currency").notNull().default("USD"),
  periodType: text("period_type").notNull(), // 'monthly' | 'quarterly' | 'annual'
  alertConfig: jsonb("alert_config").notNull().default({ thresholds: [50, 80, 100], channels: ["email"] }),
  startDate: date("start_date").notNull(),
  endDate: date("end_date"),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing**:
- Unit: Schema compiles; FOCUS columns are correctly typed
- Integration: Insert cost records and aggregate by service_category; totals are correct
- Integration: Cost records can be queried by charge_period_start range efficiently

#### 3.2 — AWS Billing Ingestion

**What**: Ingest AWS Cost and Usage Report (CUR) data and transform to FOCUS 1.3 schema.

**Design**:

```typescript
// src/server/services/billing/aws-billing.ts
import { CostExplorerClient, GetCostAndUsageCommand } from "@aws-sdk/client-cost-explorer";

export class AWSBillingService {
  async fetchCostAndUsage(
    credentials: AWSTemporaryCredentials,
    startDate: string,
    endDate: string,
    granularity: "DAILY" | "MONTHLY"
  ): Promise<AWSCostRecord[]> { /* ... */ }

  transformToFocus(awsRecord: AWSCostRecord): FOCUSCostRecord {
    return {
      chargeCategory: this.mapChargeCategory(awsRecord.RecordType),
      serviceName: awsRecord.Service,
      serviceCategory: this.mapServiceCategory(awsRecord.Service),
      billedCost: parseFloat(awsRecord.BlendedCost),
      effectiveCost: parseFloat(awsRecord.UnblendedCost),
      billingCurrency: "USD",
      usageQuantity: parseFloat(awsRecord.UsageQuantity),
      usageUnit: awsRecord.UsageType,
      resourceIdentifier: awsRecord.ResourceId,
      focusExtended: {
        service_provider: "Amazon Web Services",
        host_provider: "Amazon Web Services",
        sub_account_id: awsRecord.LinkedAccountId,
        pricing_term: awsRecord.PricingTerm,
        availability_zone: awsRecord.AvailabilityZone,
      },
    };
  }
}
```

**Testing**:
- Unit: AWS CUR record correctly mapped to FOCUS schema
- Unit: Charge category mapping handles Usage, RI Fee, Credit, Tax, Refund
- Unit: Service category mapping covers EC2→Compute, S3→Storage, RDS→Database
- Unit: Empty usage quantities handled without NaN
- Integration: Billing ingestion worker fetches and stores cost records for test account

#### 3.3 — Azure Billing Ingestion

**What**: Ingest Azure Cost Management export data and transform to FOCUS 1.3 schema.

**Design**:

```typescript
// src/server/services/billing/azure-billing.ts
import { CostManagementClient } from "@azure/arm-costmanagement";

export class AzureBillingService {
  async fetchCostData(
    credential: AzureTokenCredential,
    subscriptionId: string,
    startDate: string,
    endDate: string
  ): Promise<AzureCostRecord[]> { /* ... */ }

  transformToFocus(azureRecord: AzureCostRecord): FOCUSCostRecord { /* ... */ }
}
```

**Testing**:
- Unit: Azure cost export record mapped to FOCUS schema with correct service categories
- Unit: Azure meter categories mapped to FOCUS ServiceCategory
- Unit: Multiple currencies handled via billingCurrency field
- Integration: Azure billing data ingested and queryable alongside AWS data

#### 3.4 — GCP Billing Ingestion

**What**: Ingest GCP Cloud Billing export data (BigQuery or API) and transform to FOCUS 1.3 schema.

**Design**:

```typescript
// src/server/services/billing/gcp-billing.ts
import { CloudBillingClient } from "@google-cloud/billing";

export class GCPBillingService {
  async fetchBillingData(
    auth: GoogleAuthClient,
    billingAccountId: string,
    startDate: string,
    endDate: string
  ): Promise<GCPBillingRecord[]> { /* ... */ }

  transformToFocus(gcpRecord: GCPBillingRecord): FOCUSCostRecord { /* ... */ }
}
```

**Testing**:
- Unit: GCP billing export record mapped to FOCUS schema
- Unit: GCP service descriptions mapped to FOCUS ServiceCategory
- Unit: GCP credits (promotional, sustained use) mapped as charge_category 'Credit'
- Integration: GCP billing data ingested and aggregated with AWS and Azure data

#### 3.5 — FOCUS Transformer & Cost Aggregator

**What**: Shared FOCUS transformation logic and aggregation service for cross-cloud cost queries.

**Design**:

```typescript
// src/server/services/billing/focus-transformer.ts
interface FOCUSCostRecord {
  chargeCategory: "Usage" | "Purchase" | "Tax" | "Credit" | "Adjustment";
  serviceName: string;
  serviceCategory: string;
  billedCost: number;
  effectiveCost: number | null;
  listCost: number | null;
  billingCurrency: string;
  usageQuantity: number | null;
  usageUnit: string | null;
  resourceIdentifier: string | null;
  resourceName: string | null;
  chargePeriodStart: Date;
  chargePeriodEnd: Date;
  focusExtended: Record<string, unknown>;
}

// src/server/services/billing/cost-aggregator.ts
export class CostAggregator {
  async getTotalCostByProvider(orgId: string, startDate: Date, endDate: Date): Promise<ProviderCostSummary[]> { /* ... */ }
  async getCostByServiceCategory(orgId: string, startDate: Date, endDate: Date): Promise<ServiceCostBreakdown[]> { /* ... */ }
  async getCostTrend(orgId: string, granularity: "daily" | "monthly", periods: number): Promise<CostTrendPoint[]> { /* ... */ }
  async getTopResources(orgId: string, startDate: Date, endDate: Date, limit: number): Promise<ResourceCostItem[]> { /* ... */ }
  async allocateToCostCentres(orgId: string, month: string): Promise<CostCentreAllocation[]> { /* ... */ }
}
```

**Testing**:
- Unit: Total cost by provider aggregates correctly across AWS, Azure, GCP records
- Unit: Cost trend with daily granularity returns one point per day with no gaps
- Unit: Top resources sorted by billed_cost descending
- Unit: Cost centre allocation distributes costs based on tag_match rules
- Integration: Cross-cloud cost dashboard query returns combined data from all three providers

#### 3.6 — Billing Ingest Worker & Cost Dashboard UI

**What**: BullMQ worker for scheduled billing ingestion and frontend cost dashboard.

**Design**:

```typescript
// src/server/workers/billing-ingest.worker.ts
const billingQueue = new Queue("billing-ingest", { connection: redisConnection });

const worker = new Worker("billing-ingest", async (job) => {
  const { accountId, startDate, endDate } = job.data;
  const account = await getCloudAccount(accountId);
  let records: FOCUSCostRecord[];

  switch (account.cloudProvider) {
    case "aws": records = await awsBilling.fetchAndTransform(account, startDate, endDate); break;
    case "azure": records = await azureBilling.fetchAndTransform(account, startDate, endDate); break;
    case "gcp": records = await gcpBilling.fetchAndTransform(account, startDate, endDate); break;
  }

  await insertCostRecords(account.organisationId, accountId, records);
  return { recordsIngested: records.length };
}, { connection: redisConnection, concurrency: 2 });
```

**Testing**:
- Integration: Billing worker ingests records on schedule and links to existing resources
- E2E: Cost dashboard shows total spend by provider with pie chart
- E2E: Cost breakdown page shows service-by-service table with sortable columns
- E2E: Cost trend chart shows daily spend over the last 30 days
- E2E: Budget page shows budget vs actual with progress bar and threshold indicators

---

## Phase 4: Policy Engine & Compliance

### Purpose
Integrate OPA/Rego policy engine, implement built-in CIS Benchmark policies, and build compliance dashboard. After this phase, users can evaluate resources against security policies and view compliance scores.

### Tasks

#### 4.1 — OPA Engine Integration

**What**: OPA WASM-based policy evaluation engine that loads Rego policies from the database and evaluates resources.

**Design**:

```typescript
// src/server/services/policy/opa-engine.ts
import { loadPolicy } from "@open-policy-agent/opa-wasm";

export class OPAEngine {
  private policyCache: Map<string, LoadedPolicy> = new Map();

  async evaluate(
    regoSource: string,
    input: ResourcePolicyInput
  ): Promise<PolicyEvaluationResult> { /* ... */ }

  async evaluateBatch(
    regoSource: string,
    inputs: ResourcePolicyInput[]
  ): Promise<PolicyEvaluationResult[]> { /* ... */ }

  private async compileRego(source: string): Promise<Uint8Array> { /* ... */ }
}

interface ResourcePolicyInput {
  resource: {
    identifier: string;
    type: string;
    provider: string;
    region: string;
    tags: Record<string, string>;
    attributes: Record<string, unknown>;
    configuration: Record<string, unknown>;
  };
  account: {
    provider: string;
    identifier: string;
  };
}

interface PolicyEvaluationResult {
  result: "pass" | "fail" | "error" | "skip";
  details: string | null;
  remediationSuggestion: string | null;
}
```

**Testing**:
- Unit: Simple Rego policy (deny if attribute missing) correctly evaluates to "fail"
- Unit: Passing resource evaluates to "pass"
- Unit: Invalid Rego source returns "error" result with descriptive message
- Unit: Batch evaluation processes 100 resources against one policy
- Unit: Policy cache hit avoids recompilation for same Rego source

#### 4.2 — Policy & Compliance Schema

**What**: Drizzle schema for policies, policy evaluations, and compliance frameworks.

**Design**:

```typescript
// src/server/db/schema/policies.ts
export const policies = pgTable("policies", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").references(() => organisations.id, { onDelete: "cascade" }),
  name: text("name").notNull(),
  description: text("description"),
  category: text("category").notNull(), // 'security' | 'cost' | 'operational' | 'compliance' | 'custom'
  severity: text("severity").notNull(), // 'critical' | 'high' | 'medium' | 'low' | 'informational'
  isBuiltIn: boolean("is_built_in").notNull().default(false),
  isActive: boolean("is_active").notNull().default(true),
  config: jsonb("config").notNull().default({}),
  // { target_providers, target_resource_types, compliance_mappings, auto_remediate, evaluation_schedule }
  regoSource: text("rego_source").notNull(),
  regoVersion: integer("rego_version").notNull().default(1),
  versionHistory: jsonb("version_history").notNull().default([]),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("idx_policies_org").on(table.organisationId),
  index("idx_policies_category").on(table.category),
]);

// src/server/db/schema/policy-evaluations.ts
export const policyEvaluations = pgTable("policy_evaluations", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id),
  policyId: uuid("policy_id").notNull().references(() => policies.id),
  resourceId: uuid("resource_id").notNull().references(() => resources.id),
  cloudAccountId: uuid("cloud_account_id").notNull().references(() => cloudAccounts.id),
  result: text("result").notNull(), // 'pass' | 'fail' | 'error' | 'skip'
  severity: text("severity").notNull(),
  details: text("details"),
  remediationSuggestion: text("remediation_suggestion"),
  evaluationContext: jsonb("evaluation_context").notNull().default({}),
  // { policy_version, rego_hash, evaluation_duration_ms, compliance_controls }
  evaluatedAt: timestamp("evaluated_at", { withTimezone: true }).notNull().defaultNow(),
  resolvedAt: timestamp("resolved_at", { withTimezone: true }),
  suppressedUntil: timestamp("suppressed_until", { withTimezone: true }),
  suppressionReason: text("suppression_reason"),
}, (table) => [
  index("idx_evals_org").on(table.organisationId),
  index("idx_evals_resource").on(table.resourceId),
  index("idx_evals_result_fail").on(table.result).where(sql`result = 'fail'`),
]);

// src/server/db/schema/compliance-frameworks.ts
export const complianceFrameworks = pgTable("compliance_frameworks", {
  id: uuid("id").primaryKey().defaultRandom(),
  code: text("code").notNull().unique(), // 'cis-aws-v3', 'soc2', 'iso27001'
  name: text("name").notNull(),
  version: text("version").notNull(),
  description: text("description"),
  isActive: boolean("is_active").notNull().default(true),
  controls: jsonb("controls").notNull().default([]),
  // [{ control_id, title, severity, description, remediation, policy_ids }]
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing**:
- Unit: Schema compiles; all JSONB defaults are valid
- Integration: Insert policy with Rego source; query by category
- Integration: Insert evaluation linked to policy and resource; query failing evaluations
- Integration: Compliance framework with controls JSONB stores and retrieves correctly

#### 4.3 — Built-in CIS Benchmark Policies

**What**: Pre-built Rego policies for the most critical CIS Benchmark controls across AWS, Azure, and GCP.

**Design**:

```rego
# policies/aws/s3-encryption.rego
package multicloud.aws.s3.encryption

default allow := false

allow {
    input.resource.attributes.server_side_encryption_configuration != null
}

violation[msg] {
    not allow
    msg := sprintf("S3 bucket %s does not have server-side encryption enabled", [input.resource.identifier])
}

remediation := "Enable AES-256 or AWS KMS server-side encryption on the S3 bucket via the AWS Console or CLI: aws s3api put-bucket-encryption"

severity := "high"
compliance_controls := ["cis-aws-v3:2.1.1"]
```

```rego
# policies/cross-cloud/public-access-blocked.rego
package multicloud.cross_cloud.public_access

default allow := false

allow {
    input.resource.provider == "aws"
    input.resource.attributes.public_access_block_configuration.block_public_acls == true
    input.resource.attributes.public_access_block_configuration.block_public_policy == true
}

allow {
    input.resource.provider == "azure"
    input.resource.attributes.allow_blob_public_access == false
}

allow {
    input.resource.provider == "gcp"
    input.resource.attributes.iam_configuration.uniform_bucket_level_access.enabled == true
}
```

**Testing**:
- Unit: S3 encryption policy fails for bucket without encryption config
- Unit: S3 encryption policy passes for bucket with AES-256 encryption
- Unit: Public access policy fails for AWS bucket with public ACLs enabled
- Unit: Public access policy passes for Azure storage with allow_blob_public_access=false
- Unit: Cross-cloud policy correctly evaluates against all three providers
- Unit: Each built-in policy has severity and compliance_controls metadata

#### 4.4 — Policy Scanner & Compliance Scorer

**What**: Background service that evaluates all active policies against all resources and computes compliance scores per framework.

**Design**:

```typescript
// src/server/services/policy/policy-scanner.ts
export class PolicyScanner {
  async scanOrganisation(orgId: string): Promise<ScanResult> { /* ... */ }
  async scanResource(orgId: string, resourceId: string): Promise<PolicyEvaluationResult[]> { /* ... */ }

  private async getApplicablePolicies(
    orgId: string,
    resource: Resource
  ): Promise<Policy[]> {
    // Filter policies by target_providers and target_resource_types
  }
}

// src/server/services/policy/compliance-scorer.ts
export class ComplianceScorer {
  async computeFrameworkScore(
    orgId: string,
    frameworkCode: string,
    accountId?: string
  ): Promise<ComplianceScore> {
    // Aggregate policy evaluation results for controls mapped to this framework
    return {
      frameworkCode,
      totalControls: 45,
      passingControls: 38,
      failingControls: 7,
      scorePercentage: 84.44,
      criticalFindings: 2,
      highFindings: 3,
      computedAt: new Date(),
    };
  }
}
```

**Testing**:
- Unit: Scanner filters policies by provider and resource type correctly
- Unit: Scanner skips inactive policies
- Unit: Compliance scorer calculates percentage correctly (passing/total * 100)
- Unit: Framework score includes only policies mapped to that framework's controls
- Integration: Full organisation scan produces evaluations for all resources against all applicable policies
- Integration: Compliance score updates after new evaluation results

#### 4.5 — Policy Scan Worker & Compliance Dashboard UI

**What**: BullMQ worker for scheduled policy scans and frontend compliance dashboard.

**Design**:

```typescript
// src/server/workers/policy-scan.worker.ts
const policyScanQueue = new Queue("policy-scan", { connection: redisConnection });

const worker = new Worker("policy-scan", async (job) => {
  const { orgId, scope } = job.data;
  const scanner = new PolicyScanner();
  const result = await scanner.scanOrganisation(orgId);
  const scorer = new ComplianceScorer();
  await scorer.recomputeAllFrameworkScores(orgId);
  return result;
}, { connection: redisConnection, concurrency: 1 });
```

**Testing**:
- Integration: Policy scan worker processes job and stores evaluation results
- E2E: Compliance dashboard shows framework scores (CIS-AWS, CIS-Azure, CIS-GCP) as gauge charts
- E2E: Policy management page lists all policies with category, severity, and active/inactive toggle
- E2E: Evaluation results page shows failing resources with severity badges and remediation guidance
- E2E: Clicking a failing evaluation navigates to the resource detail page with violation highlighted

---

## Phase 5: Anomaly Detection & Alerting

### Purpose
Implement cost spike detection, configuration drift alerting, and notification dispatch. After this phase, users receive alerts when anomalies are detected.

### Tasks

#### 5.1 — Anomaly Detection Schema

**What**: Drizzle schema for anomalies, alert rules, and notification tracking.

**Design**:

```typescript
// src/server/db/schema/anomalies.ts
export const anomalies = pgTable("anomalies", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id),
  cloudAccountId: uuid("cloud_account_id").references(() => cloudAccounts.id),
  resourceId: uuid("resource_id").references(() => resources.id),
  anomalyType: text("anomaly_type").notNull(), // 'cost_spike' | 'config_drift' | 'usage_anomaly' | 'security_event'
  severity: text("severity").notNull(),        // 'critical' | 'high' | 'medium' | 'low'
  title: text("title").notNull(),
  description: text("description"),
  details: jsonb("details").notNull().default({}),
  // cost_spike: { metric, expected_value, actual_value, deviation_pct, detection_model, service, contributing_resources }
  // config_drift: { previous_hash, current_hash, changed_fields, drift_source }
  detectedAt: timestamp("detected_at", { withTimezone: true }).notNull().defaultNow(),
  acknowledgedAt: timestamp("acknowledged_at", { withTimezone: true }),
  acknowledgedBy: uuid("acknowledged_by").references(() => users.id),
  resolvedAt: timestamp("resolved_at", { withTimezone: true }),
  resolvedBy: uuid("resolved_by").references(() => users.id),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("idx_anomalies_org").on(table.organisationId),
  index("idx_anomalies_unresolved").on(table.organisationId, table.severity).where(sql`resolved_at IS NULL`),
]);

// src/server/db/schema/alert-rules.ts
export const alertRules = pgTable("alert_rules", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id, { onDelete: "cascade" }),
  name: text("name").notNull(),
  isActive: boolean("is_active").notNull().default(true),
  ruleConfig: jsonb("rule_config").notNull(),
  // { trigger: { type, metric, operator, threshold, scope }, notifications: [{ channel, webhook_url | recipients }], cooldown_minutes }
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing**:
- Unit: Schema compiles with correct constraint expressions
- Integration: Insert anomaly and query unresolved anomalies by severity
- Integration: Alert rule with JSONB config stores and retrieves correctly

#### 5.2 — Cost Anomaly Detection

**What**: Statistical anomaly detection for cost spikes using rolling averages and standard deviation thresholds.

**Design**:

```typescript
// src/server/services/anomaly/cost-anomaly.ts
export class CostAnomalyDetector {
  async detectSpikes(
    orgId: string,
    lookbackDays: number = 30,
    sensitivityMultiplier: number = 2.0
  ): Promise<DetectedAnomaly[]> {
    // 1. Compute rolling average and stddev per service per account
    // 2. Compare latest period against rolling stats
    // 3. Flag if deviation > sensitivityMultiplier * stddev
    // Returns anomalies with expected/actual values and deviation percentage
  }

  private computeRollingStats(
    costHistory: DailyCostPoint[]
  ): { mean: number; stddev: number } { /* ... */ }
}

interface DetectedAnomaly {
  anomalyType: "cost_spike";
  severity: "critical" | "high" | "medium" | "low";
  title: string;
  cloudAccountId: string;
  resourceId?: string;
  details: {
    metric: string;
    expectedValue: number;
    actualValue: number;
    deviationPct: number;
    service: string;
    contributingResources: string[];
  };
}
```

**Testing**:
- Unit: Stable cost history with sudden 300% spike flagged as critical anomaly
- Unit: Gradual cost increase (10% over 30 days) not flagged as anomaly
- Unit: Sensitivity multiplier of 3.0 reduces false positives
- Unit: Zero-cost services with first charge flagged as anomaly
- Unit: Multiple spikes across different services produce separate anomalies

#### 5.3 — Configuration Drift Detector

**What**: Detect configuration changes in resources by comparing config hashes between discovery scans.

**Design**:

```typescript
// src/server/services/anomaly/drift-detector.ts
export class DriftDetector {
  async detectDrift(orgId: string): Promise<DetectedAnomaly[]> {
    // 1. Find resources where configuration_hash changed since last scan
    // 2. Compute JSON diff between old and new configurations
    // 3. Classify severity based on changed attributes (security group change = high, tag change = low)
  }

  private classifyDriftSeverity(changedFields: string[]): "critical" | "high" | "medium" | "low" {
    const criticalFields = ["security_groups", "iam_instance_profile", "public_ip", "encryption"];
    const highFields = ["network_interfaces", "firewall_rules", "nsg_rules"];
    // ...
  }
}
```

**Testing**:
- Unit: Security group change classified as high severity drift
- Unit: Tag-only change classified as low severity drift
- Unit: No hash change produces zero anomalies
- Unit: Multiple changed fields use highest severity classification
- Integration: Discovery sync that changes resource config triggers drift detection

#### 5.4 — Alert Dispatch Service & Worker

**What**: Notification dispatch for email, Slack webhook, and generic webhook channels. Background worker processes alert queue.

**Design**:

```typescript
// src/server/services/alert-dispatch.ts
export class AlertDispatcher {
  async dispatch(anomaly: Anomaly, rules: AlertRule[]): Promise<void> {
    for (const rule of rules) {
      if (this.matchesRule(anomaly, rule)) {
        for (const notification of rule.ruleConfig.notifications) {
          await alertQueue.add("dispatch", { anomalyId: anomaly.id, channel: notification.channel, config: notification });
        }
      }
    }
  }

  async sendSlack(webhookUrl: string, anomaly: Anomaly): Promise<void> { /* ... */ }
  async sendEmail(recipients: string[], anomaly: Anomaly): Promise<void> { /* ... */ }
  async sendWebhook(url: string, anomaly: Anomaly): Promise<void> { /* ... */ }
}
```

**Testing**:
- Unit: Alert rule with cost_threshold trigger matches cost_spike anomaly
- Unit: Alert rule with scope filter only matches anomalies from matching account
- Unit: Cooldown prevents duplicate notifications within cooldown period
- Unit: Slack payload formatted with severity-appropriate colour and anomaly details
- Integration: Anomaly detection triggers alert dispatch and records notification status
- E2E: Anomaly feed page shows detected anomalies with severity badges, acknowledge/resolve actions
- E2E: Alert rules settings page allows creating rules with trigger conditions and notification channels

---

## Phase 6: Frontend Console Shell & Dashboard

### Purpose
Build the main console UI shell, navigation, and executive dashboard. After this phase, the console has a functional layout with summary views pulling real data from phases 2-5.

### Tasks

#### 6.1 — Console Layout & Navigation

**What**: Sidebar navigation, header with organisation switcher, and responsive layout shell.

**Design**:

```typescript
// src/components/layout/sidebar.tsx
interface NavItem {
  label: string;
  href: string;
  icon: LucideIcon;
  badge?: number; // for anomaly/violation counts
}

const navItems: NavItem[] = [
  { label: "Dashboard", href: "/dashboard", icon: LayoutDashboard },
  { label: "Inventory", href: "/inventory", icon: Server },
  { label: "Costs", href: "/costs", icon: DollarSign },
  { label: "Compliance", href: "/compliance", icon: Shield },
  { label: "Anomalies", href: "/anomalies", icon: AlertTriangle },
  { label: "Accounts", href: "/accounts", icon: Cloud },
  { label: "Settings", href: "/settings", icon: Settings },
];
```

**Testing**:
- E2E: Sidebar renders all navigation items with correct icons
- E2E: Active route highlighted in sidebar
- E2E: Organisation switcher dropdown shows user's organisations
- E2E: Responsive layout collapses sidebar on mobile viewport

#### 6.2 — Executive Dashboard

**What**: Summary dashboard with cost overview, compliance posture, anomaly feed, and account status.

**Design**:

```typescript
// src/components/dashboard/cost-summary-card.tsx
interface CostSummaryProps {
  totalSpend: number;
  previousPeriodSpend: number;
  spendByProvider: { provider: string; amount: number; percentage: number }[];
  currency: string;
}

// src/components/dashboard/compliance-score-card.tsx
interface ComplianceScoreProps {
  overallScore: number;
  frameworkScores: { framework: string; score: number; trend: "up" | "down" | "stable" }[];
  criticalFindings: number;
  highFindings: number;
}

// src/components/dashboard/anomaly-feed.tsx
interface AnomalyFeedProps {
  recentAnomalies: Anomaly[];
  unresolvedCount: number;
}
```

**Testing**:
- E2E: Dashboard loads within 2 seconds with summary cards populated
- E2E: Cost summary shows total spend with month-over-month percentage change
- E2E: Compliance score card shows overall percentage and per-framework breakdown
- E2E: Anomaly feed shows latest 5 unresolved anomalies with severity badges
- E2E: Account status shows connected/error/pending counts per provider

#### 6.3 — Resource Inventory Page

**What**: Searchable, filterable resource inventory table with provider icons, tag filters, and resource detail views.

**Design**:

```typescript
// src/components/inventory/resource-table.tsx
// TanStack Table v8 with columns:
// - Provider icon + name
// - Resource type (normalised)
// - Display name
// - Region
// - Status
// - Tags (expandable chips)
// - Compliance status
// - Last seen

// Filters: provider, resource type, region, status, tag key/value
// Search: full-text search on resource_identifier and display_name
```

**Testing**:
- E2E: Resource table loads with pagination (50 rows per page)
- E2E: Filter by provider shows only resources from selected provider
- E2E: Tag filter with key=team, value=platform narrows results
- E2E: Clicking resource row navigates to detail page showing attributes, tags, compliance status, and configuration
- E2E: Resource detail page shows relationships as linked items

#### 6.4 — Cost Dashboard Pages

**What**: Cost trend charts, breakdown tables, and budget management UI.

**Design**:

```typescript
// src/components/costs/cost-trend-chart.tsx
// Recharts AreaChart showing daily spend over configurable time range
// Stacked by provider or service category (toggle)

// src/components/costs/cost-breakdown-table.tsx
// TanStack Table with columns: Service, Provider, Billed Cost, Effective Cost, Change %
// Expandable rows show per-resource cost detail

// src/components/costs/budget-gauge.tsx
// Circular gauge showing budget utilisation percentage with threshold markers
```

**Testing**:
- E2E: Cost trend chart renders with daily data points
- E2E: Toggle between provider and service category breakdown
- E2E: Cost breakdown table sortable by billed cost
- E2E: Budget gauge shows correct percentage and changes colour at thresholds

---

## Phase 7: Audit Logging & RBAC

### Purpose
Implement comprehensive audit logging and role-based access control. After this phase, all actions are logged and access is governed by organisation roles and permissions.

### Tasks

#### 7.1 — Audit Log Schema & Service

**What**: Partitioned audit log table and service for recording all actions.

**Design**:

```typescript
// src/server/db/schema/audit-logs.ts
export const auditLogs = pgTable("audit_logs", {
  id: uuid("id").primaryKey().defaultRandom(),
  organisationId: uuid("organisation_id").notNull().references(() => organisations.id),
  actorId: uuid("actor_id").references(() => users.id),
  actorType: text("actor_type").notNull(), // 'user' | 'api_key' | 'system' | 'scheduler'
  action: text("action").notNull(),        // 'policy.created' | 'resource.discovered' | 'account.connected'
  resourceType: text("resource_type").notNull(),
  resourceId: uuid("resource_id"),
  changes: jsonb("changes"),              // { before: {...}, after: {...} }
  requestMetadata: jsonb("request_metadata").default({}),
  // { ip, user_agent, api_key_prefix }
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("idx_audit_org").on(table.organisationId),
  index("idx_audit_action").on(table.action),
  index("idx_audit_created").on(table.createdAt),
]);

// src/server/services/audit.ts
export class AuditService {
  async log(entry: AuditEntry): Promise<void> { /* ... */ }
  async query(orgId: string, filters: AuditFilters, pagination: Pagination): Promise<AuditLogPage> { /* ... */ }
}

interface AuditEntry {
  organisationId: string;
  actorId?: string;
  actorType: "user" | "api_key" | "system" | "scheduler";
  action: string;
  resourceType: string;
  resourceId?: string;
  changes?: { before?: unknown; after?: unknown };
  requestMetadata?: Record<string, unknown>;
}
```

**Testing**:
- Unit: Audit log entry created with all required fields
- Unit: Changes JSONB captures before/after state for updates
- Integration: Creating a policy inserts audit log entry with action "policy.created"
- Integration: Audit log query filters by action, actor, date range
- Integration: Partitioned table handles high insert volume without degradation

#### 7.2 — RBAC Middleware & Permission Checks

**What**: Role-based access control middleware for tRPC procedures with granular permission checks.

**Design**:

```typescript
// src/server/trpc/middleware/rbac.ts
type Permission = "cost:read" | "cost:write" | "policy:read" | "policy:write" |
  "resource:read" | "resource:write" | "account:read" | "account:admin" |
  "settings:read" | "settings:admin" | "audit:read";

const ROLE_PERMISSIONS: Record<string, Permission[]> = {
  owner: ["*"],
  admin: ["cost:read", "cost:write", "policy:read", "policy:write", "resource:read", "resource:write", "account:read", "account:admin", "settings:read", "settings:admin", "audit:read"],
  editor: ["cost:read", "policy:read", "policy:write", "resource:read", "resource:write", "account:read"],
  viewer: ["cost:read", "policy:read", "resource:read"],
};

export function requirePermission(...permissions: Permission[]) {
  return t.middleware(async ({ ctx, next }) => {
    const userPermissions = getUserPermissions(ctx.session.user);
    const hasAll = permissions.every(p => userPermissions.includes(p) || userPermissions.includes("*"));
    if (!hasAll) throw new TRPCError({ code: "FORBIDDEN" });
    return next({ ctx });
  });
}
```

**Testing**:
- Unit: Owner role has access to all permissions
- Unit: Viewer role rejected for policy:write operations
- Unit: Custom permissions override role defaults
- Unit: Unauthenticated requests rejected before permission check
- Integration: API key with scoped permissions respects scope boundaries
- E2E: Viewer user cannot see settings or modify policies

#### 7.3 — API Key Management

**What**: API key creation, revocation, and authentication for programmatic access.

**Design**:

```typescript
// src/server/services/api-keys.ts
export class APIKeyService {
  async create(orgId: string, userId: string, name: string, scopes: Permission[], expiresAt?: Date): Promise<{ key: string; keyPrefix: string }> {
    const key = `mcmc_${randomBytes(32).toString("hex")}`;
    const hash = await bcrypt.hash(key, 12);
    // Store hash, return plaintext key once
    return { key, keyPrefix: key.substring(0, 12) };
  }

  async authenticate(key: string): Promise<{ organisationId: string; scopes: Permission[] } | null> { /* ... */ }
  async revoke(keyId: string): Promise<void> { /* ... */ }
}
```

**Testing**:
- Unit: API key generated with correct prefix format (mcmc_...)
- Unit: Key hash stored, plaintext never persisted
- Unit: Authenticate with valid key returns organisation and scopes
- Unit: Revoked key returns null on authenticate
- Unit: Expired key returns null on authenticate
- E2E: API key management page shows keys with prefix, scopes, last used, and revoke button

---

## Phase 8: AI-Powered Policy Authoring

### Purpose
Implement natural language to Rego policy generation using Claude, with validation and testing. After this phase, users can describe governance intent in English and get validated OPA policies.

### Tasks

#### 8.1 — Natural Language Policy Builder

**What**: Service that translates English governance intent into valid Rego policies using Claude, with syntax validation and test generation.

**Design**:

```typescript
// src/server/services/ai/policy-authoring.ts
import Anthropic from "@anthropic-ai/sdk";

export class PolicyAuthoringService {
  private client: Anthropic;

  async generatePolicy(request: PolicyGenerationRequest): Promise<GeneratedPolicy> {
    const prompt = this.buildPrompt(request);
    const response = await this.client.messages.create({
      model: "claude-sonnet-4-20250514",
      max_tokens: 4096,
      system: POLICY_GENERATION_SYSTEM_PROMPT,
      messages: [{ role: "user", content: prompt }],
    });

    const policy = this.extractRegoFromResponse(response);
    const validationResult = await this.validateRego(policy.regoSource);
    const testCases = await this.generateTestCases(policy, request);

    return { ...policy, validationResult, testCases };
  }

  private buildPrompt(request: PolicyGenerationRequest): string {
    return `Generate an OPA Rego policy for the following governance requirement:

Requirement: ${request.description}
Target providers: ${request.targetProviders.join(", ")}
Target resource types: ${request.targetResourceTypes.join(", ")}
Severity: ${request.severity}

The policy must:
1. Follow the package naming convention: multicloud.<provider>.<service>.<check_name>
2. Include a default allow := false
3. Include violation[msg] rules with descriptive messages
4. Include remediation and severity metadata
5. Include compliance_controls if applicable`;
  }

  async validateRego(source: string): Promise<ValidationResult> { /* ... */ }
  async generateTestCases(policy: GeneratedPolicy, request: PolicyGenerationRequest): Promise<TestCase[]> { /* ... */ }
}

interface PolicyGenerationRequest {
  description: string;           // "ensure all storage buckets have encryption and no public access"
  targetProviders: string[];     // ["aws", "azure", "gcp"]
  targetResourceTypes: string[]; // ["storage:bucket"]
  severity: string;              // "high"
  complianceFrameworks?: string[]; // ["cis-aws-v3"]
}

interface GeneratedPolicy {
  name: string;
  regoSource: string;
  testCases: TestCase[];
  validationResult: ValidationResult;
  explanation: string;
}
```

**Testing**:
- Unit: Prompt includes all request fields
- Unit: Rego extraction handles code block formatting variations
- Unit: Invalid Rego detected by validation and returned with error details
- Integration: "ensure all S3 buckets have encryption" generates valid Rego that evaluates correctly against test fixtures
- Integration: Generated test cases include passing and failing resource examples
- E2E: Policy builder chat interface accepts English input and shows generated Rego with syntax highlighting

#### 8.2 — AI Remediation Suggestions

**What**: AI-generated remediation steps for policy violations, ranked by blast radius and compliance urgency.

**Design**:

```typescript
// src/server/services/ai/remediation.ts
export class RemediationService {
  async suggestRemediation(
    violation: PolicyEvaluation,
    resource: Resource,
    relatedViolations: PolicyEvaluation[]
  ): Promise<RemediationSuggestion> {
    // Use Claude to generate specific remediation steps based on resource type,
    // provider, current configuration, and violation details
    return {
      steps: ["Step 1: ...", "Step 2: ..."],
      cliCommand: "aws s3api put-bucket-encryption --bucket my-bucket --server-side-encryption-configuration ...",
      estimatedImpact: "Resolves 1 critical CIS control violation",
      riskLevel: "low",
      relatedViolationCount: relatedViolations.length,
    };
  }
}
```

**Testing**:
- Unit: Remediation includes provider-specific CLI commands
- Unit: Risk level assessment considers blast radius
- Unit: Related violations counted correctly
- E2E: Remediation panel on evaluation detail page shows steps with copy-to-clipboard CLI command

#### 8.3 — Policy Builder UI

**What**: Chat-based policy builder interface with Rego preview, validation status, and test execution.

**Design**:

```typescript
// src/components/ai/policy-builder-chat.tsx
// Chat interface with:
// - Text input for English governance intent
// - Generated Rego in syntax-highlighted code block
// - Validation status indicator (valid/invalid/pending)
// - Test case results (pass/fail for generated test fixtures)
// - "Save as policy" button that creates the policy in the database
// - Iteration: user can refine the description and regenerate
```

**Testing**:
- E2E: User types governance description and receives generated Rego within 10 seconds
- E2E: Validation indicator shows green checkmark for valid Rego
- E2E: Test cases execute and show pass/fail status
- E2E: "Save as policy" creates policy and redirects to policy detail page
- E2E: Iterating on description regenerates policy while preserving conversation history

---

## Phase 9: IaC Integration & Plan-Time Policy Gates

### Purpose
Integrate with Terraform/OpenTofu and Pulumi pipelines to enforce policies at plan time. After this phase, IaC deployments are blocked if they violate active policies.

### Tasks

#### 9.1 — Terraform Plan Parser

**What**: Parse Terraform/OpenTofu plan JSON output and extract planned resource changes for policy evaluation.

**Design**:

```typescript
// src/server/services/iac/terraform-plan-parser.ts
interface TerraformPlanResource {
  address: string;
  type: string;
  provider: string;
  change: {
    actions: ("create" | "update" | "delete" | "no-op")[];
    before: Record<string, unknown> | null;
    after: Record<string, unknown> | null;
  };
}

export class TerraformPlanParser {
  parse(planJson: string): TerraformPlanResource[] { /* ... */ }

  toResourcePolicyInput(resource: TerraformPlanResource): ResourcePolicyInput {
    return {
      resource: {
        identifier: resource.address,
        type: this.mapTerraformType(resource.type),
        provider: this.extractProvider(resource.provider),
        region: resource.change.after?.region as string ?? "",
        tags: resource.change.after?.tags as Record<string, string> ?? {},
        attributes: resource.change.after ?? {},
        configuration: resource.change.after ?? {},
      },
      account: {
        provider: this.extractProvider(resource.provider),
        identifier: "",
      },
    };
  }
}
```

**Testing**:
- Unit: Parse Terraform plan with create/update/delete actions
- Unit: Map aws_instance to compute:instance resource type
- Unit: Extract tags from planned resource attributes
- Unit: Handle null before/after for create/delete operations
- Unit: Multi-resource plan parsed into individual resource inputs

#### 9.2 — Plan-Time Policy Gate API

**What**: REST API endpoint that accepts Terraform plan JSON, evaluates against policies, and returns pass/fail with details.

**Design**:

```typescript
// src/app/api/v1/iac/evaluate/route.ts
// POST /api/v1/iac/evaluate
// Request body: { plan_json: string, format: "terraform" | "pulumi" }
// Response: {
//   result: "pass" | "fail",
//   violations: [{ policy, resource, severity, details, remediation }],
//   summary: { total_resources, evaluated, passed, failed, errors }
// }

export async function POST(request: Request) {
  const apiKey = request.headers.get("Authorization")?.replace("Bearer ", "");
  const { organisationId, scopes } = await apiKeyService.authenticate(apiKey);
  // ... evaluate plan against org policies
}
```

**Testing**:
- Unit: API rejects unauthenticated requests
- Unit: API rejects invalid plan JSON with descriptive error
- Unit: Plan with compliant resources returns "pass"
- Unit: Plan with non-compliant resources returns "fail" with violation details
- Integration: Terraform plan with unencrypted S3 bucket fails encryption policy
- Integration: API key scoped to policy:read can call evaluate endpoint

#### 9.3 — Cost Estimation at Plan Time

**What**: Estimate the monthly cost impact of planned Terraform changes before deployment.

**Design**:

```typescript
// src/server/services/iac/cost-estimator.ts
export class PlanCostEstimator {
  async estimate(resources: TerraformPlanResource[]): Promise<CostEstimate> {
    // Map resource types to pricing data
    // Compute estimated monthly cost for creates
    // Compute cost delta for updates (before vs after)
    // Compute savings for deletes
    return {
      estimatedMonthlyCost: 234.56,
      costDelta: 45.00,
      breakdown: [
        { resource: "aws_instance.web", action: "create", estimatedCost: 45.00 },
      ],
    };
  }
}
```

**Testing**:
- Unit: EC2 instance estimated based on instance type pricing
- Unit: S3 bucket estimated based on storage class
- Unit: Delete action produces negative cost delta
- Unit: Unknown resource types return zero estimate with warning

---

## Phase 10: Chargeback, Showback & Budget Alerts

### Purpose
Implement cost allocation to teams and cost centres, showback/chargeback reporting, and budget threshold alerts. After this phase, organisations can attribute costs to business units and enforce budgets.

### Tasks

#### 10.1 — Cost Allocation Engine

**What**: Rule-based cost allocation that distributes cloud costs to cost centres using tag matching, account matching, and percentage splits.

**Design**:

```typescript
// src/server/services/billing/cost-allocator.ts
export class CostAllocator {
  async allocate(orgId: string, period: { start: Date; end: Date }): Promise<AllocationResult> {
    // 1. Fetch all cost records for period
    // 2. For each record, find matching allocation rules (by priority)
    // 3. Split cost across matching cost centres by percentage
    // 4. Unallocated costs assigned to "Unattributed" bucket
  }

  private matchRules(
    costRecord: CostRecord,
    resource: Resource | null,
    rules: CostAllocationRule[]
  ): MatchedRule[] { /* ... */ }
}

interface AllocationResult {
  period: { start: Date; end: Date };
  costCentreAllocations: {
    costCentreId: string;
    costCentreName: string;
    totalCost: number;
    byProvider: { provider: string; cost: number }[];
    byService: { service: string; cost: number }[];
  }[];
  unallocatedCost: number;
  totalCost: number;
}
```

**Testing**:
- Unit: Tag-match rule allocates costs from resources with matching tag
- Unit: Account-match rule allocates all costs from specified account
- Unit: Percentage split distributes correctly (60/40 split on $100 = $60/$40)
- Unit: Unmatched costs assigned to unattributed bucket
- Unit: Rule priority determines which rule wins for multiply-matched records
- Integration: Full allocation for month produces per-cost-centre totals matching expected values

#### 10.2 — Budget Monitoring & Alerts

**What**: Track budget utilisation and trigger alerts at configured thresholds.

**Design**:

```typescript
// src/server/services/billing/budget-monitor.ts
export class BudgetMonitor {
  async checkBudgets(orgId: string): Promise<BudgetAlert[]> {
    // For each active budget:
    // 1. Compute actual spend for current period
    // 2. Compare against threshold percentages
    // 3. Generate alerts for crossed thresholds not yet notified
  }
}
```

**Testing**:
- Unit: Budget at 51% utilisation triggers 50% threshold alert
- Unit: Budget at 79% does not trigger 80% threshold
- Unit: Already-notified threshold does not generate duplicate alert
- Unit: Quarterly budget correctly prorates against current period
- E2E: Budget page shows utilisation gauge with threshold markers
- E2E: Budget alert appears in anomaly feed when threshold crossed

#### 10.3 — Showback Reports UI

**What**: Cost allocation reports and showback dashboards for business unit stakeholders.

**Design**:

```typescript
// src/components/costs/cost-allocation-view.tsx
// Treemap or stacked bar chart showing cost distribution across cost centres
// Drill-down from cost centre → provider → service → resource
// Export to CSV for finance team consumption
```

**Testing**:
- E2E: Showback report shows cost per cost centre for selected period
- E2E: Drill-down from cost centre to provider shows correct totals
- E2E: CSV export includes all allocation data with correct column headers
- E2E: Unallocated costs displayed separately with "Assign to cost centre" action

---

## Phase 11: MCP Server & REST API

### Purpose
Expose console capabilities as MCP tools for AI IDE integration and complete the public REST API. After this phase, AI assistants can query resources, evaluate policies, and check costs via MCP.

### Tasks

#### 11.1 — MCP Server Implementation

**What**: MCP server exposing cloud resources, policy evaluation, cost queries, and anomaly data as tools.

**Design**:

```typescript
// src/server/services/mcp/server.ts
import { McpServer } from "@modelcontextprotocol/sdk/server";

const server = new McpServer({ name: "multi-cloud-console", version: "1.0.0" });

// Resources
server.resource("resource-inventory", "Cloud resource inventory", async (uri) => { /* ... */ });
server.resource("cost-summary", "Cost summary for current period", async (uri) => { /* ... */ });
server.resource("compliance-posture", "Compliance posture scores", async (uri) => { /* ... */ });

// Tools
server.tool("search-resources", "Search cloud resources by type, provider, tags", {
  query: { type: "string", description: "Search query" },
  provider: { type: "string", enum: ["aws", "azure", "gcp"], optional: true },
  resourceType: { type: "string", optional: true },
}, async (params) => { /* ... */ });

server.tool("evaluate-policy", "Evaluate a policy against a resource", {
  policyId: { type: "string" },
  resourceId: { type: "string" },
}, async (params) => { /* ... */ });

server.tool("get-cost-breakdown", "Get cost breakdown by service, provider, or tag", {
  groupBy: { type: "string", enum: ["provider", "service", "tag"] },
  startDate: { type: "string" },
  endDate: { type: "string" },
}, async (params) => { /* ... */ });

server.tool("list-anomalies", "List detected anomalies", {
  status: { type: "string", enum: ["unresolved", "acknowledged", "resolved"], optional: true },
  severity: { type: "string", enum: ["critical", "high", "medium", "low"], optional: true },
}, async (params) => { /* ... */ });

server.tool("generate-policy", "Generate OPA/Rego policy from English description", {
  description: { type: "string" },
  targetProviders: { type: "array", items: { type: "string" } },
}, async (params) => { /* ... */ });
```

**Testing**:
- Unit: search-resources tool returns resources matching query
- Unit: evaluate-policy tool returns pass/fail result for given policy and resource
- Unit: get-cost-breakdown tool returns aggregated cost data
- Unit: generate-policy tool produces valid Rego from description
- Integration: MCP server responds to list_tools request with all registered tools
- Integration: MCP client can call tools and receive structured responses

#### 11.2 — Public REST API (v1)

**What**: RESTful API endpoints for programmatic access to all console capabilities, documented with OpenAPI 3.1.

**Design**:

```typescript
// src/app/api/v1/resources/route.ts
// GET /api/v1/resources?provider=aws&type=compute:instance&tag.team=platform&page=1&limit=50
// GET /api/v1/resources/:id
// Response: { data: Resource[], meta: { page, limit, total } }

// src/app/api/v1/costs/route.ts
// GET /api/v1/costs?start_date=2026-05-01&end_date=2026-05-31&group_by=service
// Response: { data: CostBreakdown[], meta: { total_cost, currency, period } }

// src/app/api/v1/policies/route.ts
// GET /api/v1/policies
// POST /api/v1/policies
// GET /api/v1/policies/:id
// PUT /api/v1/policies/:id
// DELETE /api/v1/policies/:id

// src/app/api/v1/evaluations/route.ts
// GET /api/v1/evaluations?result=fail&severity=critical
// POST /api/v1/evaluations/scan  (trigger scan)

// src/app/api/v1/anomalies/route.ts
// GET /api/v1/anomalies?status=unresolved
// PATCH /api/v1/anomalies/:id  (acknowledge/resolve)
```

**Testing**:
- Unit: All REST endpoints authenticated via API key
- Unit: Pagination parameters validated; default page=1, limit=50
- Unit: Invalid filter values return 400 with descriptive error
- Integration: GET /api/v1/resources returns paginated resources with correct total count
- Integration: POST /api/v1/policies creates policy and returns 201 with location header
- Integration: OpenAPI specification generated from route definitions validates against OpenAPI 3.1 schema

#### 11.3 — OpenAPI Documentation

**What**: Auto-generated OpenAPI 3.1 specification served at /api/v1/openapi.json.

**Design**:

```typescript
// src/app/api/v1/openapi.json/route.ts
// Generate OpenAPI spec from Zod schemas and route definitions
// Include authentication schemes (Bearer API key)
// Include pagination, filtering, and error response schemas
```

**Testing**:
- Integration: GET /api/v1/openapi.json returns valid OpenAPI 3.1 document
- Unit: All endpoints documented with request/response schemas
- Unit: Error responses documented with standard error format

---

## Phase 12: Seed Data, Testing & Developer Experience

### Purpose
Create comprehensive seed data, end-to-end test suite, and developer documentation. After this phase, new developers can set up the project and understand the system quickly.

### Tasks

#### 12.1 — Development Seed Data

**What**: Seed script that creates realistic multi-cloud data for development and demonstration.

**Design**:

```typescript
// scripts/seed.ts
// Creates:
// - 1 organisation ("Acme Cloud Platform")
// - 3 users (admin, platform-engineer, viewer)
// - 3 cloud accounts (AWS production, Azure staging, GCP analytics)
// - 150 resources distributed across providers:
//   - 40 EC2 instances, 20 S3 buckets, 10 RDS instances, 15 Lambda functions (AWS)
//   - 25 VMs, 10 Storage Accounts, 5 SQL Databases (Azure)
//   - 20 Compute instances, 10 GCS buckets, 5 Cloud SQL (GCP)
// - 90 days of cost records (FOCUS-aligned) for all accounts
// - 15 active policies (10 built-in CIS, 5 custom)
// - Policy evaluations for all resources (mix of pass/fail)
// - 5 active anomalies (2 cost spikes, 2 drift, 1 security event)
// - 3 alert rules (Slack, email, webhook)
// - 4 cost centres with allocation rules
// - 2 budgets with threshold alerts
// - 30 days of audit log entries
```

**Testing**:
- Integration: Seed script completes without errors
- Integration: Dashboard loads with populated data
- Integration: Cost charts show 90-day trend data
- Integration: Compliance scores computed from seeded evaluations

#### 12.2 — End-to-End Test Suite

**What**: Playwright test suite covering critical user flows.

**Design**:

```typescript
// tests/e2e/flows/
// - account-connection.spec.ts: Connect AWS account → verify discovery → see resources
// - cost-dashboard.spec.ts: Navigate to costs → verify trend chart → filter by provider
// - compliance-flow.spec.ts: View compliance → drill into failing control → see remediation
// - policy-builder.spec.ts: Open AI builder → describe policy → save generated policy
// - anomaly-workflow.spec.ts: View anomaly → acknowledge → resolve
// - budget-management.spec.ts: Create budget → verify gauge → trigger alert
// - rbac-enforcement.spec.ts: Login as viewer → verify write operations blocked
```

**Testing**:
- E2E: All critical user flows pass against seeded data
- E2E: Tests complete within 5 minutes total
- E2E: Screenshots captured on failure for debugging

#### 12.3 — Performance & Load Considerations

**What**: Ensure key queries perform acceptably at scale.

**Design**:

```typescript
// Key queries to benchmark:
// - Resource inventory with tag filter: < 200ms for 10,000 resources
// - Cost aggregation by service for 90 days: < 500ms for 1M cost records
// - Compliance score computation: < 1s for 10,000 evaluations
// - Anomaly feed (unresolved): < 100ms
// - Audit log query by date range: < 200ms for 1M log entries

// Indexes validated:
// - GIN on resources.tags and resources.attributes
// - Composite on cost_records(organisation_id, charge_period_start)
// - Partial on policy_evaluations(result) WHERE result = 'fail'
// - Partial on anomalies(organisation_id, severity) WHERE resolved_at IS NULL
```

**Testing**:
- Integration: Resource inventory query with 10,000 rows completes under 200ms
- Integration: Cost aggregation with 90-day range completes under 500ms
- Integration: Explain plan shows index usage for all key queries

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Project Scaffold          --- required by everything
    |
Phase 2: Cloud Account Connection & Discovery   --- requires Phase 1
    |
    +-- Phase 3: Cost Management & FOCUS Billing --- requires Phase 2
    |       |
    |       +-- Phase 10: Chargeback, Showback & Budget Alerts --- requires Phase 3
    |
    +-- Phase 4: Policy Engine & Compliance      --- requires Phase 2
    |       |
    |       +-- Phase 8: AI-Powered Policy Authoring --- requires Phase 4
    |       |
    |       +-- Phase 9: IaC Integration & Plan-Time Gates --- requires Phase 4
    |
    +-- Phase 5: Anomaly Detection & Alerting    --- requires Phase 2, Phase 3
    |
    +-- Phase 6: Frontend Console Shell & Dashboard --- requires Phase 2 (benefits from Phase 3, 4, 5)
    |
    +-- Phase 7: Audit Logging & RBAC            --- requires Phase 1 (can parallel with Phase 2+)
    |
Phase 11: MCP Server & REST API                 --- requires Phase 2 (benefits from Phase 3, 4, 5, 8)
    |
Phase 12: Seed Data, Testing & Developer Experience --- requires Phase 6 (benefits from all prior phases)
```

### Parallelism Opportunities

- **Phases 3, 4, 5**: Can be partially parallelised after Phase 2 completes. Cost, policy, and anomaly domains are independent. Phase 5 benefits from Phase 3 cost data but can begin with drift detection alone.
- **Phase 6**: Can start after Phase 2 with resource inventory UI; cost and compliance views added as Phases 3 and 4 complete.
- **Phase 7**: Can run in parallel with Phases 2-6; audit logging and RBAC are cross-cutting infrastructure that benefits all phases but does not depend on domain-specific work.
- **Phases 8, 9, 10**: Each depends on one prior phase (4, 4, 3 respectively) but are independent of each other and can be developed concurrently.
- **Phase 11**: Can start after Phase 2; MCP tools and REST endpoints map to the same services built in Phases 2-5.

---

## Definition of Done (per phase)

1. All tasks implemented and functional.
2. All unit and integration tests pass (`pnpm test`).
3. TypeScript strict mode compiles with zero errors (`pnpm build`).
4. ESLint passes with no errors (`pnpm lint`).
5. Docker build succeeds (`docker build .`).
6. Feature works end-to-end in browser (for phases with UI).
7. New API endpoints documented (for REST API additions).
8. Database migrations generated and applied (`pnpm drizzle-kit generate && pnpm drizzle-kit push`).
9. New environment variables documented in `.env.example`.
10. Sensitive data (cloud credentials, API keys) encrypted at rest.
11. No OWASP API Security Top 10 violations introduced (BOLA, excessive data exposure, mass assignment).
12. Organisation isolation enforced on all new queries (organisation_id filter or RLS).
13. Audit log entries created for all state-changing operations.
14. Cloud API calls use short-lived credentials via OIDC federation where supported.
