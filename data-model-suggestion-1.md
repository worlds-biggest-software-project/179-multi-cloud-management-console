# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Multi-Cloud Management Console · Created: 2026-05-20

## Philosophy

This model follows classical third-normal-form (3NF) relational design where every concept -- cloud accounts, resources, policies, cost records, users, roles -- has its own dedicated table with strict foreign key constraints. The schema prioritises data integrity and referential consistency above all else: no orphaned resources, no cost records without a valid account, no policy evaluations without a traceable policy version.

Real-world systems like AWS Config, Azure Resource Graph, and enterprise CMDBs (ServiceNow, Cloudaware) use normalised relational schemas as their operational backbone. The approach is well-understood by every database engineer and supported by mature tooling for migrations, backups, and compliance reporting.

This architecture is best suited for teams that value strict data integrity, need complex cross-entity SQL queries for compliance reporting, and operate in regulated environments where every relationship must be auditable and enforceable at the database level.

**Best for:** Regulated enterprises requiring strict referential integrity, complex cross-entity compliance queries, and mature SQL-based reporting pipelines.

**Trade-offs:**
- Pro: Maximum data integrity via foreign keys and constraints
- Pro: Complex joins and aggregations are natural and performant with proper indexing
- Pro: Well-understood by all database engineers; vast tooling ecosystem
- Pro: Schema changes are explicit and auditable via migration files
- Con: High table count increases schema complexity and migration burden
- Con: Multi-provider resource attributes require either wide tables with many nullable columns or excessive normalisation into attribute tables
- Con: Schema rigidity -- adding a new cloud provider or resource type may require DDL changes
- Con: Temporal queries (what was the state on date X?) require explicit history tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS 1.3 (FinOps Foundation) | `cost_records` table columns map directly to FOCUS column names (BilledCost, EffectiveCost, ChargeCategory, ServiceName, ResourceId) |
| CIS Benchmarks | `compliance_frameworks` and `compliance_controls` tables store CIS benchmark rules; `compliance_evaluations` records per-resource check results |
| ISO/IEC 27001:2022 | Audit trail tables (`audit_logs`) and RBAC tables satisfy ISMS evidence requirements |
| OPA/Rego | `policies` and `policy_versions` tables store Rego source; `policy_evaluations` records OPA decision results |
| SAML 2.0 / OIDC | `identity_providers` table stores federation configuration; `user_sessions` tracks SSO sessions |
| ISO 3166-1/2 | `regions` reference table uses ISO 3166 codes for jurisdiction and data residency tracking |
| OpenAPI 3.1 | The console's own API is defined against this schema; resource types align with OpenAPI component schemas |

---

## Identity & Multi-Tenancy

```sql
-- Organisations (tenants)
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    billing_email TEXT,
    data_residency_region TEXT, -- ISO 3166-1 alpha-2
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
    avatar_url TEXT,
    is_active BOOLEAN NOT NULL DEFAULT true,
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organisation_memberships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role TEXT NOT NULL CHECK (role IN ('owner', 'admin', 'editor', 'viewer')),
    invited_by UUID REFERENCES users(id),
    accepted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organisation_memberships(organisation_id);
CREATE INDEX idx_org_memberships_user ON organisation_memberships(user_id);

-- Identity Providers for SSO
CREATE TABLE identity_providers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    provider_type TEXT NOT NULL CHECK (provider_type IN ('saml2', 'oidc')),
    display_name TEXT NOT NULL,
    metadata_url TEXT,      -- SAML metadata URL or OIDC discovery URL
    entity_id TEXT,         -- SAML entity ID
    client_id TEXT,         -- OIDC client ID
    client_secret_encrypted BYTEA, -- encrypted OIDC client secret
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- API Keys
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    created_by UUID NOT NULL REFERENCES users(id),
    name TEXT NOT NULL,
    key_hash TEXT NOT NULL UNIQUE, -- bcrypt hash of the API key
    key_prefix TEXT NOT NULL,      -- first 8 chars for identification
    scopes TEXT[] NOT NULL DEFAULT '{}',
    expires_at TIMESTAMPTZ,
    last_used_at TIMESTAMPTZ,
    is_revoked BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_api_keys_org ON api_keys(organisation_id);
CREATE INDEX idx_api_keys_hash ON api_keys(key_hash);
```

---

## Cloud Accounts & Providers

```sql
CREATE TABLE cloud_providers (
    id TEXT PRIMARY KEY, -- 'aws', 'azure', 'gcp'
    display_name TEXT NOT NULL,
    api_base_url TEXT,
    is_active BOOLEAN NOT NULL DEFAULT true
);

INSERT INTO cloud_providers (id, display_name) VALUES
    ('aws', 'Amazon Web Services'),
    ('azure', 'Microsoft Azure'),
    ('gcp', 'Google Cloud Platform');

CREATE TABLE cloud_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cloud_provider_id TEXT NOT NULL REFERENCES cloud_providers(id),
    account_identifier TEXT NOT NULL, -- AWS Account ID, Azure Subscription ID, GCP Project ID
    display_name TEXT NOT NULL,
    credential_type TEXT NOT NULL CHECK (credential_type IN ('oidc_federation', 'role_arn', 'service_principal', 'service_account_key')),
    credential_config_encrypted BYTEA, -- encrypted credential configuration
    status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'connected', 'error', 'disconnected')),
    last_sync_at TIMESTAMPTZ,
    last_sync_status TEXT,
    sync_interval_minutes INT NOT NULL DEFAULT 60,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, cloud_provider_id, account_identifier)
);

CREATE INDEX idx_cloud_accounts_org ON cloud_accounts(organisation_id);
CREATE INDEX idx_cloud_accounts_provider ON cloud_accounts(cloud_provider_id);
CREATE INDEX idx_cloud_accounts_status ON cloud_accounts(status);

-- Regions reference table (ISO 3166 aligned)
CREATE TABLE regions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cloud_provider_id TEXT NOT NULL REFERENCES cloud_providers(id),
    region_code TEXT NOT NULL,        -- e.g. 'us-east-1', 'eastus', 'us-central1'
    display_name TEXT NOT NULL,
    country_code TEXT NOT NULL,       -- ISO 3166-1 alpha-2
    geo_group TEXT,                   -- e.g. 'North America', 'Europe', 'Asia Pacific'
    is_active BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (cloud_provider_id, region_code)
);

CREATE INDEX idx_regions_provider ON regions(cloud_provider_id);
```

---

## Resource Inventory

```sql
-- Resource types catalogue
CREATE TABLE resource_types (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cloud_provider_id TEXT NOT NULL REFERENCES cloud_providers(id),
    service_name TEXT NOT NULL,       -- FOCUS ServiceName: 'EC2', 'Compute Engine', 'Virtual Machines'
    service_category TEXT NOT NULL,   -- FOCUS ServiceCategory: 'Compute', 'Storage', 'Database', 'Networking'
    resource_type_code TEXT NOT NULL, -- e.g. 'aws:ec2:instance', 'azure:compute:vm', 'gcp:compute:instance'
    display_name TEXT NOT NULL,
    is_discoverable BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (cloud_provider_id, resource_type_code)
);

CREATE INDEX idx_resource_types_category ON resource_types(service_category);

-- Discovered resources
CREATE TABLE resources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id) ON DELETE CASCADE,
    resource_type_id UUID NOT NULL REFERENCES resource_types(id),
    region_id UUID REFERENCES regions(id),
    resource_identifier TEXT NOT NULL, -- ARN, Azure Resource ID, or GCP self_link
    display_name TEXT,
    status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'stopped', 'terminated', 'deleted', 'unknown')),
    discovered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ,           -- soft delete when resource disappears
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (cloud_account_id, resource_identifier)
);

CREATE INDEX idx_resources_org ON resources(organisation_id);
CREATE INDEX idx_resources_account ON resources(cloud_account_id);
CREATE INDEX idx_resources_type ON resources(resource_type_id);
CREATE INDEX idx_resources_status ON resources(status);
CREATE INDEX idx_resources_identifier ON resources(resource_identifier);
CREATE INDEX idx_resources_last_seen ON resources(last_seen_at);

-- Resource tags (normalised)
CREATE TABLE resource_tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    tag_key TEXT NOT NULL,
    tag_value TEXT NOT NULL DEFAULT '',
    UNIQUE (resource_id, tag_key)
);

CREATE INDEX idx_resource_tags_resource ON resource_tags(resource_id);
CREATE INDEX idx_resource_tags_key_value ON resource_tags(tag_key, tag_value);

-- Resource configuration snapshots
CREATE TABLE resource_configurations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_id UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    configuration JSONB NOT NULL,     -- full provider-specific config snapshot
    config_hash TEXT NOT NULL,        -- SHA-256 of configuration for drift detection
    captured_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_resource_configs_resource ON resource_configurations(resource_id);
CREATE INDEX idx_resource_configs_captured ON resource_configurations(captured_at DESC);

-- Resource relationships (dependencies)
CREATE TABLE resource_relationships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_resource_id UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    target_resource_id UUID NOT NULL REFERENCES resources(id) ON DELETE CASCADE,
    relationship_type TEXT NOT NULL CHECK (relationship_type IN (
        'depends_on', 'contains', 'attached_to', 'routes_to',
        'load_balances', 'backs_up', 'replicates_to', 'peers_with'
    )),
    discovered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source_resource_id, target_resource_id, relationship_type)
);

CREATE INDEX idx_resource_rels_source ON resource_relationships(source_resource_id);
CREATE INDEX idx_resource_rels_target ON resource_relationships(target_resource_id);
```

---

## Cost Management (FOCUS-Aligned)

```sql
-- Cost records aligned with FOCUS 1.3 specification
CREATE TABLE cost_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id),
    resource_id UUID REFERENCES resources(id),

    -- FOCUS billing columns
    billing_account_id TEXT NOT NULL,
    billing_account_name TEXT,
    sub_account_id TEXT,
    sub_account_name TEXT,

    -- FOCUS charge columns
    charge_category TEXT NOT NULL,     -- 'Usage', 'Purchase', 'Tax', 'Credit', 'Adjustment'
    charge_class TEXT,                 -- 'Regular', 'Correction', 'Rounding'
    charge_description TEXT,
    charge_frequency TEXT,             -- 'OneTime', 'Recurring', 'UsageBased'

    -- FOCUS service columns
    service_name TEXT NOT NULL,
    service_category TEXT,             -- 'Compute', 'Storage', 'Database', 'Networking', etc.

    -- FOCUS cost columns
    billed_cost NUMERIC(20, 10) NOT NULL,
    effective_cost NUMERIC(20, 10),
    list_cost NUMERIC(20, 10),
    billing_currency TEXT NOT NULL DEFAULT 'USD', -- ISO 4217

    -- FOCUS resource identification
    resource_id_focus TEXT,            -- FOCUS ResourceId (provider native)
    resource_name TEXT,
    resource_type TEXT,

    -- FOCUS provider columns (v1.3)
    service_provider TEXT,             -- who sells it
    host_provider TEXT,                -- where it runs

    -- FOCUS commitment columns
    commitment_discount_id TEXT,
    commitment_discount_name TEXT,
    commitment_discount_type TEXT,

    -- FOCUS usage columns
    usage_quantity NUMERIC(20, 10),
    usage_unit TEXT,
    pricing_quantity NUMERIC(20, 10),
    pricing_unit TEXT,

    -- Time
    charge_period_start TIMESTAMPTZ NOT NULL,
    charge_period_end TIMESTAMPTZ NOT NULL,
    ingested_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (charge_period_start);

-- Monthly partitions (create via automation)
-- CREATE TABLE cost_records_2026_01 PARTITION OF cost_records
--     FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE INDEX idx_cost_records_org ON cost_records(organisation_id);
CREATE INDEX idx_cost_records_account ON cost_records(cloud_account_id);
CREATE INDEX idx_cost_records_period ON cost_records(charge_period_start, charge_period_end);
CREATE INDEX idx_cost_records_service ON cost_records(service_category, service_name);
CREATE INDEX idx_cost_records_resource ON cost_records(resource_id);

-- Cost allocation rules (chargeback / showback)
CREATE TABLE cost_centres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    code TEXT NOT NULL,
    parent_id UUID REFERENCES cost_centres(id),
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, code)
);

CREATE TABLE cost_allocation_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cost_centre_id UUID NOT NULL REFERENCES cost_centres(id) ON DELETE CASCADE,
    rule_type TEXT NOT NULL CHECK (rule_type IN ('tag_match', 'account_match', 'service_match', 'custom')),
    match_criteria JSONB NOT NULL,
    -- Example: {"tag_key": "team", "tag_value": "platform"}
    -- Example: {"cloud_account_id": "uuid-here"}
    allocation_percentage NUMERIC(5, 2) NOT NULL DEFAULT 100.00,
    priority INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Budget tracking
CREATE TABLE budgets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cost_centre_id UUID REFERENCES cost_centres(id),
    cloud_account_id UUID REFERENCES cloud_accounts(id),
    name TEXT NOT NULL,
    amount NUMERIC(14, 2) NOT NULL,
    currency TEXT NOT NULL DEFAULT 'USD',
    period_type TEXT NOT NULL CHECK (period_type IN ('monthly', 'quarterly', 'annual')),
    alert_thresholds INT[] NOT NULL DEFAULT '{50, 80, 100}', -- percentage thresholds
    start_date DATE NOT NULL,
    end_date DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Policy & Compliance

```sql
-- Compliance frameworks
CREATE TABLE compliance_frameworks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code TEXT NOT NULL UNIQUE,   -- 'cis-aws-v3', 'cis-azure-v3', 'soc2', 'iso27001', 'pci-dss-v4'
    name TEXT NOT NULL,
    version TEXT NOT NULL,
    provider TEXT,               -- NULL for cross-cloud frameworks
    description TEXT,
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE compliance_controls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    framework_id UUID NOT NULL REFERENCES compliance_frameworks(id) ON DELETE CASCADE,
    control_id TEXT NOT NULL,    -- e.g. '1.1', '2.3.1'
    title TEXT NOT NULL,
    description TEXT,
    severity TEXT NOT NULL CHECK (severity IN ('critical', 'high', 'medium', 'low', 'informational')),
    remediation_guidance TEXT,
    UNIQUE (framework_id, control_id)
);

CREATE INDEX idx_compliance_controls_framework ON compliance_controls(framework_id);

-- OPA Policies
CREATE TABLE policies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID REFERENCES organisations(id) ON DELETE CASCADE, -- NULL for built-in
    name TEXT NOT NULL,
    description TEXT,
    category TEXT NOT NULL CHECK (category IN ('security', 'cost', 'operational', 'compliance', 'custom')),
    target_providers TEXT[] NOT NULL DEFAULT '{aws,azure,gcp}',
    target_resource_types TEXT[], -- resource_type_codes this applies to
    is_built_in BOOLEAN NOT NULL DEFAULT false,
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organisation_id);
CREATE INDEX idx_policies_category ON policies(category);

CREATE TABLE policy_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id UUID NOT NULL REFERENCES policies(id) ON DELETE CASCADE,
    version_number INT NOT NULL,
    rego_source TEXT NOT NULL,         -- OPA Rego policy source code
    is_current BOOLEAN NOT NULL DEFAULT false,
    published_by UUID REFERENCES users(id),
    published_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (policy_id, version_number)
);

CREATE INDEX idx_policy_versions_policy ON policy_versions(policy_id);
CREATE INDEX idx_policy_versions_current ON policy_versions(policy_id) WHERE is_current = true;

-- Policy-to-compliance-control mapping
CREATE TABLE policy_control_mappings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id UUID NOT NULL REFERENCES policies(id) ON DELETE CASCADE,
    compliance_control_id UUID NOT NULL REFERENCES compliance_controls(id) ON DELETE CASCADE,
    UNIQUE (policy_id, compliance_control_id)
);

-- Policy evaluations (scan results)
CREATE TABLE policy_evaluations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    policy_id UUID NOT NULL REFERENCES policies(id),
    policy_version_id UUID NOT NULL REFERENCES policy_versions(id),
    resource_id UUID NOT NULL REFERENCES resources(id),
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id),
    result TEXT NOT NULL CHECK (result IN ('pass', 'fail', 'error', 'skip')),
    severity TEXT NOT NULL CHECK (severity IN ('critical', 'high', 'medium', 'low', 'informational')),
    details TEXT,                     -- human-readable finding
    remediation_suggestion TEXT,
    evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at TIMESTAMPTZ,
    resolved_by UUID REFERENCES users(id),
    suppressed_until TIMESTAMPTZ,
    suppressed_reason TEXT
) PARTITION BY RANGE (evaluated_at);

CREATE INDEX idx_policy_evals_org ON policy_evaluations(organisation_id);
CREATE INDEX idx_policy_evals_resource ON policy_evaluations(resource_id);
CREATE INDEX idx_policy_evals_result ON policy_evaluations(result);
CREATE INDEX idx_policy_evals_severity ON policy_evaluations(severity) WHERE result = 'fail';

-- Compliance scores (materialised per scan)
CREATE TABLE compliance_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    cloud_account_id UUID REFERENCES cloud_accounts(id),
    framework_id UUID NOT NULL REFERENCES compliance_frameworks(id),
    total_controls INT NOT NULL,
    passing_controls INT NOT NULL,
    failing_controls INT NOT NULL,
    score_percentage NUMERIC(5, 2) NOT NULL,
    evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_compliance_scores_org ON compliance_scores(organisation_id);
CREATE INDEX idx_compliance_scores_framework ON compliance_scores(framework_id);
```

---

## Anomaly Detection & Alerts

```sql
CREATE TABLE anomaly_detections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    cloud_account_id UUID REFERENCES cloud_accounts(id),
    resource_id UUID REFERENCES resources(id),
    anomaly_type TEXT NOT NULL CHECK (anomaly_type IN ('cost_spike', 'config_drift', 'usage_anomaly', 'security_event')),
    severity TEXT NOT NULL CHECK (severity IN ('critical', 'high', 'medium', 'low')),
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    metric_name TEXT,
    expected_value NUMERIC,
    actual_value NUMERIC,
    deviation_percentage NUMERIC,
    detected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    acknowledged_at TIMESTAMPTZ,
    acknowledged_by UUID REFERENCES users(id),
    resolved_at TIMESTAMPTZ,
    resolved_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org ON anomaly_detections(organisation_id);
CREATE INDEX idx_anomalies_type ON anomaly_detections(anomaly_type);
CREATE INDEX idx_anomalies_unresolved ON anomaly_detections(organisation_id, severity) WHERE resolved_at IS NULL;

CREATE TABLE alert_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    alert_type TEXT NOT NULL CHECK (alert_type IN ('cost_threshold', 'policy_violation', 'anomaly', 'budget_exceeded')),
    condition_config JSONB NOT NULL,
    -- Example: {"metric": "daily_cost", "operator": ">", "threshold": 1000, "currency": "USD"}
    notification_channels TEXT[] NOT NULL, -- 'email', 'slack', 'webhook'
    notification_config JSONB NOT NULL,
    -- Example: {"slack_webhook": "https://...", "email_recipients": ["team@co.com"]}
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE alert_notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_rule_id UUID NOT NULL REFERENCES alert_rules(id) ON DELETE CASCADE,
    anomaly_id UUID REFERENCES anomaly_detections(id),
    policy_evaluation_id UUID REFERENCES policy_evaluations(id),
    channel TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('pending', 'sent', 'failed')),
    sent_at TIMESTAMPTZ,
    error_message TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Audit Log

```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    actor_id UUID REFERENCES users(id),     -- NULL for system actions
    actor_type TEXT NOT NULL CHECK (actor_type IN ('user', 'api_key', 'system', 'scheduler')),
    action TEXT NOT NULL,                    -- 'policy.created', 'resource.discovered', 'account.connected'
    resource_type TEXT NOT NULL,             -- 'policy', 'cloud_account', 'organisation', etc.
    resource_id UUID,
    details JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_logs_org ON audit_logs(organisation_id);
CREATE INDEX idx_audit_logs_actor ON audit_logs(actor_id);
CREATE INDEX idx_audit_logs_action ON audit_logs(action);
CREATE INDEX idx_audit_logs_resource ON audit_logs(resource_type, resource_id);
CREATE INDEX idx_audit_logs_created ON audit_logs(created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 5 | organisations, users, memberships, identity_providers, api_keys |
| Cloud Accounts & Providers | 3 | cloud_providers, cloud_accounts, regions |
| Resource Inventory | 5 | resource_types, resources, resource_tags, resource_configurations, resource_relationships |
| Cost Management | 4 | cost_records, cost_centres, cost_allocation_rules, budgets |
| Policy & Compliance | 7 | compliance_frameworks, compliance_controls, policies, policy_versions, policy_control_mappings, policy_evaluations, compliance_scores |
| Anomaly Detection & Alerts | 3 | anomaly_detections, alert_rules, alert_notifications |
| Audit | 1 | audit_logs |
| **Total** | **28** | |

---

## Key Design Decisions

1. **FOCUS 1.3 column alignment** -- The `cost_records` table uses FOCUS column names directly (BilledCost, EffectiveCost, ChargeCategory, ServiceName) so ingested billing exports require minimal transformation and cross-cloud cost queries use a single schema.

2. **Partitioned cost and evaluation tables** -- `cost_records`, `policy_evaluations`, and `audit_logs` are partitioned by time range. These tables grow fastest and partitioning enables efficient time-range queries and old-partition archival.

3. **Normalised resource tags** -- Tags are stored in a separate `resource_tags` table rather than a JSONB column. This enables efficient queries like "find all resources tagged team=platform across all accounts" without JSONB operators.

4. **Versioned policies** -- `policy_versions` tracks every Rego source revision with a `is_current` flag. Policy evaluations reference a specific version so audit trails show exactly which policy text produced each result.

5. **Configuration snapshots with hashing** -- `resource_configurations` stores full JSON config snapshots with a SHA-256 hash. Drift detection compares hashes rather than full JSON, making change detection fast.

6. **Soft-delete resources** -- Resources are never hard-deleted; `deleted_at` is set when they disappear from discovery. This preserves cost attribution and compliance history for terminated resources.

7. **Separate compliance scoring** -- `compliance_scores` is a materialised summary table computed from `policy_evaluations`. This avoids expensive aggregation queries on every dashboard load.

8. **Multi-tenant via organisation_id** -- All tenant-scoped tables carry an `organisation_id` foreign key. Row-level security policies can be applied to enforce tenant isolation at the database level.
