# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Multi-Cloud Management Console · Created: 2026-05-20

## Philosophy

This model treats the event store as the single source of truth. Every state change -- resource discovered, cost record ingested, policy evaluated, configuration drifted, user action performed -- is recorded as an immutable event in a single append-only table. Current state is derived by replaying or projecting events into materialised read models optimised for specific query patterns (CQRS).

Event sourcing is used by financial systems (ledgers), compliance platforms, and cloud audit infrastructure (AWS CloudTrail, Azure Activity Log, GCP Cloud Audit Logs) where reconstructing exact historical state is a regulatory requirement. The pattern guarantees a complete, tamper-evident audit trail by construction rather than as an afterthought.

This architecture excels when the platform must answer temporal questions ("what was the compliance posture on March 15?", "when did this resource first appear?", "show me all changes to this account in the last 7 days") and when AI models need rich event streams for anomaly detection training.

**Best for:** Platforms where full audit trail and temporal reconstruction are hard requirements, where AI/ML pipelines consume event streams, and where regulatory environments demand proof that no state was silently mutated.

**Trade-offs:**
- Pro: Complete, immutable audit trail by construction -- no separate audit logging needed
- Pro: Temporal queries are trivial: replay events to any point in time
- Pro: Perfect training data for ML anomaly detection (ordered event stream with context)
- Pro: Event replay enables rebuilding read models without data loss
- Pro: Natural fit for real-time streaming and alerting (events trigger immediately)
- Con: Read model complexity -- must maintain multiple projections for different query patterns
- Con: Event store grows very large; requires disciplined compaction/archival strategy
- Con: Eventually consistent read models (slight lag between write and read)
- Con: Debugging requires understanding event flow rather than inspecting a single table
- Con: Schema evolution of events requires careful versioning (upcasting)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS 1.3 (FinOps Foundation) | Cost billing events carry FOCUS columns as event payload; cost read model materialises FOCUS-formatted views |
| CIS Benchmarks | Compliance evaluation events record check results; compliance posture read model aggregates scores |
| ISO/IEC 27001:2022 | The event store IS the audit trail -- satisfies ISMS logging requirements natively |
| OPA/Rego | Policy evaluation decisions are events; policy source changes are events; full policy lifecycle is traceable |
| OCSF (Open Cybersecurity Schema Framework) | Security-related events follow OCSF category/class structure for interoperability |
| CloudEvents 1.0 (CNCF) | Event envelope format follows CloudEvents specification for source, type, subject, time |
| AsyncAPI 2.x | Event schemas documented as AsyncAPI channels for consumer integration |

---

## Event Store (Source of Truth)

```sql
-- The single immutable event store
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- CloudEvents envelope fields
    event_type TEXT NOT NULL,           -- e.g. 'resource.discovered', 'cost.ingested', 'policy.evaluated'
    source TEXT NOT NULL,               -- e.g. 'discovery/aws', 'billing/focus', 'policy-engine/opa'
    subject TEXT,                       -- the entity this event is about (resource ARN, account ID, etc.)
    
    -- Context
    organisation_id UUID NOT NULL,
    correlation_id UUID,               -- links related events in a workflow
    causation_id UUID,                 -- the event that caused this event
    
    -- Actor
    actor_id UUID,                     -- user or system that triggered this
    actor_type TEXT NOT NULL DEFAULT 'system', -- 'user', 'api_key', 'system', 'scheduler'
    
    -- Payload
    data JSONB NOT NULL,               -- event-specific payload (see examples below)
    metadata JSONB DEFAULT '{}',       -- envelope metadata (ip_address, user_agent, etc.)
    
    -- Versioning
    schema_version INT NOT NULL DEFAULT 1, -- for event upcasting
    
    -- Ordering
    sequence_number BIGINT GENERATED ALWAYS AS IDENTITY,
    occurred_at TIMESTAMPTZ NOT NULL,  -- when the event actually happened
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT now() -- when we stored it
) PARTITION BY RANGE (occurred_at);

-- Indexes for event replay and querying
CREATE INDEX idx_events_org_type ON events(organisation_id, event_type);
CREATE INDEX idx_events_subject ON events(subject) WHERE subject IS NOT NULL;
CREATE INDEX idx_events_correlation ON events(correlation_id) WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_events_sequence ON events(sequence_number);
CREATE INDEX idx_events_type_occurred ON events(event_type, occurred_at DESC);

-- Event type registry (documents all valid event types and their schemas)
CREATE TABLE event_type_registry (
    event_type TEXT PRIMARY KEY,
    category TEXT NOT NULL,             -- 'resource', 'cost', 'policy', 'identity', 'system'
    description TEXT NOT NULL,
    current_schema_version INT NOT NULL DEFAULT 1,
    json_schema JSONB NOT NULL,         -- JSON Schema for validating event.data
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Event Payload Examples

```sql
-- resource.discovered event
-- data: {
--   "resource_identifier": "arn:aws:ec2:us-east-1:123456789:instance/i-0abc123",
--   "cloud_provider": "aws",
--   "cloud_account_id": "123456789",
--   "resource_type": "aws:ec2:instance",
--   "region": "us-east-1",
--   "display_name": "web-server-01",
--   "tags": {"team": "platform", "env": "production"},
--   "configuration": { ... full config snapshot ... },
--   "config_hash": "sha256:abc123..."
-- }

-- resource.configuration_changed event (drift detection)
-- data: {
--   "resource_identifier": "arn:aws:ec2:us-east-1:123456789:instance/i-0abc123",
--   "previous_config_hash": "sha256:abc123...",
--   "new_config_hash": "sha256:def456...",
--   "changes": [
--     {"path": "$.SecurityGroups[0].GroupId", "old": "sg-old", "new": "sg-new"}
--   ]
-- }

-- cost.ingested event (FOCUS-aligned)
-- data: {
--   "billing_account_id": "123456789",
--   "charge_category": "Usage",
--   "service_name": "Amazon EC2",
--   "service_category": "Compute",
--   "resource_id": "arn:aws:ec2:us-east-1:123456789:instance/i-0abc123",
--   "billed_cost": 0.0464,
--   "effective_cost": 0.0348,
--   "billing_currency": "USD",
--   "usage_quantity": 1.0,
--   "usage_unit": "Hours",
--   "charge_period_start": "2026-05-19T00:00:00Z",
--   "charge_period_end": "2026-05-19T01:00:00Z"
-- }

-- policy.evaluated event
-- data: {
--   "policy_id": "uuid",
--   "policy_name": "s3-bucket-encryption-required",
--   "policy_version": 3,
--   "resource_identifier": "arn:aws:s3:::my-bucket",
--   "result": "fail",
--   "severity": "high",
--   "details": "S3 bucket lacks server-side encryption",
--   "remediation": "Enable AES-256 or AWS KMS encryption on the bucket",
--   "compliance_controls": ["cis-aws-v3:2.1.1"]
-- }

-- anomaly.detected event
-- data: {
--   "anomaly_type": "cost_spike",
--   "severity": "high",
--   "resource_identifier": "arn:aws:ec2:us-east-1:123456789:instance/i-0abc123",
--   "metric_name": "daily_cost",
--   "expected_value": 12.50,
--   "actual_value": 145.00,
--   "deviation_percentage": 1060.0,
--   "detection_model": "prophet_v2"
-- }
```

---

## Command Handlers (Write Side)

```sql
-- Commands represent intent; they are validated then produce events
-- Commands themselves are optionally persisted for debugging

CREATE TABLE command_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    command_type TEXT NOT NULL,          -- 'ConnectCloudAccount', 'CreatePolicy', 'TriggerScan'
    organisation_id UUID NOT NULL,
    actor_id UUID,
    actor_type TEXT NOT NULL,
    payload JSONB NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'accepted', 'rejected', 'failed')),
    rejection_reason TEXT,
    events_produced UUID[],             -- array of event IDs this command produced
    received_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at TIMESTAMPTZ
);

CREATE INDEX idx_command_log_org ON command_log(organisation_id);
CREATE INDEX idx_command_log_status ON command_log(status) WHERE status = 'pending';
```

---

## Read Models (Query Side -- Materialised Projections)

```sql
-- These tables are DERIVED from the event store and can be rebuilt at any time.
-- They are optimised for specific query patterns.

-- ===== PROJECTION: Current Resource State =====
CREATE TABLE rm_resources (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    cloud_provider TEXT NOT NULL,
    cloud_account_identifier TEXT NOT NULL,
    resource_identifier TEXT NOT NULL UNIQUE,
    resource_type TEXT NOT NULL,
    service_category TEXT NOT NULL,
    region TEXT,
    display_name TEXT,
    status TEXT NOT NULL DEFAULT 'active',
    tags JSONB DEFAULT '{}',
    current_config_hash TEXT,
    first_discovered_at TIMESTAMPTZ NOT NULL,
    last_seen_at TIMESTAMPTZ NOT NULL,
    last_event_id UUID NOT NULL,        -- last event that updated this projection
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_resources_org ON rm_resources(organisation_id);
CREATE INDEX idx_rm_resources_type ON rm_resources(resource_type);
CREATE INDEX idx_rm_resources_tags ON rm_resources USING gin(tags);
CREATE INDEX idx_rm_resources_status ON rm_resources(status);

-- ===== PROJECTION: Current Cost Summary (daily aggregates) =====
CREATE TABLE rm_cost_daily (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    cloud_account_identifier TEXT NOT NULL,
    date DATE NOT NULL,
    service_name TEXT NOT NULL,
    service_category TEXT NOT NULL,
    resource_identifier TEXT,
    billed_cost_total NUMERIC(14, 4) NOT NULL DEFAULT 0,
    effective_cost_total NUMERIC(14, 4) NOT NULL DEFAULT 0,
    usage_quantity_total NUMERIC(14, 4),
    record_count INT NOT NULL DEFAULT 0,
    billing_currency TEXT NOT NULL DEFAULT 'USD',
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, cloud_account_identifier, date, service_name, COALESCE(resource_identifier, ''))
);

CREATE INDEX idx_rm_cost_daily_org_date ON rm_cost_daily(organisation_id, date DESC);
CREATE INDEX idx_rm_cost_daily_service ON rm_cost_daily(service_category, service_name);

-- ===== PROJECTION: Current Compliance Posture =====
CREATE TABLE rm_compliance_posture (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    resource_identifier TEXT NOT NULL,
    policy_id UUID NOT NULL,
    policy_name TEXT NOT NULL,
    result TEXT NOT NULL,                -- 'pass', 'fail', 'error'
    severity TEXT NOT NULL,
    details TEXT,
    compliance_controls TEXT[],
    last_evaluated_at TIMESTAMPTZ NOT NULL,
    last_event_id UUID NOT NULL,
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, resource_identifier, policy_id)
);

CREATE INDEX idx_rm_compliance_org ON rm_compliance_posture(organisation_id);
CREATE INDEX idx_rm_compliance_result ON rm_compliance_posture(result) WHERE result = 'fail';
CREATE INDEX idx_rm_compliance_severity ON rm_compliance_posture(severity) WHERE result = 'fail';

-- ===== PROJECTION: Compliance Scores (aggregate) =====
CREATE TABLE rm_compliance_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    cloud_account_identifier TEXT,
    framework_code TEXT NOT NULL,
    total_checks INT NOT NULL DEFAULT 0,
    passing_checks INT NOT NULL DEFAULT 0,
    failing_checks INT NOT NULL DEFAULT 0,
    score_percentage NUMERIC(5, 2) NOT NULL DEFAULT 0,
    computed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_event_sequence BIGINT NOT NULL,
    UNIQUE (organisation_id, COALESCE(cloud_account_identifier, ''), framework_code)
);

-- ===== PROJECTION: Active Anomalies =====
CREATE TABLE rm_active_anomalies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    anomaly_type TEXT NOT NULL,
    severity TEXT NOT NULL,
    title TEXT NOT NULL,
    resource_identifier TEXT,
    cloud_account_identifier TEXT,
    metric_name TEXT,
    expected_value NUMERIC,
    actual_value NUMERIC,
    deviation_percentage NUMERIC,
    detected_at TIMESTAMPTZ NOT NULL,
    acknowledged_at TIMESTAMPTZ,
    acknowledged_by UUID,
    resolved_at TIMESTAMPTZ,
    last_event_id UUID NOT NULL,
    last_event_sequence BIGINT NOT NULL
);

CREATE INDEX idx_rm_anomalies_org ON rm_active_anomalies(organisation_id);
CREATE INDEX idx_rm_anomalies_unresolved ON rm_active_anomalies(organisation_id, severity) WHERE resolved_at IS NULL;

-- ===== PROJECTION: Organisation & User State =====
CREATE TABLE rm_organisations (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    settings JSONB DEFAULT '{}',
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rm_users (
    id UUID PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT true,
    organisations JSONB DEFAULT '[]',  -- [{org_id, role, org_name}]
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ===== PROJECTION: Cloud Accounts =====
CREATE TABLE rm_cloud_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    cloud_provider TEXT NOT NULL,
    account_identifier TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    last_sync_at TIMESTAMPTZ,
    resource_count INT NOT NULL DEFAULT 0,
    monthly_cost NUMERIC(14, 2) NOT NULL DEFAULT 0,
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ===== PROJECTION: Policies =====
CREATE TABLE rm_policies (
    id UUID PRIMARY KEY,
    organisation_id UUID,
    name TEXT NOT NULL,
    category TEXT NOT NULL,
    current_version INT NOT NULL DEFAULT 1,
    current_rego_source TEXT,
    target_providers TEXT[],
    is_active BOOLEAN NOT NULL DEFAULT true,
    last_event_sequence BIGINT NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Projection Checkpoints & Rebuild

```sql
-- Track which events each projection has processed
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,   -- 'rm_resources', 'rm_cost_daily', etc.
    last_processed_sequence BIGINT NOT NULL DEFAULT 0,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    status TEXT NOT NULL DEFAULT 'running' CHECK (status IN ('running', 'rebuilding', 'paused', 'error')),
    error_message TEXT,
    events_per_second NUMERIC(10, 2),   -- processing rate
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Snapshots for expensive projections (avoid full replay)
CREATE TABLE projection_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    projection_name TEXT NOT NULL,
    snapshot_sequence BIGINT NOT NULL,  -- event sequence at snapshot time
    snapshot_data JSONB NOT NULL,       -- serialised projection state
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_snapshots_name ON projection_snapshots(projection_name, snapshot_sequence DESC);
```

---

## Temporal Query Examples

```sql
-- "What resources existed in account X on March 15, 2026?"
-- Replay resource.discovered and resource.deleted events up to that date:
SELECT DISTINCT (data->>'resource_identifier') AS resource_id
FROM events
WHERE organisation_id = :org_id
  AND event_type IN ('resource.discovered', 'resource.deleted')
  AND (data->>'cloud_account_id') = :account_id
  AND occurred_at <= '2026-03-15T23:59:59Z'
GROUP BY data->>'resource_identifier'
HAVING COUNT(*) FILTER (WHERE event_type = 'resource.discovered') >
       COUNT(*) FILTER (WHERE event_type = 'resource.deleted');

-- "What was the compliance score for CIS-AWS on a given date?"
-- Replay policy.evaluated events up to that point:
SELECT
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE (data->>'result') = 'pass') AS passing,
    ROUND(100.0 * COUNT(*) FILTER (WHERE (data->>'result') = 'pass') / COUNT(*), 2) AS score
FROM (
    SELECT DISTINCT ON (data->>'resource_identifier', data->>'policy_id')
        data
    FROM events
    WHERE organisation_id = :org_id
      AND event_type = 'policy.evaluated'
      AND occurred_at <= '2026-03-15T23:59:59Z'
      AND data->'compliance_controls' ?| ARRAY['cis-aws-v3:*']
    ORDER BY data->>'resource_identifier', data->>'policy_id', occurred_at DESC
) latest_evals;

-- "Show all changes to a specific resource in the last 7 days"
SELECT event_type, occurred_at, actor_id, data
FROM events
WHERE subject = :resource_arn
  AND occurred_at >= now() - INTERVAL '7 days'
ORDER BY sequence_number ASC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (source of truth) | 2 | events, event_type_registry |
| Command Side | 1 | command_log |
| Read Model: Resources | 1 | rm_resources |
| Read Model: Cost | 1 | rm_cost_daily |
| Read Model: Compliance | 2 | rm_compliance_posture, rm_compliance_scores |
| Read Model: Anomalies | 1 | rm_active_anomalies |
| Read Model: Identity | 2 | rm_organisations, rm_users |
| Read Model: Cloud Accounts | 1 | rm_cloud_accounts |
| Read Model: Policies | 1 | rm_policies |
| Infrastructure | 2 | projection_checkpoints, projection_snapshots |
| **Total** | **14** | Plus the event store handles what would be 10+ tables in normalised model |

---

## Key Design Decisions

1. **Single event table as source of truth** -- All state changes across all domains (resources, costs, policies, identity) flow into one append-only `events` table. This eliminates the need for separate audit logging -- the event store IS the audit log.

2. **CloudEvents-aligned envelope** -- Events follow the CloudEvents 1.0 specification (event_type, source, subject, time) enabling interoperability with cloud-native event routers (AWS EventBridge, Azure Event Grid, GCP Pub/Sub).

3. **Schema-versioned events** -- Each event carries a `schema_version` field. When event schemas evolve, upcasters transform old events to the current schema during replay, avoiding destructive migrations.

4. **Projection checkpoints** -- Each read model tracks its `last_processed_sequence`. On startup or after a failure, projections resume from their checkpoint rather than replaying from zero. Periodic snapshots accelerate cold-start rebuilds.

5. **FOCUS columns as event payload** -- Cost events carry the full FOCUS 1.3 column set in their `data` field. The cost projection aggregates these into daily summaries. Raw FOCUS data is preserved in the event store for reprocessing if the projection logic changes.

6. **Correlation chains** -- `correlation_id` links events in a workflow (e.g., scan triggered -> resources discovered -> policies evaluated -> anomalies detected). This enables end-to-end tracing of multi-step operations.

7. **Read models are disposable** -- Every `rm_*` table can be dropped and rebuilt from the event store. This makes schema evolution of read models zero-risk: deploy a new projection, let it catch up, then swap traffic.

8. **Natural ML training data** -- The ordered event stream with full context (actor, timestamp, payload) is directly consumable by ML pipelines for anomaly detection without ETL transformation.
