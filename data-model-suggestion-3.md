# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Multi-Cloud Management Console · Created: 2026-05-20

## Philosophy

This model uses relational tables with strict foreign keys for core structural entities (organisations, users, cloud accounts, policies) but stores variable, provider-specific, and rapidly-evolving attributes in JSONB columns. The key insight is that a multi-cloud management console must handle resources from AWS, Azure, and GCP -- each with fundamentally different attribute sets -- without creating provider-specific tables or wide tables full of nullable columns.

Platforms like Datadog, CloudQuery, and modern CMDB tools (Cloudaware) use this hybrid approach: the relational skeleton provides referential integrity and efficient joins, while JSONB columns absorb the enormous variability of cloud resource configurations, tags, billing metadata, and compliance evidence across providers. PostgreSQL's JSONB operators, GIN indexes, and jsonpath expressions make these columns fully queryable without sacrificing the benefits of a relational foundation.

This architecture is ideal for rapid MVP development and teams operating across multiple cloud providers where resource attributes vary widely per provider. It dramatically reduces the table count compared to a fully normalised model while retaining the ability to enforce core relationships at the database level.

**Best for:** Rapid development teams building a multi-cloud platform where resource attribute variability across providers is high and the schema must evolve without downtime DDL changes.

**Trade-offs:**
- Pro: Far fewer tables than a fully normalised model -- simpler to develop and maintain
- Pro: New cloud providers or resource types require zero DDL changes (add data, not columns)
- Pro: Provider-specific attributes are preserved verbatim rather than normalised into a lowest-common-denominator schema
- Pro: PostgreSQL JSONB with GIN indexes provides efficient querying of nested attributes
- Pro: Natural fit for ingesting cloud API responses (JSON) without transformation
- Con: JSONB columns are harder to validate -- constraints must be enforced at the application layer or via CHECK constraints with jsonpath
- Con: JSONB queries can be slower than indexed relational columns for complex aggregations
- Con: Schema documentation requires discipline -- JSONB structures must be documented separately
- Con: BI tools and SQL analysts may find JSONB operators unfamiliar
- Con: Storage is slightly larger than normalised relational (JSONB stores keys with every row)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS 1.3 (FinOps Foundation) | Cost records use relational columns for core FOCUS fields; provider-specific billing extensions stored in JSONB `extended_attributes` |
| CIS Benchmarks | Framework controls stored relationally; per-resource evaluation evidence stored as JSONB for provider-specific detail |
| ISO/IEC 27001:2022 | Audit log structured relationally for queryable compliance evidence; action-specific details in JSONB |
| OPA/Rego | Policy metadata relational; Rego source and evaluation input/output stored as TEXT/JSONB |
| ISO 3166-1/2 | Region codes stored as relational reference data; region-specific metadata in JSONB |
| CloudEvents 1.0 | Alert and webhook payloads follow CloudEvents envelope with JSONB data field |

---

## Core Platform Tables

```sql
-- Organisations (tenants)
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    billing_email TEXT,
    settings JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "data_residency": "eu",
    --   "default_currency": "USD",
    --   "discovery_interval_minutes": 60,
    --   "sso_enforcement": true,
    --   "notification_preferences": {"slack_webhook": "https://...", "email_digest": "daily"}
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,
    profile JSONB NOT NULL DEFAULT '{}',
    -- profile example: {
    --   "avatar_url": "https://...",
    --   "timezone": "America/New_York",
    --   "notification_preferences": {"email": true, "slack": false},
    --   "sso_provider": "okta",
    --   "sso_subject": "user123"
    -- }
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organisation_memberships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role TEXT NOT NULL CHECK (role IN ('owner', 'admin', 'editor', 'viewer')),
    permissions JSONB NOT NULL DEFAULT '[]',
    -- permissions example: ["cost:read", "policy:write", "resource:read", "account:admin"]
    -- Empty means role-default permissions apply
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organisation_memberships(organisation_id);
CREATE INDEX idx_org_memberships_user ON organisation_memberships(user_id);
```

---

## Cloud Accounts & Resources

```sql
CREATE TABLE cloud_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cloud_provider TEXT NOT NULL CHECK (cloud_provider IN ('aws', 'azure', 'gcp')),
    account_identifier TEXT NOT NULL,
    display_name TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'connected', 'error', 'disconnected')),
    credential_config JSONB NOT NULL,
    -- AWS example: {
    --   "type": "oidc_federation",
    --   "role_arn": "arn:aws:iam::123456789:role/MultiCloudConsole",
    --   "external_id": "uuid"
    -- }
    -- Azure example: {
    --   "type": "service_principal",
    --   "tenant_id": "...",
    --   "client_id": "...",
    --   "client_secret_ref": "vault:azure/sp/client-secret"
    -- }
    -- GCP example: {
    --   "type": "workload_identity_federation",
    --   "project_id": "my-project",
    --   "pool_id": "multi-cloud-pool",
    --   "provider_id": "console-provider"
    -- }
    sync_config JSONB NOT NULL DEFAULT '{"interval_minutes": 60, "resource_types": ["all"]}',
    last_sync_at TIMESTAMPTZ,
    last_sync_error TEXT,
    metadata JSONB NOT NULL DEFAULT '{}',
    -- metadata example: {
    --   "account_alias": "production",
    --   "organisation_unit": "ou-abc123",
    --   "billing_entity": "Acme Corp",
    --   "environment": "production"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, cloud_provider, account_identifier)
);

CREATE INDEX idx_cloud_accounts_org ON cloud_accounts(organisation_id);
CREATE INDEX idx_cloud_accounts_provider ON cloud_accounts(cloud_provider);

-- Unified resource inventory with JSONB for provider-specific attributes
CREATE TABLE resources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id) ON DELETE CASCADE,
    cloud_provider TEXT NOT NULL,
    resource_identifier TEXT NOT NULL,    -- ARN / Azure Resource ID / GCP self_link
    resource_type TEXT NOT NULL,          -- normalised: 'compute:instance', 'storage:bucket', 'database:rds'
    provider_resource_type TEXT NOT NULL, -- native: 'aws:ec2:instance', 'azure:compute:virtualMachine'
    service_category TEXT NOT NULL,       -- FOCUS ServiceCategory
    service_name TEXT NOT NULL,           -- FOCUS ServiceName
    region TEXT,
    display_name TEXT,
    status TEXT NOT NULL DEFAULT 'active',

    -- Tags as JSONB (queryable via GIN index)
    tags JSONB NOT NULL DEFAULT '{}',
    -- example: {"team": "platform", "env": "production", "cost-centre": "CC-1234"}

    -- Provider-specific attributes (the key differentiator of this model)
    attributes JSONB NOT NULL DEFAULT '{}',
    -- AWS EC2 example: {
    --   "instance_type": "m5.xlarge",
    --   "ami_id": "ami-0abc123",
    --   "vpc_id": "vpc-xyz",
    --   "subnet_id": "subnet-abc",
    --   "security_groups": ["sg-123", "sg-456"],
    --   "iam_instance_profile": "arn:aws:iam::123:instance-profile/web",
    --   "ebs_optimized": true,
    --   "monitoring": {"state": "enabled"},
    --   "platform": "linux",
    --   "architecture": "x86_64"
    -- }
    -- Azure VM example: {
    --   "vm_size": "Standard_D4s_v3",
    --   "os_type": "Linux",
    --   "resource_group": "rg-production",
    --   "availability_set": null,
    --   "managed_disks": [{"name": "osdisk", "size_gb": 128}],
    --   "network_interfaces": ["nic-abc"]
    -- }
    -- GCP instance example: {
    --   "machine_type": "n2-standard-4",
    --   "zone": "us-central1-a",
    --   "network": "projects/my-project/global/networks/default",
    --   "service_account": "sa@my-project.iam.gserviceaccount.com",
    --   "labels": {"managed-by": "terraform"}
    -- }

    -- Full configuration snapshot (for drift detection)
    configuration_hash TEXT,             -- SHA-256 for quick drift comparison
    last_configuration JSONB,            -- full config, updated on change only

    -- Relationships stored inline (lightweight alternative to junction table)
    relationships JSONB NOT NULL DEFAULT '[]',
    -- example: [
    --   {"type": "attached_to", "target": "arn:aws:ec2:us-east-1:123:volume/vol-abc"},
    --   {"type": "member_of", "target": "arn:aws:ec2:us-east-1:123:security-group/sg-xyz"},
    --   {"type": "routes_to", "target": "arn:aws:elasticloadbalancing:us-east-1:123:loadbalancer/app/my-lb/abc"}
    -- ]

    discovered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (cloud_account_id, resource_identifier)
);

CREATE INDEX idx_resources_org ON resources(organisation_id);
CREATE INDEX idx_resources_account ON resources(cloud_account_id);
CREATE INDEX idx_resources_type ON resources(resource_type);
CREATE INDEX idx_resources_provider_type ON resources(provider_resource_type);
CREATE INDEX idx_resources_category ON resources(service_category);
CREATE INDEX idx_resources_status ON resources(status);
CREATE INDEX idx_resources_identifier ON resources(resource_identifier);
CREATE INDEX idx_resources_tags ON resources USING gin(tags);
CREATE INDEX idx_resources_attributes ON resources USING gin(attributes);
CREATE INDEX idx_resources_relationships ON resources USING gin(relationships);
CREATE INDEX idx_resources_last_seen ON resources(last_seen_at);
```

### JSONB Query Examples

```sql
-- Find all production EC2 instances with instance type m5.xlarge
SELECT id, display_name, resource_identifier
FROM resources
WHERE organisation_id = :org_id
  AND resource_type = 'compute:instance'
  AND cloud_provider = 'aws'
  AND tags @> '{"env": "production"}'
  AND attributes @> '{"instance_type": "m5.xlarge"}';

-- Find all resources in a specific VPC (cross-resource-type)
SELECT id, resource_type, display_name
FROM resources
WHERE organisation_id = :org_id
  AND cloud_provider = 'aws'
  AND attributes @> '{"vpc_id": "vpc-xyz"}';

-- Find all resources with a specific tag key (any value)
SELECT id, resource_type, tags->>'team' AS team
FROM resources
WHERE organisation_id = :org_id
  AND tags ? 'team';

-- Find resources with specific relationships
SELECT id, display_name
FROM resources
WHERE organisation_id = :org_id
  AND relationships @> '[{"type": "attached_to", "target": "arn:aws:ec2:us-east-1:123:volume/vol-abc"}]';
```

---

## Cost Management

```sql
-- Cost records: relational for core FOCUS fields, JSONB for extensions
CREATE TABLE cost_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id),
    resource_id UUID REFERENCES resources(id),

    -- Core FOCUS columns (relational for fast aggregation)
    charge_category TEXT NOT NULL,
    service_name TEXT NOT NULL,
    service_category TEXT,
    billed_cost NUMERIC(20, 10) NOT NULL,
    effective_cost NUMERIC(20, 10),
    list_cost NUMERIC(20, 10),
    billing_currency TEXT NOT NULL DEFAULT 'USD',
    usage_quantity NUMERIC(20, 10),
    usage_unit TEXT,
    charge_period_start TIMESTAMPTZ NOT NULL,
    charge_period_end TIMESTAMPTZ NOT NULL,

    -- FOCUS resource identification
    resource_identifier TEXT,
    resource_name TEXT,

    -- Extended FOCUS fields and provider-specific billing data in JSONB
    focus_extended JSONB NOT NULL DEFAULT '{}',
    -- example: {
    --   "charge_class": "Regular",
    --   "charge_frequency": "UsageBased",
    --   "commitment_discount_id": "ri-abc123",
    --   "commitment_discount_type": "ReservedInstance",
    --   "service_provider": "Amazon Web Services",
    --   "host_provider": "Amazon Web Services",
    --   "pricing_quantity": 1.0,
    --   "pricing_unit": "Hours",
    --   "sub_account_id": "123456789012",
    --   "sub_account_name": "production",
    --   "availability_zone": "us-east-1a",
    --   "pricing_term": "OnDemand",
    --   "operating_system": "Linux"
    -- }

    ingested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (charge_period_start);

CREATE INDEX idx_cost_org ON cost_records(organisation_id);
CREATE INDEX idx_cost_account ON cost_records(cloud_account_id);
CREATE INDEX idx_cost_period ON cost_records(charge_period_start, charge_period_end);
CREATE INDEX idx_cost_service ON cost_records(service_category, service_name);
CREATE INDEX idx_cost_resource ON cost_records(resource_id);
CREATE INDEX idx_cost_extended ON cost_records USING gin(focus_extended);

-- Cost centres and budgets
CREATE TABLE cost_centres (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    code TEXT NOT NULL,
    parent_id UUID REFERENCES cost_centres(id),
    allocation_rules JSONB NOT NULL DEFAULT '[]',
    -- example: [
    --   {"type": "tag_match", "tag_key": "cost-centre", "tag_value": "CC-1234", "percentage": 100},
    --   {"type": "account_match", "cloud_account_id": "uuid", "percentage": 50}
    -- ]
    is_active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, code)
);

CREATE TABLE budgets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    scope JSONB NOT NULL,
    -- example: {"cost_centre_id": "uuid"}
    -- example: {"cloud_account_id": "uuid", "service_category": "Compute"}
    amount NUMERIC(14, 2) NOT NULL,
    currency TEXT NOT NULL DEFAULT 'USD',
    period_type TEXT NOT NULL CHECK (period_type IN ('monthly', 'quarterly', 'annual')),
    alert_config JSONB NOT NULL DEFAULT '{"thresholds": [50, 80, 100], "channels": ["email"]}',
    start_date DATE NOT NULL,
    end_date DATE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Policy & Compliance

```sql
CREATE TABLE policies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    description TEXT,
    category TEXT NOT NULL CHECK (category IN ('security', 'cost', 'operational', 'compliance', 'custom')),
    severity TEXT NOT NULL CHECK (severity IN ('critical', 'high', 'medium', 'low', 'informational')),
    is_built_in BOOLEAN NOT NULL DEFAULT false,
    is_active BOOLEAN NOT NULL DEFAULT true,

    -- Policy configuration in JSONB
    config JSONB NOT NULL DEFAULT '{}',
    -- example: {
    --   "target_providers": ["aws", "azure", "gcp"],
    --   "target_resource_types": ["storage:bucket", "storage:blob-container"],
    --   "compliance_mappings": [
    --     {"framework": "cis-aws-v3", "control": "2.1.1"},
    --     {"framework": "iso27001", "control": "A.10.1.1"}
    --   ],
    --   "auto_remediate": false,
    --   "evaluation_schedule": "on_change"
    -- }

    -- Current Rego source
    rego_source TEXT NOT NULL,
    rego_version INT NOT NULL DEFAULT 1,

    -- Version history in JSONB (lightweight alternative to version table)
    version_history JSONB NOT NULL DEFAULT '[]',
    -- example: [
    --   {"version": 1, "rego_hash": "sha256:abc", "published_by": "uuid", "published_at": "2026-01-01T00:00:00Z"},
    --   {"version": 2, "rego_hash": "sha256:def", "published_by": "uuid", "published_at": "2026-03-01T00:00:00Z"}
    -- ]

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organisation_id);
CREATE INDEX idx_policies_category ON policies(category);
CREATE INDEX idx_policies_config ON policies USING gin(config);

-- Policy evaluations
CREATE TABLE policy_evaluations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    policy_id UUID NOT NULL REFERENCES policies(id),
    resource_id UUID NOT NULL REFERENCES resources(id),
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id),
    result TEXT NOT NULL CHECK (result IN ('pass', 'fail', 'error', 'skip')),
    severity TEXT NOT NULL,
    details TEXT,
    remediation_suggestion TEXT,

    -- Evaluation context in JSONB
    evaluation_context JSONB NOT NULL DEFAULT '{}',
    -- example: {
    --   "policy_version": 2,
    --   "rego_hash": "sha256:def",
    --   "input_hash": "sha256:xyz",
    --   "evaluation_duration_ms": 45,
    --   "compliance_controls": ["cis-aws-v3:2.1.1"],
    --   "resource_config_snapshot": { ... truncated ... }
    -- }

    evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at TIMESTAMPTZ,
    suppressed_until TIMESTAMPTZ,
    suppression_reason TEXT
) PARTITION BY RANGE (evaluated_at);

CREATE INDEX idx_evals_org ON policy_evaluations(organisation_id);
CREATE INDEX idx_evals_resource ON policy_evaluations(resource_id);
CREATE INDEX idx_evals_result ON policy_evaluations(result) WHERE result = 'fail';
CREATE INDEX idx_evals_context ON policy_evaluations USING gin(evaluation_context);

-- Compliance frameworks as JSONB-rich records
CREATE TABLE compliance_frameworks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    version TEXT NOT NULL,
    description TEXT,
    is_active BOOLEAN NOT NULL DEFAULT true,

    -- Controls stored as JSONB array (avoids separate controls table)
    controls JSONB NOT NULL DEFAULT '[]',
    -- example: [
    --   {
    --     "control_id": "1.1",
    --     "title": "Ensure MFA is enabled for the root account",
    --     "severity": "critical",
    --     "description": "...",
    --     "remediation": "...",
    --     "policy_ids": ["uuid-1", "uuid-2"]
    --   },
    --   ...
    -- ]

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Anomalies, Alerts & Audit

```sql
CREATE TABLE anomalies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    cloud_account_id UUID REFERENCES cloud_accounts(id),
    resource_id UUID REFERENCES resources(id),
    anomaly_type TEXT NOT NULL CHECK (anomaly_type IN ('cost_spike', 'config_drift', 'usage_anomaly', 'security_event')),
    severity TEXT NOT NULL CHECK (severity IN ('critical', 'high', 'medium', 'low')),
    title TEXT NOT NULL,
    description TEXT,

    -- Anomaly details in JSONB
    details JSONB NOT NULL DEFAULT '{}',
    -- cost_spike example: {
    --   "metric": "daily_cost",
    --   "expected_value": 12.50,
    --   "actual_value": 145.00,
    --   "deviation_pct": 1060.0,
    --   "detection_model": "prophet_v2",
    --   "service": "EC2",
    --   "contributing_resources": ["arn:...", "arn:..."]
    -- }
    -- config_drift example: {
    --   "previous_hash": "sha256:abc",
    --   "current_hash": "sha256:def",
    --   "changed_fields": ["$.SecurityGroups", "$.IamInstanceProfile"],
    --   "drift_source": "manual_console_change"
    -- }

    detected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    acknowledged_at TIMESTAMPTZ,
    acknowledged_by UUID REFERENCES users(id),
    resolved_at TIMESTAMPTZ,
    resolved_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org ON anomalies(organisation_id);
CREATE INDEX idx_anomalies_unresolved ON anomalies(organisation_id, severity) WHERE resolved_at IS NULL;
CREATE INDEX idx_anomalies_details ON anomalies USING gin(details);

-- Alert rules with JSONB conditions
CREATE TABLE alert_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,

    -- Full rule configuration in JSONB
    rule_config JSONB NOT NULL,
    -- example: {
    --   "trigger": {
    --     "type": "cost_threshold",
    --     "metric": "daily_cost",
    --     "operator": ">",
    --     "threshold": 1000,
    --     "scope": {"cloud_account_id": "uuid"}
    --   },
    --   "notifications": [
    --     {"channel": "slack", "webhook_url": "https://hooks.slack.com/..."},
    --     {"channel": "email", "recipients": ["platform@acme.com"]}
    --   ],
    --   "cooldown_minutes": 60,
    --   "severity_override": "high"
    -- }

    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Audit log
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    actor_id UUID REFERENCES users(id),
    actor_type TEXT NOT NULL,
    action TEXT NOT NULL,
    resource_type TEXT NOT NULL,
    resource_id UUID,
    changes JSONB,
    -- example: {
    --   "before": {"name": "Old Policy Name", "is_active": true},
    --   "after": {"name": "New Policy Name", "is_active": true}
    -- }
    request_metadata JSONB DEFAULT '{}',
    -- example: {"ip": "1.2.3.4", "user_agent": "Mozilla/...", "api_key_prefix": "sk-abc1"}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_logs(organisation_id);
CREATE INDEX idx_audit_actor ON audit_logs(actor_id);
CREATE INDEX idx_audit_action ON audit_logs(action);
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 3 | organisations, users, organisation_memberships |
| Cloud Accounts & Resources | 2 | cloud_accounts, resources (JSONB absorbs tags, attributes, relationships) |
| Cost Management | 3 | cost_records, cost_centres, budgets |
| Policy & Compliance | 3 | policies, policy_evaluations, compliance_frameworks (JSONB absorbs controls, versions) |
| Anomalies & Alerts | 2 | anomalies, alert_rules |
| Audit | 1 | audit_logs |
| **Total** | **14** | vs. 28 in the normalised model -- JSONB absorbs ~14 tables |

---

## Key Design Decisions

1. **JSONB for provider-specific attributes** -- The `resources.attributes` column stores the full provider-specific attribute set (instance type, VPC, security groups for AWS; VM size, resource group for Azure; machine type, zone for GCP). This avoids provider-specific tables or a generic key-value attribute table.

2. **Inline relationships** -- Resource relationships are stored as a JSONB array in `resources.relationships` rather than a separate junction table. For a multi-cloud console, relationships are discovered per-sync and queried primarily from the resource detail view, making inline storage practical. GIN indexes enable containment queries.

3. **Tags as JSONB with GIN index** -- Tags are stored as `{"key": "value"}` JSONB. The `@>` containment operator with GIN indexes enables efficient tag-based filtering ("find all resources where team=platform") without a separate tags table.

4. **Compliance controls inline** -- Compliance framework controls are stored as a JSONB array within the `compliance_frameworks` table rather than a separate `compliance_controls` table. Frameworks have at most hundreds of controls, making this practical. Policy-to-control mappings live in `policies.config.compliance_mappings`.

5. **Policy version history inline** -- Rather than a separate `policy_versions` table, version metadata is stored as a JSONB array in `policies.version_history`. The current Rego source is always in `rego_source` for fast access; historical versions can be retrieved from the JSONB array or from git (since Rego files are code).

6. **Cost records: relational core, JSONB extensions** -- Core FOCUS fields used in aggregation queries (billed_cost, service_name, charge_period_start) are relational columns with standard indexes. Less-frequently-queried FOCUS fields and provider-specific billing dimensions go in `focus_extended` JSONB.

7. **Alert rules as JSONB** -- Alert rule conditions and notification channels are stored entirely in JSONB. This allows complex, nested rule definitions without a proliferation of condition/action tables, and new alert types require no schema changes.

8. **14 tables vs. 28** -- By using JSONB strategically, this model eliminates 14 tables from the normalised design (resource_tags, resource_configurations, resource_relationships, identity_providers, api_keys, compliance_controls, policy_versions, policy_control_mappings, compliance_scores, alert_notifications, cost_allocation_rules, resource_types, regions, cloud_providers). The trade-off is application-layer validation for JSONB structures.
