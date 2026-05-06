# Standards & API Reference

> Project: Multi-Cloud Management Console · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 27001:2022 — Information Security Management Systems**
URL: https://www.iso.org/standard/82875.html
The primary ISMS standard that enterprise buyers require multi-cloud management consoles to support as a compliance target. A management console must be able to surface evidence of controls across cloud accounts for ISO 27001 audits.

**ISO/IEC 27017:2015 — Code of Practice for Information Security Controls Based on ISO/IEC 27002 for Cloud Services**
URL: https://www.iso.org/standard/43757.html
Cloud-specific extension of ISO 27001 adopted by AWS, Azure, and GCP. A multi-cloud management console must map control evidence to 27017 requirements, including shared responsibility model documentation and cloud-specific access controls. AWS, Google Cloud, and Azure are all 27017-certified.

**ISO/IEC 27018:2019 — Code of Practice for Protection of Personally Identifiable Information (PII) in Public Clouds**
URL: https://www.iso.org/standard/76559.html
Governs PII handling by cloud service providers. Relevant to console features that aggregate usage data and billing information that may contain personal identifiers.

**ISO/IEC 20000-1:2018 — IT Service Management**
URL: https://www.iso.org/standard/70636.html
ITSM standard often referenced when multi-cloud management consoles integrate with ServiceNow and similar ITSM platforms for change management and incident workflows.

### W3C & IETF Standards

**RFC 6749 — The OAuth 2.0 Authorization Framework**
URL: https://datatracker.ietf.org/doc/html/rfc6749
The foundational authorisation protocol for cloud API access. Every cloud provider (AWS STS, Azure AD, Google IAM) issues OAuth 2.0 tokens. A multi-cloud console must implement OAuth 2.0 flows for all three major providers.

**RFC 7519 — JSON Web Tokens (JWT)**
URL: https://datatracker.ietf.org/doc/html/rfc7519
JWTs are the token format used by OIDC, AWS Cognito, Azure AD, and Google Cloud IAM for session and service account tokens. Console authentication and inter-service communication rely on JWT validation.

**RFC 8693 — OAuth 2.0 Token Exchange**
URL: https://datatracker.ietf.org/doc/html/rfc8693
Used for Workforce Identity Federation and cross-cloud credential exchange. Google Cloud's Workload Identity Federation follows this RFC to exchange external tokens for short-lived GCP credentials. Critical for the console's keyless multi-cloud authentication approach.

**OpenID Connect Core 1.0**
URL: https://openid.net/specs/openid-connect-core-1_0.html
Identity layer on top of OAuth 2.0 used for SSO federation across AWS, Azure, and GCP. Enables the console to authenticate users via enterprise identity providers (Okta, Azure AD, Google Workspace) without managing credentials directly.

**OpenID Federation 1.0**
URL: https://openid.net/specs/openid-federation-1_0.html
Emerging standard for federated trust between OIDC entities. Relevant for multi-cloud environments where trust relationships between identity providers and cloud accounts must be managed programmatically.

**SAML 2.0 (OASIS Standard)**
URL: https://docs.oasis-open.org/security/saml/v2.0/
Enterprise SSO protocol supported by AWS IAM Identity Center, Azure AD, and Google Cloud Identity. Required alongside OIDC to support legacy enterprise identity providers.

**RFC 7231 — Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content**
URL: https://datatracker.ietf.org/doc/html/rfc7231
Foundation for all cloud management REST APIs. The console's own API must conform to HTTP/1.1 semantics for interoperability.

**RFC 8288 — Web Linking**
URL: https://datatracker.ietf.org/doc/html/rfc8288
Pagination and resource linking for REST APIs. AWS, Azure, and GCP all use Link header-based or cursor-based pagination that aligns with this RFC.

### Data Model & API Specifications

**OpenAPI Specification 3.1**
URL: https://spec.openapis.org/oas/v3.1.0
The de-facto standard for documenting REST APIs. AWS, Azure, and GCP all publish OpenAPI specifications for their management APIs. The console's own API should be defined in OpenAPI 3.1 to enable SDK generation and integration testing.

**FOCUS — FinOps Open Cost and Usage Specification 1.3**
URL: https://focus.finops.org/
The open billing data standard published by the FinOps Foundation. FOCUS 1.2 (ratified May 2025) covers Cloud+SaaS+PaaS billing in a unified schema; FOCUS 1.3 (December 2025) adds shared cost splitting, commitment tracking, and data freshness verification. AWS, Azure, GCP, and OCI are all FOCUS-compliant. A multi-cloud cost management console must ingest FOCUS-formatted billing exports for normalised cross-cloud cost comparison. This is the most important data standard for the project.

**JSON Schema (Draft 2020-12)**
URL: https://json-schema.org/draft/2020-12/schema
Used for validating policy configurations, resource templates, and API request/response bodies. OPA integrates with JSON Schema for policy input validation.

**AsyncAPI 2.x**
URL: https://www.asyncapi.com/docs/reference/specification/v2.6.0
Event-driven API specification for cloud event streams (AWS EventBridge, Azure Event Grid, GCP Pub/Sub). Relevant for defining the console's real-time alerting and event notification interfaces.

**Protocol Buffers (proto3)**
URL: https://protobuf.dev/programming-guides/proto3/
Google Cloud's primary wire format for internal and external APIs; GCP uses gRPC/proto3. The console must handle proto3-formatted responses from GCP APIs or use the REST/JSON transcoding layer.

### Security & Authentication Standards

**CIS Benchmarks for AWS, Azure, and GCP**
URL: https://www.cisecurity.org/cis-benchmarks
Center for Internet Security consensus-based security configuration guidelines. CIS AWS Foundations Benchmark, CIS Azure Foundations Benchmark, and CIS GCP Foundations Benchmark v4.0 (100+ controls across IAM, networking, compute, storage, and logging) are the primary compliance targets for CSPM features in a multi-cloud console.

**NIST SP 800-145 — The NIST Definition of Cloud Computing**
URL: https://csrc.nist.gov/pubs/sp/800/145/final
Foundational definitional standard establishing the five characteristics, three service models, and four deployment models of cloud computing. Used as a reference framework for categorising resources in the console's inventory.

**NIST SP 800-53 Rev. 5 — Security and Privacy Controls for Information Systems and Organizations**
URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
The control catalogue referenced by FedRAMP and US government cloud compliance. A multi-cloud console targeting regulated industries must map its governance policies to NIST 800-53 control families.

**OWASP Top 10 for Cloud Security**
URL: https://owasp.org/www-project-cloud-native-application-security-top-10/
Guidance on cloud-specific attack vectors including IAM misconfigurations, insecure APIs, and insufficient logging. The console's CSPM policy library should include checks for all OWASP cloud security top-10 issues.

**SOC 2 Type II (AICPA)**
URL: https://www.aicpa-cima.com/resources/article/soc-2-type-ii-reports
Trust Services Criteria (Security, Availability, Processing Integrity, Confidentiality, Privacy). The most common compliance framework requested by enterprise buyers of multi-cloud management tools. The console must both achieve SOC 2 for itself and help customers gather evidence for their own SOC 2 audits.

**PCI DSS v4.0**
URL: https://www.pcisecuritystandards.org/document_library/
Payment Card Industry Data Security Standard. Relevant for customers in financial services using the console to manage cloud environments that process cardholder data. The console's compliance reporting must include PCI DSS control mappings.

**GDPR (EU Regulation 2016/679)**
URL: https://eur-lex.europa.eu/eli/reg/2016/679/oj
Data residency and privacy requirements that affect where the console stores billing data, audit logs, and resource metadata. The console must support data residency controls and data subject access request workflows.

### MCP Server Specifications

**Model Context Protocol (MCP) — Anthropic**
URL: https://modelcontextprotocol.io/
Open protocol for connecting AI assistants to data sources and tools. HCP Terraform's MCP server (beta) demonstrates the pattern: cloud management actions exposed as MCP tools allow AI agents to query resource inventories, trigger policy evaluations, and initiate remediation workflows in natural language. A multi-cloud management console should expose an MCP server to enable integration with Claude, Cursor, and other AI IDEs.

---

## Similar Products — Developer Documentation & APIs

### Azure Resource Manager (ARM) / Azure Arc REST API

**Description:** Azure's control plane for managing all Azure resources including Arc-projected AWS/GCP resources. The ARM REST API is the authoritative interface for deploying, reading, and managing resources across Azure and connected clouds.

**API Documentation:** https://learn.microsoft.com/en-us/rest/api/resources/

**SDKs/Libraries:**
- Python: https://pypi.org/project/azure-mgmt-resource/
- JavaScript/TypeScript: https://www.npmjs.com/package/@azure/arm-resources
- Go: https://pkg.go.dev/github.com/Azure/azure-sdk-for-go
- .NET: https://www.nuget.org/packages/Azure.ResourceManager/

**Developer Guide:** https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview

**Standards:** REST/JSON; ARM templates use JSON (Bicep as DSL); OpenAPI specifications published

**Authentication:** Azure AD / Entra ID; OAuth 2.0 with JWT tokens; Managed Identity for keyless auth

---

### AWS Management APIs (Organizations, CloudFormation, Config, Cost Explorer)

**Description:** AWS exposes multi-account management through a suite of APIs: Organizations for account hierarchy, Control Tower for governance, Config for compliance, CloudFormation for IaC, and Cost Explorer for billing.

**API Documentation:**
- AWS Organizations API: https://docs.aws.amazon.com/organizations/latest/APIReference/Welcome.html
- AWS Cost Explorer API: https://docs.aws.amazon.com/cost-management/latest/APIReference/API_GetCostAndUsage.html
- AWS Config API: https://docs.aws.amazon.com/config/latest/APIReference/Welcome.html
- AWS Control Tower API: https://docs.aws.amazon.com/controltower/latest/APIReference/Welcome.html

**SDKs/Libraries:**
- Python (boto3): https://boto3.amazonaws.com/v1/documentation/api/latest/index.html
- JavaScript (AWS SDK v3): https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/
- Go (AWS SDK v2): https://pkg.go.dev/github.com/aws/aws-sdk-go-v2
- Java: https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/

**Developer Guide:** https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html

**Standards:** REST/JSON; AWS Signature Version 4 for request signing; OpenAPI specs available via smithy models

**Authentication:** IAM credentials, STS AssumeRole, OIDC Workload Identity (keyless); Status parameter retiring September 2026 — use State parameter instead

---

### Google Cloud Resource Manager & Billing APIs

**Description:** Google Cloud's hierarchical resource management (organisations, folders, projects) and billing APIs for cross-project visibility, policy enforcement, and cost data export.

**API Documentation:**
- Resource Manager: https://cloud.google.com/resource-manager/reference/rest
- Cloud Billing API: https://cloud.google.com/billing/reference/rest
- Cloud Asset API: https://cloud.google.com/asset-inventory/docs/reference/rest

**SDKs/Libraries:**
- Python: https://cloud.google.com/python/docs/reference
- JavaScript/Node.js: https://cloud.google.com/nodejs/docs/reference
- Go: https://cloud.google.com/go/docs/reference
- Java: https://cloud.google.com/java/docs/reference

**Developer Guide:** https://cloud.google.com/resource-manager/docs/creating-managing-organization

**Standards:** REST/JSON with gRPC/proto3 on internal paths; OpenAPI specifications published; Cloud Endpoints supports OpenAPI 2.0 and 3.x

**Authentication:** Google OAuth 2.0; Workload Identity Federation (RFC 8693); Application Default Credentials; short-lived service account tokens

---

### HCP Terraform / Terraform Cloud REST API

**Description:** HashiCorp's managed IaC platform exposes a REST API for programmatic management of workspaces, runs, state, and policies. The MCP server (beta) extends this to natural language interaction.

**API Documentation:** https://developer.hashicorp.com/terraform/cloud-docs/api-docs

**SDKs/Libraries:**
- Go: https://github.com/hashicorp/go-tfe
- Python (community): https://github.com/hashicorp/python-hcl2

**Developer Guide:** https://developer.hashicorp.com/terraform/cloud-docs/api-docs/overview

**Standards:** REST/JSON (JSON:API specification); OpenAPI description available

**Authentication:** API tokens (user, team, organisation); OIDC for VCS-triggered runs

---

### Open Policy Agent (OPA) REST API

**Description:** OPA exposes an HTTP API for querying policies, uploading policy bundles, and managing data. The API is the integration point for embedding OPA into management consoles.

**API Documentation:** https://www.openpolicyagent.org/docs/latest/rest-api/

**SDKs/Libraries:**
- Go library: https://pkg.go.dev/github.com/open-policy-agent/opa/rego
- Python (community): https://github.com/Turall/OPA-python-client
- Java (community): https://github.com/Bisnode/opa-java-client

**Developer Guide:** https://www.openpolicyagent.org/docs/latest/

**Standards:** REST/JSON; policy bundles distributed as OCI artifacts; Rego language specification at https://www.openpolicyagent.org/docs/latest/policy-language/

**Authentication:** Bearer token or mTLS (configurable); no auth by default (must be explicitly configured for production)

---

### Pulumi Automation API & Pulumi Cloud REST API

**Description:** Pulumi exposes an Automation API for programmatic infrastructure operations (preview, up, destroy) without the Pulumi CLI, and a Cloud REST API for managing stacks, deployments, and policies.

**API Documentation:**
- Automation API: https://www.pulumi.com/docs/using-pulumi/automation-api/
- Cloud REST API: https://www.pulumi.com/docs/reference/cloud-rest-api/

**SDKs/Libraries:**
- Python Automation API: https://pypi.org/project/pulumi/
- TypeScript/JavaScript: https://www.npmjs.com/package/@pulumi/pulumi
- Go: https://pkg.go.dev/github.com/pulumi/pulumi/sdk/v3/go/auto
- .NET: https://www.nuget.org/packages/Pulumi.Automation/

**Developer Guide:** https://www.pulumi.com/docs/iac/packages-and-automation/automation-api/

**Standards:** REST/JSON; OpenAPI specification published for Cloud REST API; Pulumi supports 160+ providers each with their own resource models

**Authentication:** Pulumi access tokens; OIDC for CI/CD environments

---

### Spacelift GraphQL API

**Description:** Spacelift exposes a GraphQL API for managing stacks, policies, runs, and integrations programmatically. The Terraform provider for Spacelift uses this API.

**API Documentation:** https://docs.spacelift.io/integrations/api

**SDKs/Libraries:**
- Terraform provider: https://registry.terraform.io/providers/spacelift-io/spacelift/latest
- Go client (community): https://github.com/spacelift-io/spacelift-client-go

**Developer Guide:** https://docs.spacelift.io/

**Standards:** GraphQL; introspection endpoint available for schema discovery

**Authentication:** JWT tokens via OIDC; API keys for machine-to-machine

---

### Wiz Security Graph API

**Description:** Wiz (acquired by Google for $32B, March 2026) exposes a GraphQL API for querying the Security Graph — a relationship map of cloud resources, identities, vulnerabilities, and misconfigurations across AWS, Azure, GCP, OCI, and Alibaba Cloud.

**API Documentation:** https://docs.wiz.io/wiz-docs/docs/using-the-wiz-api

**SDKs/Libraries:**
- Python: community client available via Wiz API documentation
- Full SDK links: https://apitracker.io/a/wiz-io

**Developer Guide:** https://docs.wiz.io/wiz-docs/docs/wiz-api-reference

**Standards:** GraphQL; OAuth 2.0 client credentials for API authentication

**Authentication:** OAuth 2.0 client credentials (service account); scoped API tokens per query type

---

### FinOps FOCUS Specification — Reference Implementation

**Description:** The FinOps Open Cost and Usage Specification (FOCUS) defines the schema for normalised billing data from all major cloud providers. AWS, Azure, GCP, OCI, Alibaba, and others export FOCUS-compliant datasets. Version 1.3 (December 2025) is the current stable release.

**Specification:** https://focus.finops.org/focus-specification/

**GitHub (reference schema and samples):** https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec

**Developer Guide:** https://focus.finops.org/what-is-focus/

**Standards:** Open specification (Linux Foundation / FinOps Foundation); JSON Schema and Parquet data models

**Authentication:** Not applicable (data format specification)

---

## Notes

**Evolving standards areas:**
- The FOCUS specification is advancing rapidly (1.2 in May 2025, 1.3 in December 2025, 1.4 in development). A multi-cloud billing consolidation feature must track FOCUS schema versions and handle backward compatibility across provider export formats.
- MCP server integration for cloud management is nascent (HCP Terraform's server is in beta as of 2026). The MCP tooling ecosystem is likely to mature significantly within the 12-month product horizon.
- CIEM (Cloud Infrastructure Entitlement Management) is rapidly being absorbed into CNAPP platforms; dedicated CIEM APIs are converging with CSPM GraphQL APIs (e.g., Wiz Security Graph).
- OpenID Federation 1.0 is in active specification development; multi-cloud identity federation tooling may need to accommodate this standard as it stabilises.

**AWS API retirement note:**
The `Status` parameter in AWS Organizations API responses will be retired on September 9, 2026. Code integrating with the Organizations API must use the `State` parameter instead before that date.
