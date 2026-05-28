# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Multi-Cloud Management Console · Created: 2026-05-20

## Philosophy

This model combines a relational foundation for structured operational data (organisations, users, costs, policies) with a property graph layer for cloud resource inventory and dependency mapping. The graph layer uses PostgreSQL tables (`graph_nodes` and `graph_edges`) with JSONB properties to model the inherently graph-shaped nature of cloud infrastructure: instances connect to load balancers, which route to security groups, which reference VPCs, which peer across accounts and providers.

Wiz (acquired by Google for $32B) demonstrated that a Security Graph -- mapping resources, identities, vulnerabilities, and misconfigurations as a traversable graph -- is the most powerful model for cloud security posture management. Neo4j has been used to map AWS infrastructure dependency graphs. The research materials for this project explicitly identify "cross-cloud resource relationship mapping using graph AI" as a key AI-native opportunity and note that "dependency graphs across providers are absent in all surveyed tools."

This architecture is ideal when the platform's core value proposition centres on understanding relationships and dependencies across cloud providers -- answering questions like "what is the blast radius if this security group is compromised?", "which resources are reachable from the internet?", and "show me all cross-account dependencies."

**Best for:** Platforms where cross-cloud resource dependency mapping, blast-radius analysis, and relationship-driven security posture management are primary value propositions.

**Trade-offs:**
- Pro: Natural representation of cloud infrastructure topology -- resources and their relationships are first-class entities
- Pro: Multi-hop traversal queries (blast radius, reachability) are efficient with recursive CTEs or graph extensions
- Pro: Shadow IT and orphan resource detection via graph connectivity analysis
- Pro: AI/ML graph algorithms (PageRank for criticality, community detection for blast radius) apply directly
- Pro: Cross-provider dependency mapping is a differentiating feature no competitor fully delivers
- Con: Graph queries (recursive CTEs) are more complex to write and optimise than standard SQL
- Con: Dual-model (relational + graph) increases cognitive load for developers
- Con: PostgreSQL-based graphs are less performant than dedicated graph databases (Neo4j) for deep traversals
- Con: Graph data quality depends on relationship discovery accuracy -- incorrect edges create misleading results
- Con: More complex data ingestion pipeline (must extract relationships from cloud API responses)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FOCUS 1.3 (FinOps Foundation) | Cost tables use FOCUS columns; graph nodes are annotated with cost data for "cost by dependency chain" queries |
| CIS Benchmarks | Compliance evaluations stored relationally; graph enables "which resources are affected by this failing control?" traversal |
| ISO/IEC 27001:2022 | Graph-based blast radius analysis supports ISMS risk assessment requirements |
| OPA/Rego | Policy evaluations query graph context (e.g., "is this resource reachable from the internet?" requires graph traversal as OPA input) |
| OCSF | Security events include graph context (source/target nodes) for correlation |
| Wiz Security Graph | Node/edge structure inspired by Wiz's resource-identity-vulnerability graph model |
| ISO 3166-1/2 | Geographic regions modelled as graph nodes for data residency traversal |

---

## Core Platform Tables (Relational)

```sql
-- Standard relational tables for identity, tenancy, and configuration
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    settings JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL,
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
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, user_id)
);

CREATE INDEX idx_org_memberships_org ON organisation_memberships(organisation_id);
CREATE INDEX idx_org_memberships_user ON organisation_memberships(user_id);

CREATE TABLE cloud_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cloud_provider TEXT NOT NULL CHECK (cloud_provider IN ('aws', 'azure', 'gcp')),
    account_identifier TEXT NOT NULL,
    display_name TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending',
    credential_config JSONB NOT NULL,
    last_sync_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, cloud_provider, account_identifier)
);

CREATE INDEX idx_cloud_accounts_org ON cloud_accounts(organisation_id);
```

---

## Graph Layer: Nodes & Edges

```sql
-- =====================================================
-- PROPERTY GRAPH LAYER
-- Models cloud resources and their relationships as a
-- traversable graph within PostgreSQL.
-- =====================================================

-- Node types enum
CREATE TABLE graph_node_types (
    type_code TEXT PRIMARY KEY,          -- 'compute:instance', 'network:vpc', 'identity:role', 'region', 'account'
    category TEXT NOT NULL,              -- 'compute', 'storage', 'network', 'identity', 'database', 'infrastructure'
    display_name TEXT NOT NULL,
    icon TEXT,                           -- for UI rendering
    cloud_provider TEXT                  -- NULL for cross-provider types (e.g., 'region')
);

INSERT INTO graph_node_types (type_code, category, display_name, cloud_provider) VALUES
    ('compute:instance', 'compute', 'Compute Instance', NULL),
    ('compute:container', 'compute', 'Container / Pod', NULL),
    ('compute:function', 'compute', 'Serverless Function', NULL),
    ('storage:bucket', 'storage', 'Object Storage Bucket', NULL),
    ('storage:disk', 'storage', 'Block Storage Disk', NULL),
    ('database:instance', 'database', 'Database Instance', NULL),
    ('network:vpc', 'network', 'Virtual Network / VPC', NULL),
    ('network:subnet', 'network', 'Subnet', NULL),
    ('network:security_group', 'network', 'Security Group / NSG', NULL),
    ('network:load_balancer', 'network', 'Load Balancer', NULL),
    ('network:dns_zone', 'network', 'DNS Zone', NULL),
    ('network:public_ip', 'network', 'Public IP Address', NULL),
    ('identity:role', 'identity', 'IAM Role / Service Principal', NULL),
    ('identity:policy', 'identity', 'IAM Policy', NULL),
    ('identity:user', 'identity', 'IAM User / Service Account', NULL),
    ('infrastructure:region', 'infrastructure', 'Cloud Region', NULL),
    ('infrastructure:account', 'infrastructure', 'Cloud Account', NULL),
    ('infrastructure:resource_group', 'infrastructure', 'Resource Group', 'azure');

-- Graph nodes (one row per cloud resource)
CREATE TABLE graph_nodes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    cloud_account_id UUID REFERENCES cloud_accounts(id) ON DELETE CASCADE,
    node_type TEXT NOT NULL REFERENCES graph_node_types(type_code),
    cloud_provider TEXT NOT NULL,
    resource_identifier TEXT NOT NULL,    -- ARN / Azure Resource ID / GCP self_link
    display_name TEXT,
    region TEXT,
    status TEXT NOT NULL DEFAULT 'active',

    -- FOCUS-aligned service categorisation
    service_name TEXT,
    service_category TEXT,

    -- Node properties (provider-specific attributes)
    properties JSONB NOT NULL DEFAULT '{}',
    -- AWS EC2 example: {
    --   "instance_type": "m5.xlarge",
    --   "ami_id": "ami-0abc123",
    --   "platform": "linux",
    --   "private_ip": "10.0.1.50",
    --   "public_ip": "54.123.45.67"
    -- }

    -- Tags
    tags JSONB NOT NULL DEFAULT '{}',

    -- Configuration for drift detection
    config_hash TEXT,

    -- Cost annotation (updated from cost pipeline)
    monthly_cost NUMERIC(14, 4),
    daily_cost NUMERIC(14, 4),
    cost_updated_at TIMESTAMPTZ,

    -- Compliance annotation (updated from policy pipeline)
    compliance_status TEXT DEFAULT 'unknown' CHECK (compliance_status IN ('compliant', 'non_compliant', 'unknown', 'error')),
    failing_policy_count INT NOT NULL DEFAULT 0,
    critical_findings INT NOT NULL DEFAULT 0,
    compliance_updated_at TIMESTAMPTZ,

    -- Risk score (computed by graph algorithms)
    risk_score NUMERIC(5, 2),            -- 0-100, higher = more risk
    blast_radius INT,                    -- count of reachable dependent nodes
    risk_computed_at TIMESTAMPTZ,

    -- Lifecycle
    discovered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, resource_identifier)
);

CREATE INDEX idx_gn_org ON graph_nodes(organisation_id);
CREATE INDEX idx_gn_account ON graph_nodes(cloud_account_id);
CREATE INDEX idx_gn_type ON graph_nodes(node_type);
CREATE INDEX idx_gn_provider ON graph_nodes(cloud_provider);
CREATE INDEX idx_gn_identifier ON graph_nodes(resource_identifier);
CREATE INDEX idx_gn_status ON graph_nodes(status);
CREATE INDEX idx_gn_tags ON graph_nodes USING gin(tags);
CREATE INDEX idx_gn_properties ON graph_nodes USING gin(properties);
CREATE INDEX idx_gn_compliance ON graph_nodes(compliance_status) WHERE compliance_status = 'non_compliant';
CREATE INDEX idx_gn_risk ON graph_nodes(risk_score DESC NULLS LAST);

-- Edge types enum
CREATE TABLE graph_edge_types (
    type_code TEXT PRIMARY KEY,
    display_name TEXT NOT NULL,
    description TEXT,
    is_directional BOOLEAN NOT NULL DEFAULT true,
    category TEXT NOT NULL              -- 'network', 'identity', 'dependency', 'containment', 'data_flow'
);

INSERT INTO graph_edge_types (type_code, display_name, is_directional, category) VALUES
    ('routes_to', 'Routes To', true, 'network'),
    ('load_balances', 'Load Balances', true, 'network'),
    ('peers_with', 'Peers With', false, 'network'),
    ('allows_traffic_from', 'Allows Traffic From', true, 'network'),
    ('exposes_to_internet', 'Exposed to Internet', true, 'network'),
    ('contains', 'Contains', true, 'containment'),
    ('member_of', 'Member Of', true, 'containment'),
    ('deployed_in', 'Deployed In', true, 'containment'),
    ('attached_to', 'Attached To', true, 'dependency'),
    ('depends_on', 'Depends On', true, 'dependency'),
    ('backed_by', 'Backed By', true, 'dependency'),
    ('replicates_to', 'Replicates To', true, 'data_flow'),
    ('reads_from', 'Reads From', true, 'data_flow'),
    ('writes_to', 'Writes To', true, 'data_flow'),
    ('can_assume', 'Can Assume', true, 'identity'),
    ('has_permission', 'Has Permission', true, 'identity'),
    ('authenticates_via', 'Authenticates Via', true, 'identity'),
    ('encrypts_with', 'Encrypts With', true, 'dependency'),
    ('monitors', 'Monitors', true, 'dependency'),
    ('backs_up', 'Backs Up', true, 'data_flow');

-- Graph edges (relationships between nodes)
CREATE TABLE graph_edges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id) ON DELETE CASCADE,
    source_node_id UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type TEXT NOT NULL REFERENCES graph_edge_types(type_code),

    -- Edge properties
    properties JSONB NOT NULL DEFAULT '{}',
    -- network example: {"port": 443, "protocol": "tcp", "cidr": "0.0.0.0/0"}
    -- identity example: {"permissions": ["s3:GetObject", "s3:PutObject"], "condition": {"IpAddress": {"aws:SourceIp": "10.0.0.0/8"}}}
    -- dependency example: {"mount_point": "/dev/sda1", "iops": 3000}

    -- Edge weight for graph algorithms
    weight NUMERIC(8, 4) DEFAULT 1.0,

    -- Cross-provider edge flag
    is_cross_provider BOOLEAN NOT NULL DEFAULT false,
    is_cross_account BOOLEAN NOT NULL DEFAULT false,

    discovered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source_node_id, target_node_id, edge_type)
);

CREATE INDEX idx_ge_org ON graph_edges(organisation_id);
CREATE INDEX idx_ge_source ON graph_edges(source_node_id);
CREATE INDEX idx_ge_target ON graph_edges(target_node_id);
CREATE INDEX idx_ge_type ON graph_edges(edge_type);
CREATE INDEX idx_ge_cross_provider ON graph_edges(is_cross_provider) WHERE is_cross_provider = true;
CREATE INDEX idx_ge_cross_account ON graph_edges(is_cross_account) WHERE is_cross_account = true;
CREATE INDEX idx_ge_properties ON graph_edges USING gin(properties);
```

---

## Graph Query Examples

```sql
-- =====================================================
-- BLAST RADIUS: What resources are affected if this
-- security group is compromised? (recursive CTE)
-- =====================================================
WITH RECURSIVE blast_radius AS (
    -- Start from the compromised node
    SELECT
        gn.id,
        gn.resource_identifier,
        gn.node_type,
        gn.display_name,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    WHERE gn.resource_identifier = :security_group_arn

    UNION ALL

    -- Traverse outgoing edges
    SELECT
        target.id,
        target.resource_identifier,
        target.node_type,
        target.display_name,
        br.depth + 1,
        br.path || target.id
    FROM blast_radius br
    JOIN graph_edges ge ON ge.source_node_id = br.id
    JOIN graph_nodes target ON target.id = ge.target_node_id
    WHERE target.id != ALL(br.path)  -- prevent cycles
      AND br.depth < 10              -- limit traversal depth
      AND target.deleted_at IS NULL
)
SELECT
    depth,
    node_type,
    resource_identifier,
    display_name
FROM blast_radius
ORDER BY depth, node_type;

-- =====================================================
-- INTERNET EXPOSURE: Find all resources reachable from
-- the internet (traverse from public IPs inward)
-- =====================================================
WITH RECURSIVE internet_path AS (
    SELECT
        gn.id,
        gn.resource_identifier,
        gn.node_type,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    JOIN graph_edges ge ON ge.target_node_id = gn.id
    WHERE gn.organisation_id = :org_id
      AND ge.edge_type = 'exposes_to_internet'
      AND gn.deleted_at IS NULL

    UNION ALL

    SELECT
        target.id,
        target.resource_identifier,
        target.node_type,
        ip.depth + 1,
        ip.path || target.id
    FROM internet_path ip
    JOIN graph_edges ge ON ge.source_node_id = ip.id
    JOIN graph_nodes target ON target.id = ge.target_node_id
    WHERE target.id != ALL(ip.path)
      AND ip.depth < 8
      AND target.deleted_at IS NULL
      AND ge.edge_type IN ('routes_to', 'load_balances', 'allows_traffic_from')
)
SELECT DISTINCT ON (resource_identifier)
    depth,
    node_type,
    resource_identifier
FROM internet_path
ORDER BY resource_identifier, depth;

-- =====================================================
-- CROSS-PROVIDER DEPENDENCIES: Find all edges that
-- span cloud provider boundaries
-- =====================================================
SELECT
    src.cloud_provider AS source_provider,
    src.resource_identifier AS source_resource,
    ge.edge_type,
    tgt.cloud_provider AS target_provider,
    tgt.resource_identifier AS target_resource,
    ge.properties
FROM graph_edges ge
JOIN graph_nodes src ON src.id = ge.source_node_id
JOIN graph_nodes tgt ON tgt.id = ge.target_node_id
WHERE ge.organisation_id = :org_id
  AND ge.is_cross_provider = true
  AND ge.deleted_at IS NULL
ORDER BY src.cloud_provider, tgt.cloud_provider;

-- =====================================================
-- ORPHAN DETECTION: Find resources with no incoming or
-- outgoing edges (potential shadow IT or abandoned resources)
-- =====================================================
SELECT
    gn.id,
    gn.cloud_provider,
    gn.node_type,
    gn.resource_identifier,
    gn.display_name,
    gn.monthly_cost,
    gn.discovered_at
FROM graph_nodes gn
LEFT JOIN graph_edges ge_out ON ge_out.source_node_id = gn.id AND ge_out.deleted_at IS NULL
LEFT JOIN graph_edges ge_in ON ge_in.target_node_id = gn.id AND ge_in.deleted_at IS NULL
WHERE gn.organisation_id = :org_id
  AND gn.deleted_at IS NULL
  AND gn.node_type NOT IN ('infrastructure:region', 'infrastructure:account')
  AND ge_out.id IS NULL
  AND ge_in.id IS NULL
ORDER BY gn.monthly_cost DESC NULLS LAST;

-- =====================================================
-- CRITICAL PATH: Resources with highest blast radius
-- (graph centrality approximation)
-- =====================================================
SELECT
    gn.id,
    gn.resource_identifier,
    gn.node_type,
    gn.cloud_provider,
    gn.risk_score,
    gn.blast_radius,
    gn.monthly_cost,
    gn.compliance_status,
    COUNT(DISTINCT ge_in.id) AS incoming_edges,
    COUNT(DISTINCT ge_out.id) AS outgoing_edges
FROM graph_nodes gn
LEFT JOIN graph_edges ge_in ON ge_in.target_node_id = gn.id AND ge_in.deleted_at IS NULL
LEFT JOIN graph_edges ge_out ON ge_out.source_node_id = gn.id AND ge_out.deleted_at IS NULL
WHERE gn.organisation_id = :org_id
  AND gn.deleted_at IS NULL
GROUP BY gn.id
ORDER BY (COUNT(DISTINCT ge_in.id) + COUNT(DISTINCT ge_out.id)) DESC
LIMIT 50;
```

---

## Cost Management (Relational)

```sql
-- Standard FOCUS-aligned cost records (same as normalised model)
CREATE TABLE cost_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    cloud_account_id UUID NOT NULL REFERENCES cloud_accounts(id),
    graph_node_id UUID REFERENCES graph_nodes(id), -- link cost to graph node

    -- FOCUS core columns
    charge_category TEXT NOT NULL,
    service_name TEXT NOT NULL,
    service_category TEXT,
    billed_cost NUMERIC(20, 10) NOT NULL,
    effective_cost NUMERIC(20, 10),
    billing_currency TEXT NOT NULL DEFAULT 'USD',
    resource_identifier TEXT,
    usage_quantity NUMERIC(20, 10),
    usage_unit TEXT,
    charge_period_start TIMESTAMPTZ NOT NULL,
    charge_period_end TIMESTAMPTZ NOT NULL,
    extended_attributes JSONB DEFAULT '{}',

    ingested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (charge_period_start);

CREATE INDEX idx_cost_org ON cost_records(organisation_id);
CREATE INDEX idx_cost_account ON cost_records(cloud_account_id);
CREATE INDEX idx_cost_node ON cost_records(graph_node_id);
CREATE INDEX idx_cost_period ON cost_records(charge_period_start, charge_period_end);
CREATE INDEX idx_cost_service ON cost_records(service_category, service_name);
```

---

## Policy & Compliance (Relational)

```sql
CREATE TABLE policies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
    name TEXT NOT NULL,
    description TEXT,
    category TEXT NOT NULL,
    severity TEXT NOT NULL,
    rego_source TEXT NOT NULL,
    rego_version INT NOT NULL DEFAULT 1,
    target_node_types TEXT[],            -- graph node types this policy evaluates
    target_providers TEXT[] DEFAULT '{aws,azure,gcp}',
    is_built_in BOOLEAN NOT NULL DEFAULT false,
    is_active BOOLEAN NOT NULL DEFAULT true,
    compliance_mappings JSONB DEFAULT '[]',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_policies_org ON policies(organisation_id);

-- Policy evaluations linked to graph nodes
CREATE TABLE policy_evaluations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    policy_id UUID NOT NULL REFERENCES policies(id),
    graph_node_id UUID NOT NULL REFERENCES graph_nodes(id),
    result TEXT NOT NULL CHECK (result IN ('pass', 'fail', 'error', 'skip')),
    severity TEXT NOT NULL,
    details TEXT,
    remediation_suggestion TEXT,
    graph_context JSONB DEFAULT '{}',
    -- example: {
    --   "internet_reachable": true,
    --   "blast_radius": 47,
    --   "connected_identities": ["arn:aws:iam::123:role/admin"],
    --   "data_stores_downstream": 3
    -- }
    evaluated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at TIMESTAMPTZ
) PARTITION BY RANGE (evaluated_at);

CREATE INDEX idx_pe_org ON policy_evaluations(organisation_id);
CREATE INDEX idx_pe_node ON policy_evaluations(graph_node_id);
CREATE INDEX idx_pe_result ON policy_evaluations(result) WHERE result = 'fail';
```

---

## Graph Analytics Results

```sql
-- Precomputed graph analytics (updated by background jobs)
CREATE TABLE graph_analytics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    analysis_type TEXT NOT NULL CHECK (analysis_type IN (
        'blast_radius', 'internet_exposure', 'critical_path',
        'orphan_detection', 'cross_provider_deps', 'community_detection'
    )),
    computed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    node_count INT NOT NULL,
    edge_count INT NOT NULL,
    results JSONB NOT NULL,
    -- blast_radius example: {
    --   "high_risk_nodes": [
    --     {"node_id": "uuid", "resource": "arn:...", "blast_radius": 147, "risk_score": 92.5}
    --   ],
    --   "average_blast_radius": 23.4,
    --   "max_blast_radius": 147
    -- }
    -- orphan_detection example: {
    --   "orphan_nodes": [
    --     {"node_id": "uuid", "resource": "arn:...", "monthly_cost": 45.00, "age_days": 90}
    --   ],
    --   "total_orphan_cost": 1234.56
    -- }
    computation_duration_ms INT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ga_org ON graph_analytics(organisation_id);
CREATE INDEX idx_ga_type ON graph_analytics(analysis_type, computed_at DESC);
```

---

## Anomalies & Audit (Relational)

```sql
CREATE TABLE anomalies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    graph_node_id UUID REFERENCES graph_nodes(id),
    cloud_account_id UUID REFERENCES cloud_accounts(id),
    anomaly_type TEXT NOT NULL,
    severity TEXT NOT NULL,
    title TEXT NOT NULL,
    details JSONB NOT NULL DEFAULT '{}',
    detected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    acknowledged_at TIMESTAMPTZ,
    resolved_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomalies_org ON anomalies(organisation_id);
CREATE INDEX idx_anomalies_node ON anomalies(graph_node_id);
CREATE INDEX idx_anomalies_unresolved ON anomalies(organisation_id, severity) WHERE resolved_at IS NULL;

CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    actor_id UUID REFERENCES users(id),
    actor_type TEXT NOT NULL,
    action TEXT NOT NULL,
    resource_type TEXT NOT NULL,
    resource_id UUID,
    details JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_logs(organisation_id);
CREATE INDEX idx_audit_action ON audit_logs(action);
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Platform | 4 | organisations, users, memberships, cloud_accounts |
| Graph Layer | 4 | graph_node_types, graph_nodes, graph_edge_types, graph_edges |
| Graph Analytics | 1 | graph_analytics (precomputed results) |
| Cost Management | 1 | cost_records (FOCUS-aligned, linked to graph nodes) |
| Policy & Compliance | 2 | policies, policy_evaluations (linked to graph nodes) |
| Anomalies & Audit | 2 | anomalies, audit_logs |
| **Total** | **14** | Graph layer replaces resources + relationships tables; cost/compliance reference graph nodes |

---

## Key Design Decisions

1. **Graph nodes as the resource model** -- Instead of a separate `resources` table, `graph_nodes` IS the resource inventory. Every discovered cloud resource becomes a node with typed properties. This eliminates the impedance mismatch between a relational resource table and a separate relationship model.

2. **Typed edges with properties** -- `graph_edge_types` provides a controlled vocabulary of relationship types (routes_to, depends_on, can_assume, exposes_to_internet). Edge properties carry relationship-specific metadata (port numbers, CIDR ranges, IAM permissions) enabling security-aware traversal.

3. **Cross-provider and cross-account flags** -- Boolean flags on edges (`is_cross_provider`, `is_cross_account`) enable fast identification of the most architecturally significant relationships without traversal queries.

4. **Cost and compliance annotations on nodes** -- `graph_nodes` carries `monthly_cost`, `compliance_status`, `risk_score`, and `blast_radius` as denormalised attributes updated by background pipelines. This enables single-query resource views that combine inventory, cost, compliance, and risk data.

5. **Policy evaluations include graph context** -- `policy_evaluations.graph_context` stores traversal-derived context (internet reachability, blast radius, connected identities) at evaluation time. This enriches compliance findings with relationship-aware risk data that static evaluations miss.

6. **Precomputed graph analytics** -- The `graph_analytics` table stores results of expensive graph computations (blast radius calculation, community detection, orphan analysis) run by background jobs. The UI reads precomputed results rather than running recursive CTEs on every page load.

7. **PostgreSQL-native graph** -- Using PostgreSQL tables and recursive CTEs rather than a dedicated graph database (Neo4j) keeps the operational stack simple -- one database engine, one backup strategy, one scaling model. For organisations needing sub-millisecond deep traversals, graph_nodes/graph_edges can be replicated to Neo4j as a read replica.

8. **Internet exposure as first-class edge type** -- `exposes_to_internet` is an explicit edge type rather than a computed attribute. This makes internet-reachability queries start from a known set of edges rather than inferring exposure from security group rules, simplifying the most critical security query pattern.
