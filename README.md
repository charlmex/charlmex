# Hi, I'm Emeka Charles Oguejiofor 👋

**Platform Engineer | Kubernetes | DevSecOps and Platform Security | Healthcare Technology**

I build and secure Kubernetes platforms that teams can use on their own: GitOps delivery, single sign-on, least-privilege access, admission policy, supply-chain controls, observability and backups.

**At work.** Platform Engineer at the Medical Data Integration Center (MeDIC), LMU Munich, since 2023. I run on-premises Kubernetes (RKE2 and Rancher) across development, testing and production on two isolated networks, with GitOps delivery through ArgoCD, multi-cluster monitoring, policy enforcement with Kyverno, and security scanning with Trivy and Kubescape. I led the cluster migration from RKE1 to RKE2 with no data loss.

**Background.** Biochemistry, then an MSc in Digital Health. I focus on HL7 FHIR, SNOMED CT and platforms for health data, and I'm working on an unpublished FHIR R4 analytics project for patient-level indexing and cohort discovery.

Everything public here runs. Each Kubernetes project comes up on a laptop with [kind](https://kind.sigs.k8s.io/), and CI deploys it to a fresh cluster on every change, so what the README says is what actually happens. I also write down **why** each choice was made, not just the commands.

## Start here

| If you want to... | Go to |
|---|---|
| **See a complete platform** you can bring up with one command | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): ArgoCD ApplicationSets across dev, staging and prod, Keycloak SSO, Kyverno with keyless image signature checks, External Secrets, Trivy, Prometheus, Loki, Velero, CloudNativePG and an example tenant app |
| **Give teams self-service, safely** | [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform): Keycloak groups mapped to Rancher projects and locked-down ArgoCD projects, with CI that logs in as each team and fails on wildcard permissions, cluster-wide access or cross-team bindings |
| **Learn multi-tenancy step by step** | [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab): one cluster, Capsule tenants for dev, test and prod, teams deploying into their own namespaces, Keycloak and LDAP logins, then vcluster for what tenants can't isolate. CI runs the tutorial as written |
| **Install a healthcare service with Helm** | [helm-charts](https://github.com/charlmex/helm-charts): a published chart for the Snowstorm SNOMED CT terminology server, with an optional MCP server so LLM clients can query SNOMED CT, and Ingress or Traefik IngressRoute routing. Tested on kind under the `restricted` Pod Security level. `helm repo add charlmex https://charlmex.github.io/helm-charts` |
| **Run that service with GitOps** | [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server): Snowstorm and Elasticsearch synced by ArgoCD, hardened, with NetworkPolicies tested both ways and Keycloak login at the edge |
| **Add metrics, logs and alerts** | [k8s-observability-platform](https://github.com/charlmex/k8s-observability-platform): Prometheus, Grafana, Loki and Alloy, delivered by ArgoCD |
| **Learn Terraform, then AWS** | [terraform-aws-platform-lab](https://github.com/charlmex/terraform-aws-platform-lab): a step-by-step lab that starts with Terraform on kind for free, with modules, tests and remote state, and moves to AWS with guardrails. Part 1 is done; the AWS parts are in progress |
| **Deploy an app to AWS** | [TenantHub-App](https://github.com/charlmex/TenantHub-App): a multi-tenant Node.js API on ECS Fargate behind an ALB and API Gateway, with DynamoDB, SSM Parameter Store, CloudWatch and a GitHub Actions pipeline to ECR. Built during an AWS DevOps bootcamp |
| **Understand the reasoning** | [platform-engineering-handbook](https://github.com/charlmex/platform-engineering-handbook): architecture decision records, lessons learned and troubleshooting guides from building the projects above |

## Platform security in these repos

- **Supply chain:** images signed keyless with cosign in CI, and Kyverno admits only signed images, pinned to their digest. Charts and tools are pinned and updated through Renovate.
- **Workload hardening:** the `restricted` Pod Security level, non-root, read-only root filesystems and dropped capabilities, checked by Kyverno and kube-linter.
- **Network isolation:** default-deny NetworkPolicies, tested in CI from both sides.
- **Identity and access:** Keycloak SSO with OIDC and LDAP, least-privilege ArgoCD and Rancher projects, and CI that checks the access model doesn't drift.
- **Secrets:** External Secrets Operator, with nothing sensitive in git.
- **Tenant isolation:** Capsule and vcluster, with CI that shows what each one does and doesn't isolate.

## How the projects fit together

```mermaid
flowchart LR
  lab["k8s-multi-tenancy-lab<br/>learn it step by step"] --> boot["k8s-platform-bootstrap<br/>the finished platform"]
  self["argocd-self-service-platform<br/>team self-service"] --> boot
  obs["k8s-observability-platform<br/>metrics and logs"] --> boot
  charts["helm-charts<br/>published Snowstorm chart"] --> snow
  boot --> snow["Snowstorm-Terminology-Server<br/>a healthcare service on top"]
  tf["terraform-aws-platform-lab<br/>Terraform, then AWS"]
  hb["platform-engineering-handbook<br/>the why: ADRs and lessons"] -.- lab
  hb -.- boot
  hb -.- self
  hb -.- obs
  hb -.- snow
```

## Tech I work with

- **Kubernetes:** RKE2, Rancher, kind, Helm, Kustomize, Capsule, vcluster, Longhorn
- **GitOps and CI/CD:** ArgoCD (app of apps, ApplicationSets, AppProjects), Argo Rollouts, GitLab CI/CD, GitHub Actions, Renovate
- **Security:** Kyverno, cosign, Trivy, Kubescape, Pod Security Standards, NetworkPolicies, External Secrets
- **Identity:** Keycloak, OIDC, LDAP, oauth2-proxy, RBAC
- **Observability:** Prometheus, Alertmanager, Grafana, Loki, Grafana Alloy
- **Data and backups:** CloudNativePG, Velero, MinIO and S3
- **Ingress:** Traefik, cert-manager
- **Automation and cloud:** Terraform, Ansible, AWS (ECS Fargate, ECR, ALB, API Gateway, DynamoDB, IAM, CloudWatch)
- **Healthcare:** HL7 FHIR R4, SNOMED CT, Snowstorm, Elasticsearch

## Currently

- Preparing for the **Certified Kubernetes Security Specialist (CKS)** and **AWS Solutions Architect Associate**.
- Writing the AWS parts of the Terraform lab.
- Next project: secrets management with **OpenBao** (coming soon).

## Get in touch

[LinkedIn](https://www.linkedin.com/in/emeka-oguejiofor-397230144). Questions or feedback on a project? Open an issue on its repo.
