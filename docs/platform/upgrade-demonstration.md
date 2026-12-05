# Upgrade demonstration runbook

Target: PerkForge platform *adoption* (January 2027). We need to show reviewers
and potential adopters that PerkForge upgrades safely and repeatably — in
**documentation** and **in practice**. This is that documentation. It records a
single, reproducible upgrade path an operator can follow without AI, and it
defines the evidence each step must capture so a real upgrade can be
demonstrated live later.

Status: queued/draft. **Do not execute.** This is the "plan before beginning"
artifact for the queued Big Bang parent upgrade
([perkforge-platform#199](https://github.com/perkforge/perkforge-platform/issues/199)
operating model; queue draft
[#536](https://github.com/perkforge/perkforge-platform/pull/536)). None of the
stages below is authorized by this document; each needs its own approval.

## 1. The upgrade chain

The layers below are ownership boundaries, not a fixed execution order.
Before work begins, resolve a supported dependency graph for every proposed
version hop with Corey. Separate host and application windows; do not advance
any layer just because its newest release exists.

| Layer | Owner | Demonstrated by |
|---|---|---|
| Host OS / RKE2 | Infrastructure Ansible | Nodes Ready + same version after node-by-node drain (separate infra window, no reboot inside app window) |
| Flux foundation | platform Ansible `bootstrap.yaml` | Pinned controller images pulled from the private registry; artifacts reconcile |
| Big Bang parent umbrella | platform source promotion | Parent chart at an exact immutable tag/commit |
| Big Bang managed components | parent chart values | Each child version = the parent chart's pinned value, not "latest" |
| Non-parent / add-on apps | enrollment/application Git | Independent app upgrade tracked separately, never folded into the parent PR |

Big Bang's parent chart owns GitLab, Mattermost, Keycloak, etc. Their versions
come **from that exact parent chart's values**, never from the latest standalone
package tag. Take every managed pin for the target (e.g. `4.2.0` for the queued
upgrade) from that release's rendered values.

## 1a. December 5, 2026 planning review (not execution authorization)

The January presentation scope is #535, #199, #83, #44, #45 and #21. Before
coding or deployment, review the exact selected source/root and observed
versions; never infer live state from a pin or a draft. Existing source pins
Big Bang 3.35.1 and RKE2 v1.36.5+rke2r1. Earlier drafts report RHEL 10.2,
Rancher 2.15.2 and Flux 2.9.5; refresh those observations before target selection.

| Layer | Candidate / constraint to resolve |
|---|---|
| RHEL | Retain 10.2 unless the exact RKE2 support matrix and Red Hat lifecycle justify change; review kernel, SELinux, CNI prerequisites |
| Kubernetes/RKE2 | 1.36.6 candidate; no automatic 1.37 jump; verify Rancher and Flux intersection and supported skew/hops |
| Rancher | 2.15.4 candidate, management RKE2 1.34–1.36 supported; verify downstream support and management recovery |
| Flux | 2.9.6 previously queued; compare supported 2.9/2.10 versions and Big Bang requirements |
| Big Bang | Latest documented 4.2.0, primarily tested on Kubernetes 1.36 (EKS); earlier than 4.1.1 not guaranteed. Identify and rehearse supported intermediate hops and migrate 3.x values to 4.x packages/bb-common contract |
| Networking | Big Bang 4.2.0 pins Gateway API 1.7.0-bb.0 and Istio 1.32.0 family; upstream Istio table lists 1.6.1 as built/tested. Resolve version/CRD ownership and conformance with RKE2's bundled ingress before choosing route migration and mesh enrollment |
| Data and independent apps | Compare exact chart, database, CSI and app migrations; prove recovery paths before any promotion |

Gateway API with Istio is the selected architecture direction. Big Bang 4.x
defaults to ambient; explicitly decide enrollment, policy ownership, exposure
and resource budget using the existing topology. Plan Gateway and HTTPRoute
where supported and distinguish Istio-specific routes, TLS, mTLS and
authorization from NetworkPolicy. #44/#45 own these decisions; #21 owns
reviewable isolation views. Keep actual implementation separate and retain the
working ingress until a reviewed cutover. #549 is merged as the planning baseline; see the [version matrix](upgrade-version-matrix.md) and [gateway transition design](gateway-transition-design.md) for detailed proposed decisions.

Sources (reviewed December 5, 2026; refresh at release selection):
- https://docs-bigbang.dso.mil/4.2.0/release-notes/
- https://docs-bigbang.dso.mil/latest/blog/big-bang-4-0/
- https://docs-bigbang.dso.mil/4.2.0/docs/packages/core/gateway-api/
- https://docs-bigbang.dso.mil/4.2.0/docs/configuration/gateways/
- https://docs-bigbang.dso.mil/4.2.0/docs/configuration/network-policies/
- https://istio.io/latest/docs/releases/supported-releases/
- https://www.suse.com/suse-rke2/support-matrix/all-supported-versions/rke2-v1-36/
- https://www.suse.com/suse-rancher/support-matrix/all-supported-versions/rancher-v2-15-4/
- https://fluxcd.io/blog/2026/06/flux-v2.9.0/
- https://fluxcd.io/blog/2026/10/flux-v2.10.0/

**Exit from planning:** dated, verified current/target/intermediate matrix and
dependency graph with each stage's entry/exit evidence, downtime, rollback or
restore decision, and a human approval checkpoint. Retarget the existing queue
drafts #536/#537/#540/#546 rather than treat them as approved isolated upgrades.
The final sequence follows the matrix, not the order in this table.

## 1b. Observed baseline and candidate dependency order

Read-only lab review on 2026-12-05 UTC: RHEL 10.2 on three Ready nodes,
RKE2/Kubernetes v1.36.5+rke2r1, Rancher chart 2.15.2, Big Bang 3.35.1,
Flux controllers helm 1.6.4 / kustomize 1.9.5 / source 1.9.5 /
notification 1.9.4; current platform release v0.50.0 reconciled Ready.
Installed Longhorn 1.13.0, OpenBao chart 0.30.6, CNPG chart 0.29.1,
Nextcloud chart 9.4.1. Big Bang and the 24 other observed active HelmReleases
were Ready; the separately staged tenant runner was not active. Readiness
does not prove a complete functional or restore baseline. This is sanitized
evidence, not a promise of ongoing live state.

The current cluster already has Gateway API CRDs from its distribution
ingress package, with Traefik and Canal present, but no accepted GatewayClass
or Istio control/data-plane workloads observed. Do not install a second
CRD owner or remove the existing ingress on the assumption that changing
controllers is harmless. Before implementation, confirm the release-specific
RKE2 transition procedure, Big Bang chart ownership and preservation of
stored resources, review the rendered routes and test disposable fixtures.

Proposed review order (not yet an approved upgrade sequence):

1. Freeze the baseline and compatibility matrix; retain RHEL 10.2 and
   Kubernetes 1.36 unless an exact supported constraint requires a change.
   Review RKE2 patch, Rancher and Flux as separate gates, not automatic
   prerequisites. Big Bang 4.2 release notes also call out newer Flux
   controllers; align the actual Flux pins and CLI with each chosen parent
   release. Preserve maintenance/recovery gates and prove independent
   stateful restoration.
2. Upstream prescribes 3.35.1 as the starting point for 4.0 migration; we
   have reached that baseline. Candidate Big Bang sequence is
   3.35.1 → 4.0.0 → 4.1.1 → 4.2.0. The release notes identify those previous
   versions as supported starting points for the respective hops. Review
   every intervening release, not just endpoints; render and inspect exact
   migrated package values in disposable environments with the upstream
   migration guide, including the prescribed ambient infrastructure on 4.0.
3. Resolve RKE2-owned Gateway API CRDs versus the Big Bang package/controller
   before the ambient transition; decide the supported ownership model,
   route migration and resource sizing. Retain existing ingress availability
   until staged validation and owner approval. Use Big Bang-defined pins,
   and resolve the 1.7.0 Gateway API versus Istio tested-version question
   rather than independently overriding it.
4. Reconcile per-hop child package/database changes (GitLab supported upgrade
   stops, Mattermost object-store/database compatibility, Keycloak, Harbor,
   monitoring and other enabled packages), including independent applications
   and dependencies. Validate each release before the next hop. Then review
   the final Gateway API/mesh posture and C4/adopter demonstration evidence.

Sources:
- https://docs-bigbang.dso.mil/latest/docs/migration/migrating-to-bb4.0/
- https://docs-bigbang.dso.mil/latest/docs/migration/migrating-package-values-for-bb4.0/
- https://docs-bigbang.dso.mil/4.0.0/release-notes/
- https://docs-bigbang.dso.mil/4.1.1/release-notes/
- https://docs-bigbang.dso.mil/4.2.0/release-notes/
- https://docs.rke2.io/networking/networking_services

Open decisions for Corey: whether to include optional host and Rancher
patches before the parent upgrade; exact Flux tag required per hop;
supported CRD custody and ingress migration; stage-specific stateful
recovery and capacity; final presentation demonstration scope. No changes
to live resources were performed during this observation.

## Owner decision — Big Bang-first networking (2026-12-05)

Prefer Big Bang-managed networking components: Istio, Kubernetes Gateway API and bb-common policy integration. Existing RKE2-managed Traefik is a migration baseline, not part of the intended final platform. Resolve supported lifecycle ownership for shared CRDs and preserve current service availability through the transition. No removal, installation, live configuration changes or implementation authorization follows from this decision.

## 2. How we demonstrate it works

See the [disposable rehearsal plan](upgrade-rehearsal.md) for resource options, stage gates, and evidence requirements. A merge is not execution approval.

1. **Documentation-first (this runbook):** the operator does not need AI or a
   human on chat to run it. The steps, gates and evidence are written down.
2. **One real, recorded upgrade:** prove the path on a real cluster through the
   full gate chain — a before/after version matrix, a backup + isolated restore
   check, go/no-go approvals, readiness verification and a rollback drill. An
   upgrade that ran and recorded evidence is the demo; a write-up is not.
3. **Start small, then flagship.** Prove the *procedure* on one low-risk
   managed component first (exercises every gate end-to-end), then run the
   flagship parent upgrade (Big Bang `latest 4.x`) using the identical
   procedure, with the small one as its rehearsal.

## 3. Preconditions before any upgrade

Every layer's precondition checklist (unsatisfied anything = stop):

- [ ] Clean checkout of the exact published immutable source/tag; verify
      `bigbang_tag` and `bigbang_expected_commit` match the upstream render.
- [ ] Correct `target_kubeconfig`, `target_context` and `expected_cluster_uid`
      (explicit protected external inputs; never main/feature-branch/future tag).
- [ ] Application-consistent backup for every affected stateful service:
      database + matching repositories/filestores/object storage + persistent
      volumes. Record off-cluster backup IDs, timestamps, and the **result of an
      isolated restore/read test**. An etcd snapshot is not an application backup.
- [ ] Write-quiesce point agreed with the operator.
- [ ] Health/capacity baseline recorded (see the delivery stage).
- [ ] Go/no-go and rollback owner named, window agreed.

## 4. The delivery stage (the core of the demo)

Driven from `big-bang-bootstrap/configuration/ansible/` against the pinned
source at `configuration/packages/bigbang/{source,release}.yaml`. Repeat the
same five sub-steps for each layer being upgraded:

1. **Baseline.** Record the current ready Flux Source/root revision, ready
   HelmReleases, and each component's declared vs observed version. This is the
   "before" matrix; a noisy/late sample is not a baseline.
2. **Backup + restore check.** Confirm the off-cluster backups from §3 exist and
   that an isolated restore was already exercised. Record the IDs and the check
   result (not the secret contents).
3. **Approve and promote.** For a parent upgrade, conditionally advance the root
   / pinned tag only after verifying the expected **old path, resourceVersion,
   active Source and exact fresh artifact**. Move one layer at a time.
   Child suspension comes from reviewed Git values — never a manual resume of an
   individual child against contradictory values.
4. **Verify readiness.** Flux resources ready; completed migrations; a health and
   capacity snapshot (`kubectl top nodes`, `kubectl top pods -A`, Longhorn
   node/volume/replica status) showing the delta from the baseline. Save the
   run evidence; missing/stale metrics mean unavailable, not zero.
5. **Application smoke.** For each affected app in scope: login, database
   connectivity, and a representative read/write (e.g. Nextcloud upload/download,
   a notification, a pipeline). Stop and escalate on drift/failure/timeout.

Record the final rendered `chart/app/image` versions as the "after" matrix. The
pair of matrices plus the readiness/health deltas and the approved go/no-go are
the demonstration evidence.

## 5. Non-parent add-ons

Add-ons outside the parent chart (Nextcloud, PerkForge Portal, ntfy, the tenant
acceptance runner, GitLab Valkey and Harbor Valkey as separate releases) are
inventoried from the selected Flux root and their owning manifests. Each is
assessed separately: declared vs observed version, can it stay, and a blocker or
evidence. Do not take an add-on's version from Big Bang values; do not fold a
warranted add-on upgrade into the parent PR.

## 6. Rollback / recovery

- **Never disable a package to roll back** — that can uninstall it. Disabling an
  app to make capacity look acceptable is not a rollback.
- **Pause the affected root first, then the affected child** Source/reconciler/
  HelmRelease before stopping new workloads. Root suspension halts manifest
  updates; it does not stop running services and does not delete retained data.
- **A git revert does not undo schema or data changes.** A failed migration/data
  check stops reconciliation; get an explicit recovery decision before any
  destructive restore.
- **Resume only from a reviewed canonical configuration**, never from an active
  parent that could undo containment.
- Separate host/RKE2 rollback (node re-provisioning/drain) from application
  rollback; they are different windows.

## 7. Evidence artifact for January

One demonstrable bundle per completed upgrade:

1. The before/after version matrix (this runbook's §4 baseline → after).
2. The backup IDs + timestamps + isolated restore result (no credentials).
3. The health/capacity deltas (annotated timestamps and versions).
4. The go/no-go record at each approval checkpoint.
5. A one-line result: which layer, which tag, migrated/verified, by whom.

Keep credentials, private IDs, DM text and rollback journals out of Git.

## References

- Operating model: `#199` (human-governed, rehearsed, evidence-captured).
- Queue draft: `#536` (Big Bang `4.2.0`, parent-defined pins, no files changed).
- Bootstrap/registry: `big-bang-bootstrap/configuration/ansible/bootstrap.yaml`.
- Big Bang package source/release: `configuration/packages/bigbang/`.
- Readiness/health: `big-bang-bootstrap/configuration/ansible/readiness.yaml`.
- Container recovery: `big-bang-bootstrap/configuration/ansible/README.md`.
