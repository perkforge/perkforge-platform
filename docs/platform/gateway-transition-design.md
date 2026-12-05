# Big Bang-first inbound traffic and service mesh design

Review draft for January 2027, #44/#45/#21/#535. This is a target design, not a deployed topology or an authorization to change the lab. Prefer Big Bang's supported Istio, Gateway API and bb-common integration. Do not install or remove resources based solely on this document.

## Presenter diagram: AWS reference vs lab

Traditional reference: ALB → node:NodePort → Istio ingress proxy configured by VirtualService → Kubernetes Service → Pod.

Proposed reference (AWS, instance target):
```mermaid
flowchart LR
  Client["Approved client / DNS"] --> ALB["ALB: HTTPS listener"]
  ALB --> TG["Instance target group"]
  TG --> NP["Worker node: gateway Service NodePort"]
  NP --> Proxy["Big Bang Istio ingress proxy"]
  Proxy --> Svc["Application ClusterIP Service"]
  Svc --> Pod["Application workload"]
  GW["GatewayClass + Gateway"] -. configures .-> Proxy
  Route["HTTPRoute"] -. configures .-> Proxy
  Policy["NetworkPolicy / mesh authorization"] -. constrains .-> Pod
```

Gateway API resources are control-plane configuration, not extra network hops: Istiod reconciles the Gateway API into running ingress proxy configuration. GatewayClass identifies controller; platform-owned Gateway declares listeners and route attachment; application HTTPRoute declares hostname/path and backend Service. Actual traffic flows through the proxy and backend endpoints; Kubernetes Service is logical discovery/load balancing, not necessarily an additional proxy. In ambient mode ztunnel handles L4 identity/encryption for enrolled workloads; waypoint handles L7 policy where required. Neither is a universal extra ingress hop.

### Do we need NodePort?

| Inbound mode | Path | Appropriate when |
|---|---|---|
| ALB instance target | ALB → worker NodePort on the gateway Service → Istio gateway proxy → application Service/endpoints | RKE2/Canal reference when gateway pod addresses are not directly VPC-routable. Explicit ALB provisioning and target lifecycle; security groups narrowly permit only required ALB-origin traffic and health checks. |
| ALB IP target | ALB → routable gateway pod IP/port → Istio gateway → app Service/endpoints | VPC-native or otherwise supported/routable pod networking, healthy registered gateway endpoints, supported controller integration. NodePort is unnecessary for this path. |
| L4 NLB alternative | NLB → gateway endpoints → Istio HTTP/TLS routing | Where approved L4 entry and gateway-terminated TLS suffice. Not the default ALB requirement; determine boundary requirements with adopter. |
| Home lab | Private DNS/network → reviewed local ingress attachment → Big Bang Istio gateway → Service/endpoints | No AWS ALB in lab. Demonstrate equivalent routing and policy concepts with local ingress only after migration/rehearsal. |

Recommendation: start AWS RKE2 reference with instance target unless direct pod routability and support are established. On EKS with VPC CNI, IP target can be simpler; do not assume overlay compatibility. ALB is a Layer 7 load balancer; creating a generic Kubernetes LoadBalancer Service does not guarantee ALB provisioning. AWS controller/approved IaC owns the ALB, target registration, health checks and edge security. Istiod owns the in-cluster Istio GatewayClass; no competing controllers for that class. Gateway API is independent of ALB target type. Choose concrete AWS controller/IaC pattern with cloud networking owner; no AWS resources in scope now.

## Boundary / TLS / identity

- Public or private DNS, applicable authorized enterprise edge/CNAP and security boundary are adopter-specific. ALB HTTPS with approved cert and TLS policy is client-facing termination if selected; re-encrypt ALB→gateway using supported HTTPS target groups where required. Do not claim ALB authenticates gateway certificates: backend HTTPS encryption alone does not provide mutual authentication. If policy requires client TLS passthrough or mutual identity to gateway, evaluate approved L4 architecture instead.
- Gateway manages listener policy and route attachment; use explicit tenant namespace/host ownership. Restrict cross-namespace backend references by explicit consent and least privilege. No route should grant tenant admin authority over shared ingress.
- Application SSO (Keycloak) authenticates users; Istio mTLS authenticates mesh workload identities; authorization policies decide service access; NetworkPolicy constrains network reachability. These are independent controls, not substitutes for each other.
- Prefer Big Bang default-deny and reviewed bb-common generated policies. Document required DNS, health, metrics, identity, ingress and application dependencies. Verify actual policies including ambient HBONE, egress, and non-bb-common tenant charts. Do not assume namespace labels or mTLS confer tenant isolation.
- Keep separate identities and boundaries for platform administration, tenant workload access, and data access; PV/PVC, EBS/EFS ownership, access modes, encryption, backups and restore separation require independent review in #21.

## Migration stages (design review)

1. Inventory all current hostnames, owners, service backends, certificates, auth redirects and readiness dependencies; map each route to target Gateway/HTTPRoute semantics. Record baseline and capacity.
2. Resolve Gateway API CRD ownership with release-specific RKE2 and Big Bang lifecycle documentation. Current RKE2 Traefik CRD package owns shared CRDs; do not delete CRDs or take ownership by assumption. Verify lifecycle/preservation of stored resources and supported upgrade/migration. Rehearse disposable cluster with exact pins and CNI.
3. Introduce Big Bang-managed ambient infrastructure according to 4.0 migration guidance; confirm health, workload enrollment and policy rendering. Capacity and app compatibility gates before any live promotion.
4. Demonstrate new gateway on isolated test hostname/fixture before approving real service switches. Preserve prior ingress while migration is in progress; do not share conflicting listener/DNS authority. Verify all affected services and rollback routing before retiring legacy ingress.
5. Review final ownership, service access and tenant isolation evidence; optionally retire legacy Traefik only in a distinct approved cutover. No simultaneous infrastructure and application disruption.

## DoD-facing evidence, not accreditation claims

The DoD enterprise DevSecOps exemplar emphasizes hardened supply chain, service mesh/API gateway, zero-trust service segmentation, automated security and observable delivery. Map PerkForge evidence to intended controls with assessor and system owner; no inherited ATO, impact-level approval or regulatory compliance claim from installing Big Bang. C4 system/container and dynamic views should show edge trust boundary, identity, gateway, services, tenant namespaces, data and observability. Keep sensitive environment specifics out of public docs.

| Question | Evidence for review |
|---|---|
| Who owns the port and route? | Versioned GatewayClass/Gateway/HTTPRoute, rendered gateway Service, documented ALB target mode/health checks or lab equivalent, accepted/programmed/resolved conditions. |
| Where is traffic encrypted and authenticated? | TLS certificate and approved policy metadata, explicit termination/re-encryption boundaries, mesh enrollment and identity policy evidence, never private keys. |
| How is tenant isolation established? | Rendered/enforced NetworkPolicy and authorization rules, representative approved and denied access outcomes from disposable fixtures, storage ownership and separate recovery evidence. |
| How is it governed and repeatable? | Immutable Big Bang and Flux pins, reviewed GitOps PR, independent verification, logs/metrics and change evidence, approved rollback procedure. |

No production or government network testing in this planning task. Demonstration evidence must be labeled observed, proposed, rehearsed or deployed; target AWS diagram is reference architecture, not lab evidence.

## References

- [Big Bang gateways](https://docs-bigbang.dso.mil/4.2.0/docs/configuration/gateways/), [Gateway API package](https://docs-bigbang.dso.mil/4.2.0/docs/packages/core/gateway-api/), [network policies](https://docs-bigbang.dso.mil/4.2.0/docs/configuration/network-policies/), [4.0 migration](https://docs-bigbang.dso.mil/latest/docs/migration/migrating-to-bb4.0/)
- [Istio Gateway API](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/), [AWS ALB target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html), [EKS load balancing best practices](https://docs.aws.amazon.com/eks/latest/best-practices/load-balancing.html), [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)
- [DoD Enterprise DevSecOps architecture exemplar](https://software.af.mil/dsop/architecture/), [Platform One DSOP resources](https://p1.dso.mil/resources/dsop)
