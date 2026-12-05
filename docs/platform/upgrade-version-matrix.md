# January upgrade compatibility matrix

Review draft, 2026-12-05. No execution authorization. See [runbook](upgrade-demonstration.md), #199, #83, #535, and drafts #536/#537/#540/#546. Preserve Kubernetes 1.36; prefer Big Bang components.

## Observed baseline and candidate decisions

| Layer | Observed Dec 5 | Candidate for January | Decision / evidence required |
|---|---|---|---|
| RHEL | 10.2, kernel 6.12.0-211.7.3.el10_2, three Ready nodes | 10.2 maintained | Latest 10.3 GA is not listed in reviewed RKE2 support matrix; maintain supported kernel/security errata, evaluate 10.3 only with explicit vendor support. |
| RKE2 / Kubernetes | v1.36.5+rke2r1 | v1.36.6+rke2r1 supported candidate; 1.36.7 available but matrix lag | Confirm exact patch support for RHEL/CNI/Rancher; do not jump to 1.37. Separate node-by-node maintenance window. |
| Rancher | 2.15.2 | 2.15.4 candidate | Confirm management/downstream compatibility and recovery, independent window. |
| Flux | helm 1.6.4; source/kustomize 1.9.5; notification 1.9.4 | Exact parent release pins below | No independent latest-selection; verify private mirror digests, CRDs, CLI and bootstrap ownership. |
| Big Bang | 3.35.1 | 4.0.0 → 4.1.1 → 4.2.0 | Released upstream upgrade starting points; chart compatibility alone does not prove lab success. |
| Networking | RKE2 Canal/Traefik; RKE2-owned Gateway API CRDs; no Istio or accepted GatewayClass observed | Big Bang-managed Istio + Gateway API | Resolve single CRD owner and route migration before 4.0 ambient transition. |
| Independent apps | Longhorn 1.13.0, OpenBao 0.30.6, CNPG 0.29.1, Nextcloud 9.4.1 | Retain unless demonstrated dependency | Review owners, compatibility and data recovery separately; no opportunistic upgrades. |

RKE2 1.36 is the chosen minor because it intersects the reviewed Rancher and Flux compatibility ranges and Big Bang 4.2 testing. No claim that every combination is vendor-certified. Recheck release/support matrices when selecting actual immutable artifacts. RHEL 10.3 and RKE2 1.37 are deliberately deferred, not overlooked.

## Parent-specific dependency lock candidates

Source: exact upstream Git tags, Chart.yaml, base/flux/gotk-components.yaml and chart/values.yaml, reviewed Dec 5. These are candidate source pins, not the final rendered image digests or live state.

| Big Bang | Upstream commit | Helm kubeVersion minimum | Flux helm / source / kustomize / notification |
|---|---|---|---|
| 3.35.1 | 02efc8b0d259ee0cd2c31ea857d50a4021cf6d8e | 1.34 | 1.6.4 / 1.9.5 / 1.9.5 / 1.9.4 |
| 4.0.0 | a09ed31deacacbf9fbd8ad8a7d7fdc5f3fd849d4 | 1.35 | 1.6.4 / 1.9.5 / 1.9.5 / 1.9.4 |
| 4.1.1 | 7e8d44d8515b0d1a19a514620372aba5b9b31c3e | 1.35 | 1.6.4 / 1.9.5 / 1.9.5 / 1.9.4 |
| 4.2.0 | a9dd06f290711b7fcb00351469b3336153c6d1a4 | 1.35 | 1.7.2 / 1.10.2 / 1.10.2 / 1.10.1 |

Flux 2.9 supports K8s 1.34–1.36 and 2.10 supports 1.35–1.37. Candidate: retain observed controllers through 4.1.1, then align to 4.2 source pins before that hop, after independent rehearsal. A Flux version change is a separate gate, not a blanket upgrade to latest.

| Parent package chart | 4.0.0 | 4.1.1 | 4.2.0 |
|---|---|---|---|
| Gateway API | 1.6.3-bb.0 | 1.6.3-bb.0 | 1.7.0-bb.0 |
| Istio CNI / CRDs / ztunnel | 1.31.3-bb.0 | 1.31.3-bb.0 | 1.32.0-bb.0 |
| Istiod | 1.31.3-bb.0 | 1.31.3-bb.0 | 1.32.0-bb.1 |
| Istio gateway | 1.31.3-bb.0 | 1.31.3-bb.1 | 1.32.0-bb.2 |
| Kyverno | 3.9.2-bb.0 | 3.9.2-bb.1 | 3.10.0-bb.3 |
| Keycloak | 7.3.2-bb.2 | 7.4.0-bb.3 | 7.4.0-bb.6 |
| GitLab | 10.5.1-bb.0 | 10.5.7-bb.0 | 10.6.1-bb.0 |
| GitLab runner | 0.91.2-bb.4 | 0.94.2-bb.1 | 0.95.0-bb.0 |
| Mattermost | 12.0.1-bb.0 | 12.0.2-bb.0 | 12.1.0-bb.1 |
| Mattermost operator | 1.25.9-bb.4 | 1.25.9-bb.4 | 1.25.9-bb.5 |
| Harbor | 1.19.4-bb.2 | 1.19.4-bb.3 | 1.19.4-bb.7 |
| Headlamp | 0.46.0-bb.0 | 0.46.0-bb.0 | 0.46.0-bb.2 |
| External Secrets | 2.14.0-bb.0 | 2.14.0-bb.1 | 2.15.0-bb.3 |
| Alloy | 4.5.5-bb.0 | 4.6.0-bb.1 | 4.6.0-bb.1 |
| Grafana | 14.2.0-bb.1 | 14.4.0-bb.0 | 14.5.0-bb.1 |
| Loki | 6.55.0-bb.11 | 6.55.0-bb.13 | 6.55.0-bb.17 |
| Monitoring | 92.13.1-bb.0 | 93.1.1-bb.0 | 93.9.0-bb.0 |
| Prometheus CRDs | 32.0.2-bb.1 | 33.0.1-bb.0 | 33.0.2-bb.1 |
| Velero | 12.2.1-bb.3 | 12.2.3-bb.0 | 12.2.5-bb.1 |

These pins do not establish which packages are enabled. Render exact selected profile, compare each enabled chart and image, review release notes including intervening versions. GitLab application upgrade stops, database and object storage mappings, identity, Harbor and monitoring migrations need stage-specific acceptance. Istio 1.32 upstream built/tested Gateway API 1.6.1 vs Big Bang 4.2 pin 1.7.0-bb.0: follow parent, verify release support and conformance in disposable environment, neither assume compatibility nor override independently.

## Dependency and approval gates

1. Recovery baseline: verified fresh Toshiba backup, durable retention and independently verified stateful and etcd recovery. No live changes before this gate.
2. Host/RKE2/Rancher: optional supported patch windows, record why performed or deferred. Separate rollback and maintenance approvals.
3. Gateway/ambient prerequisite: resolve lifecycle ownership, supported CNI combination, capacity, migrated 4.x packages/bb-common values. Rehearse before parent promotion.
4. 4.0.0, then 4.1.1: each exact source and artifact, independent functional and recovery evidence, human go/no-go. Do not skip stages.
5. Flux alignment rehearsed and independently approved before 4.2.0, then 4.2.0.
6. Networking service cutover and tenant isolation demonstration only after approval and evidence. No automatic removal of legacy ingress.

For each promotion record immutable repository revision, rendered values/images/digests, exact live versions, health/capacity, backup and restore proof, security and functionality evidence, approval, downtime and rollback decision. No stateful schema rollback by Git revert alone. January slide labels: **observed**, **candidate**, **rehearsed**, **deployed**.

## Sources

- [Big Bang upstream source](https://repo1.dso.mil/big-bang/bigbang)
- [3.35.1 → 4.0 migration](https://docs-bigbang.dso.mil/latest/docs/migration/migrating-to-bb4.0/)
- [4.0.0](https://docs-bigbang.dso.mil/4.0.0/release-notes/), [4.1.1](https://docs-bigbang.dso.mil/4.1.1/release-notes/), [4.2.0](https://docs-bigbang.dso.mil/4.2.0/release-notes/)
- [RKE2 support](https://www.suse.com/suse-rke2/support-matrix/all-supported-versions/rke2-v1-36/), [Rancher support](https://www.suse.com/suse-rancher/support-matrix/all-supported-versions/rancher-v2-15-4/)
- [Flux 2.9](https://fluxcd.io/blog/2026/06/flux-v2.9.0/), [Flux 2.10](https://fluxcd.io/blog/2026/10/flux-v2.10.0/), [Istio support](https://istio.io/latest/docs/releases/supported-releases/)
