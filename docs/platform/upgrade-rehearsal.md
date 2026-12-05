# Disposable upgrade rehearsal plan — January 2027

Status: proposed for Corey/Columbo review; Hermes may implement only explicitly assigned, approved tickets. Baseline: merged #552 (fbc8fc73298129a042873674722fc3f37d717044). Read [upgrade version matrix](upgrade-version-matrix.md), [gateway design](gateway-transition-design.md), [upgrade runbook](upgrade-demonstration.md), [targets](targets.md), and [profiles](profiles.md). Related #199/#83/#44/#45/#21/#535. No provisioning, deployment, cloud spend, production data access, or credentials are authorized by merging this plan.

## 1. Choose a rehearsal environment

Do offline validation first, then a clean disposable RHEL 10.2 / RKE2 1.36 environment with separate cluster identity, DNS, temporary CA and synthetic tenants. Do not copy the live cluster, personal files, CA signing key, production credentials, or kubeconfig. Do not connect to live storage, routes, shared credentials or external notifications. Dedicated test secrets only. Use a separate immutable deployment ref and isolated artifact source; approved registry read access, no production deployment authority.

| Option | Scope | Recommendation |
|---|---|---|
| Debian, offline | Render exact pinned inputs; syntax, schema, dependency, policy review; no Kubernetes deployment | Start here. Dec 5 observation: 14 GiB physical RAM, 4.8 GiB available, 13 GiB swap used; do not place full rehearsal cluster on current workstation. |
| Dedicated disposable VM | Small functional RHEL/RKE2 baseline and representative Big Bang gateway/identity/tenant fixtures; single-node topology cannot establish HA | Preferred first live fixture after capacity and host approval. Initial sizing hypothesis 8 vCPU, 32 GiB RAM, 150 GiB SSD, adjust based on selected package requests and measured overhead. |
| Separate multi-node disposable cluster | Representative control-plane/workers, storage and workload placement, upgrade drain and recovery | Required for claims about multi-node operational behavior and full stateful package chain; rough starting estimate three 8 vCPU/32 GiB nodes with adequate SSD and separate backup target, validate requests before obtaining resources. |
| AWS reference | ALB instance target/NodePort vs routable IP target, VPC and approved boundary | Document now; provision only if Corey approves exact design, budget, duration and teardown. Lab results are not evidence for deployed ALB behavior. |

No new hardware/cloud purchase in this plan. Rehearsal must not compete with live backup or Hermes workloads. Use genuine supported RHEL subscription/entitlements and approved source images. Set resource/time and spend cap before allocating; inventory resources for cleanup. Scratch backup and restore target must be separate from Toshiba/HGST and live storage.

## 2. Preparation (offline, independent of Toshiba monitoring)

- Freeze source refs from matrix; check exact upstream chart values, release migrations, supported RHEL/RKE2/Rancher/Flux combination and image digests. Review intervening app upgrade stops (GitLab, Keycloak, Mattermost, Harbor, DB/object-store), selected values and chart ownership. Capture existing enabled/disabled packages and realistic resource requests. Do not include a package merely to demonstrate latest.
- Existing operational playbooks only admit local/local/il2; a copied target is not an executable deployment. Prepare a separately reviewed change to support a named rehearsal target with explicit cluster UID/context/ref/path, isolated identity and no default apply. Never defeat guards to make a fixture pass. Use current offline tests for target/profile selection and full rendered child values, not just Kustomize.
- Establish independent reviewer, declared acceptance criteria, immutable artifact input record, and fixture-specific rollback/restore checkpoints. Create a docs-only rehearsal work queue; no agent receives live credentials or authorization. 
- Separate focused fixtures for Gateway API/ambient, stateful app update, and tenant lifecycle; full representative stack is a separate resource decision. Confirm baseline backup and restore using disposable synthetic data first.

## 3. Stage gates

| Stage | Required scope | Acceptance / evidence |
|---|---|---|
| R0 | Offline exact renders of 3.35.1, 4.0.0, 4.1.1, 4.2.0 and migration values | Immutable refs, declared/observed pins, rendered differences, chart/CRD ownership, supported version matrix, capacity estimates; approvals and unresolved differences documented. |
| R1 | Dedicated disposable baseline, RHEL 10.2 / RKE2 1.36 / Big Bang 3.35.1; target guard and isolated fixture | Named target and cluster identity independent of lab; reviewed package set ready, baseline functional and storage/recovery evidence, no external side effects. |
| R2 | If separately approved, compatible RHEL maintenance/RKE2 patch and Rancher stage, remaining on 1.36 | OS/package, Kubernetes and Rancher before/after, supported skew, healthy nodes and applications; record deferred alternatives. Single-node cannot validate drain/availability. |
| R3 | Gateway API and 4.0 ambient transition design, then 3.35.1→4.0.0 | One supported CRD owner, review preservation and migration of declared resources, Big Bang-owned Istio gateway, ambient health and explicit enrollment, synthetic service paths and policy scope, no conflicting ingress authority. Preserve rollback path. |
| R4 | 4.0.0→4.1.1 | Per-hop validated chart migrations, application read/write and matching synthetic data recovery, health and resource delta, reviewer go/no-go. |
| R5 | Flux alignment to exact Big Bang 4.2 manifest, separate checkpoint | Controller/CRD/artifact consistency, source readiness, reviewed mirror artifact digests, GitOps reconciliation evidence. |
| R6 | 4.1.1→4.2.0 | Verified exact parent and dependencies; app smoke, stateful recovery, Gateway API conformance and observed mesh state. |
| R7 | Rehearse gateway cutover and tenant isolation with synthetic workloads only | Gateway/HTTPRoute conditions, route/ownership, TLS boundaries, SSO, authorized access and expected-denied functional outcomes, storage ownership and recovery, measured health. Diagram final state; no live ingress change. |

Each stage has independent reviewer pass/fail, artifact, start/end time, actual versions, logs/errors (redacted), approved stop criteria and recovery decision. A stage passes only if its scoped criteria are met; blocked or not run is never recorded as pass. No further stage before the previous gate is accepted. Rehearse a clean redeploy of the same approved immutable artifacts; compare observed versions and functional outcomes. Stop on unapproved differences, unavailable evidence, data integrity failure, invalid ownership, capacity pressure or failed migration. Do not use app disable/uninstall as rollback. Git revert is not data rollback; use verified disposable recovery checkpoint and review recovery separately.

## 4. January presentation artifacts

- C4/dynamic diagram: AWS ALB instance target → gateway Service NodePort → Istio Envoy → app Service/endpoints; alternate routable IP target, lab ingress equivalent. GatewayClass/Gateway/HTTPRoute → Istiod → Envoy is configuration, not network hops. Distinguish north-south TLS and east-west workload identity and policy. DoD DevSecOps/Big Bang alignment, not ATO or IL certification.
- Before/after per-stage matrix with exact versions, dependency and deferral rationale, route/policy evidence, health/capacity, application-level and stateful recovery proof. Record fixture limitations and independently observed results.
- Operator runbook, explicit approvals and versioned evidence index; diagrams label observed, proposed, rehearsed and deployed separately. Keep private deployment identifiers, credentials and personal data outside public documentation.
- Demonstrate only completed and reviewed stages. A single-node fixture cannot prove HA, ALB behavior, production performance, EBS/EFS isolation, or accreditation.

## 5. Handoff sequence

1. Corey/Columbo review this plan and choose environment/resources; no paid resources or live actions yet.
2. Hermes receives a bounded **offline** render and compatibility ticket using reviewed source pins; deliver a draft PR with evidence and open questions. Corey/Columbo review before further work.
3. Separate reviewed target-guard/fixture PR; after explicit environment approval, provisioning and each rehearsal window have their own scope. Keep the implementing agent separate from acceptance review.
4. Gate any real lab upgrade on verified fresh Toshiba backup, durable retention (#38 in private home repository), independently verified stateful and etcd recovery, and a reviewed successful rehearsal. Do not pause the backup or use the live cluster as scratch.

A merge approves the documentation only. The environment, budget, fixture package scope and actual upgrade sequence must be agreed before execution.
