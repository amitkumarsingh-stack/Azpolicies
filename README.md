Context
AKS clusters need admission-time guardrails so that insecure or non-standard workloads are stopped before they run.
• Security baseline. Block privileged containers, host namespaces, hostPath mounts, missing resource limits, untrusted registries and mutable image tags.
• Platform standards. Enforce required labels, ingress classes, storage classes and naming rules that are specific to the organization.
• Multi-team or multi-tenant use. Teams share clusters, so each namespace needs consistent defaults and the ability to request scoped exceptions.
• Compliance. Security and audit functions need a reporting view, often in Azure Policy and Microsoft Defender for Cloud.
• Delivery model. Cluster configuration is usually managed as code (GitOps or IaC), and policies should follow the same review and test process.
On AKS the two main choices are Kyverno and the Azure Policy add-on, which runs OPA Gatekeeper.
Decision drivers
1.  Custom vs built-in rules. How many rules are organization-specific, and how many are covered by Microsoft built-ins.
2.  Capabilities needed. Validate only, or also mutate, generate resources, verify image signatures and clean up.
3.  Policy language and skills. CEL/YAML vs Rego.
4.  Lifecycle. Policies managed in Git and tested in CI, or assigned centrally through Azure.
5.  Feedback speed. How quickly a policy change takes effect.
6.  Exceptions. How exceptions are requested, scoped, reviewed and expired.
7.  Central compliance and multi-cluster governance. One view across subscriptions and clusters.
8.  Operational ownership and support. Managed add-on vs self-managed component; vendor support requirements.
Options considered
Option A: Kyverno (self-managed)
Kyverno is a CNCF graduated policy engine (graduated March 2026). The current release is v1.20 (Nov 2026), supporting Kubernetes v1.34–v1.37 (releases).
• Policies are CEL-based types: ValidatingPolicy, MutatingPolicy, GeneratingPolicy, ImageValidatingPolicy and DeletingPolicy, each with a namespaced variant (1.19 announcement).
• A ValidatingPolicy is a superset of the Kubernetes ValidatingAdmissionPolicy (VAP) and can be compiled to a native VAP.
• The legacy ClusterPolicy / Policy / CleanupPolicy engine was deprecated in 1.19 and removed in 1.20. New adoptions must use the CEL types.
Option B: Azure Policy add-on for AKS (managed OPA Gatekeeper)
A Microsoft-managed add-on that installs Gatekeeper and syncs Azure Policy assignments into the cluster as ConstraintTemplates and Constraints (Azure Policy for Kubernetes). Add-on 1.17.0 (Aug 2026) ships Gatekeeper 3.23.0.
• Built-in definitions and initiatives (Pod Security baseline/restricted, AKS Deployment Safeguards) are assigned at management-group, subscription or resource-group scope.
• Custom rules are Rego or CEL ConstraintTemplates wrapped in an Azure Policy definition (Microsoft.Kubernetes.Data mode), referenced by URI or Base64.
• CEL policies auto-generate VAPs (since add-on 1.15.5-1).
• Compliance is reported to Azure Policy and used by Defender for Cloud.
Option C: Self-managed OPA Gatekeeper
Not recommended on AKS. Microsoft does not support Gatekeeper installed outside the add-on, so this rules out Azure Policy integration while keeping Rego.
Option D: Hybrid (A + B)
Run both with non-overlapping ownership: Kyverno enforces, mutates and generates; the Azure Policy add-on runs built-in initiatives in audit-only mode for compliance reporting.
Comparison
Kyverno leads on custom authoring, generation, GitOps fit and feedback speed. The Azure Policy add-on leads on managed operations, built-ins and central Azure compliance.
Criterion
Kyverno (A)
Azure Policy add-on / Gatekeeper (B)
Policy language
CEL in Kubernetes-style YAML
Rego or CEL ConstraintTemplate, wrapped in Azure Policy JSON
Validate
Admission + background scans; can compile to native VAP
Admission + audit; CEL auto-generates VAP
Mutate
Yes (MutatingPolicy)
Yes (Assign, AssignMetadata, ModifySet)
Generate resources
Yes (GeneratingPolicy), e.g. default NetworkPolicy per namespace
No
Image signature verification
Yes (ImageValidatingPolicy, Cosign / Notary)
Separate AKS Image Integrity add-on (preview)
Cleanup / TTL
Yes (DeletingPolicy)
No
Exceptions
PolicyException CRD, namespaced, reviewable in Git
Namespace exclusions and Azure Policy exemptions
Change propagation
Seconds after apply
Assignment sync every 15 min
Audit / reporting
In-cluster PolicyReports, Prometheus metrics, Policy Reporter UI
Full scan every 15 min; Azure Policy compliance and Defender for Cloud
Multi-cluster governance
Per cluster; made uniform through GitOps
Central: assign once at management group or subscription
GitOps fit
Native: policies are plain manifests
Indirect: managed via Bicep / Terraform; in-cluster edits are reconciled away
CI testing
Kyverno CLI, Chainsaw
gator CLI for templates
Built-in library
Large community policy library
Microsoft built-ins, incl. AKS Deployment Safeguards
Operations
Self-managed: Helm upgrades, HA, CRD migrations
Microsoft-managed, auto-upgraded
Support
Community / CNCF; commercial vendors
Microsoft support
Footprint
Admission, background, reports, cleanup controllers (3+ replicas for HA)
About 2 vCPU / 350 MB per component under 500 pods
Known limits
Legacy engine removed in 1.20; release every 3–4 months
Linux node pools only; max 10,000 pods per cluster; 500 non-compliant records per policy; no other Gatekeeper install
Sources: Azure Policy for Kubernetes, AKS governance comparison, Kyverno 1.19, Kyverno releases.
Decision
We adopt Option D (hybrid) by default: Kyverno for enforcement, with the Azure Policy add-on in audit-only mode. Pick a single engine when one of the conditions below clearly applies.
Choose
When
Azure Policy add-on only (B)
Built-ins cover most rules; central compliance across many subscriptions is the main goal; the team wants zero self-managed components or needs Microsoft-only support; few custom rules, or Rego skills exist
Kyverno only (A)
Many custom, platform-specific rules; resource generation or image verification needed; policies must live in Git with fast feedback; Azure compliance reporting is not required
Hybrid (D)
Both: custom guardrails and generation in-cluster, plus Azure Policy / Defender compliance for security and audit
Ownership split for the hybrid
Concern
Owner
Mode
Custom guardrails (registries, labels, limits, Pod Security restricted)
Kyverno ValidatingPolicy
Enforce
Defaults (labels, securityContext, resource defaults)
Kyverno MutatingPolicy
Enforce
Namespace baseline (NetworkPolicy, RBAC, quota, LimitRange)
Kyverno GeneratingPolicy
Enforce
Image signatures
Kyverno ImageValidatingPolicy
Audit, then Enforce
Azure built-in initiatives for compliance and Defender
Azure Policy add-on
Audit only
Rationale
• Most real-world rules are organization-specific; Kyverno writes them as CEL YAML that ships like any other manifest.
• Only Kyverno can generate resources, which removes per-namespace boilerplate.
• Kyverno changes apply in seconds; Azure Policy syncs every 15 minutes and is managed outside the cluster's Git flow.
• Audit-only Azure Policy keeps the Azure compliance view without two engines both denying requests.
• Both engines support CEL and native VAP, so policy logic stays portable.
Consequences
Positive
• Policies are versioned, reviewed and tested like application code.
• Consistent defaults and generated baselines across namespaces and clusters.
• Clear deny messages at deploy time, plus scoped, auditable exceptions.
• Security keeps the Azure Policy / Defender for Cloud compliance view.
Negative
• The platform team owns Kyverno upgrades, HA and CRD migrations, on a 3–4 month release cadence with "main + 1" patch support.
• Two admission systems per cluster add webhook latency and two places to debug a rejection.
• Kyverno enforcement results do not appear in Azure Policy compliance.
Risks and mitigations
Risk
Mitigation
Kyverno webhook outage blocks deployments (fail-closed)
3+ admission replicas, PodDisruptionBudget, exclude system namespaces, alert on webhook latency and errors
Teams copy legacy ClusterPolicy samples that no longer run on 1.20
Allow only CEL policy types; CI rejects kyverno.io/v1 policies
Both engines mutate the same field
No mutation or Deny assignments in Azure Policy; review new Azure assignments against this ADR
AKS Admissions Enforcer rewrites Kyverno webhook configs
Confirm the Kyverno Helm chart's AKS webhook annotation (admissions.enforcer/disabled) is set; verify in the PoC
Generated resources conflict with GitOps or IaC tools
Define one owner per resource type before rollout
Background scans and reports load the API server at scale
Size controllers per cluster; tune scan intervals; monitor API server latency
Implementation outline
1.  PoC on a non-production cluster. Install Kyverno via Helm (or GitOps); confirm coexistence with the Azure Policy add-on; measure admission latency.
2.  Set Azure Policy to audit-only. Review existing assignments; switch effects to Audit; remove mutation assignments.
3.  Policy repo and CI. Central policy repo with Kyverno CLI tests in the pipeline.
4.  Baseline in Audit mode. Pod Security Standards (restricted), allowed registries, required labels, resource limits, no :latest tags.
5.  Generation. GeneratingPolicies for namespace defaults (NetworkPolicy, RBAC, quota, LimitRange).
6.  Observe. Dashboards for PolicyReports and webhook metrics; fix violations with workload owners.
7.  Enforce. Environment by environment, production last; publish the exception request process.
8.  Accept. Move this ADR to Accepted after production enforcement.
Revisit triggers
• The Azure Policy add-on gains resource generation or in-cluster, Git-managed custom policies.
• Compliance requires all enforcement results in Azure Policy.
• Kyverno operating cost exceeds the agreed budget (e.g. <X> engineer-days per month).
• A managed policy engine becomes available across clusters (e.g. via Azure Kubernetes Fleet Manager).
• Native Kubernetes ValidatingAdmissionPolicy and MutatingAdmissionPolicy cover all required rules.
Sources
• Understand Azure Policy for Kubernetes clusters (Microsoft Learn)
• Kubernetes cluster governance: Kyverno, Gatekeeper, Azure Policy (Microsoft Learn)
• Introducing CEL and VAP in Azure Policy (Microsoft Tech Community, Jul 2026)
• Announcing Kyverno 1.19 (Aug 2026)
• Kyverno releases and support
• Kyverno 1.20 removes the legacy engine (Nov 2026)
