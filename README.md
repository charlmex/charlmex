# Hi, I'm Emeka Charles Oguejiofor 👋

**Platform & DevSecOps Engineer | Kubernetes | Platform Security | Healthcare Technology**

I build and secure Kubernetes platforms that teams can use on their own: GitOps delivery, single sign-on, least-privilege access, admission policy, supply-chain controls, observability and backups.

**Experience.** 3+ years building and running production Kubernetes for healthcare and clinical research systems: on-premises clusters (RKE2, Rancher) across development, testing and production, GitOps delivery with ArgoCD, multi-cluster monitoring, admission policy with Kyverno, vulnerability and configuration scanning with Trivy and Kubescape, GitLab CI/CD, and Helm charts that move vendor applications from Docker Compose to Kubernetes. The projects below show the same work in public, tested in CI.

**Background.** Biochemistry, then an MSc in Digital Health. I focus on HL7 FHIR, SNOMED CT and platforms for health data, and I'm working on an unpublished FHIR R4 analytics project for patient-level indexing and cohort discovery.

Everything public here runs. Each Kubernetes project comes up on a laptop with [kind](https://kind.sigs.k8s.io/), and CI deploys it to a fresh cluster on every change, so what the README says is what actually happens. I also write down **why** each choice was made, not just the commands.

## Start here

| If you want to... | Go to |
|---|---|
| **See a complete platform** you can bring up with one command | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): ArgoCD ApplicationSets across dev, staging and prod, Keycloak SSO, Kyverno with keyless image signature checks, OpenBao with External Secrets, Trivy, Prometheus, Loki, Velero, CloudNativePG and an example tenant app |
| **Give teams self-service, safely** | [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform): Keycloak groups mapped to Rancher projects and locked-down ArgoCD projects, with CI that logs in as each team and fails on wildcard permissions, cluster-wide access or cross-team bindings |
| **Learn multi-tenancy step by step** | [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab): one cluster, Capsule tenants for dev, test and prod, teams deploying into their own namespaces, Keycloak and LDAP logins, then vcluster for what tenants can't isolate. CI runs the tutorial as written |
| **Install a healthcare service with Helm** | [helm-charts](https://github.com/charlmex/helm-charts): a published chart for the Snowstorm SNOMED CT terminology server, with an optional MCP server so LLM clients can query SNOMED CT, and Ingress or Traefik IngressRoute routing. Tested on kind under the `restricted` Pod Security level. `helm repo add charlmex https://charlmex.github.io/helm-charts` |
| **Run that service with GitOps** | [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server): Snowstorm and Elasticsearch synced by ArgoCD, hardened, with NetworkPolicies tested both ways and Keycloak login at the edge |
| **Add metrics, logs and alerts** | [k8s-observability-platform](https://github.com/charlmex/k8s-observability-platform): Prometheus, Grafana, Loki and Alloy, delivered by ArgoCD |
| **Learn Terraform, then AWS** | [terraform-aws-platform-lab](https://github.com/charlmex/terraform-aws-platform-lab): a step-by-step lab that starts with Terraform on kind for free, with modules, tests and remote state, and moves to AWS with guardrails. Part 1 is done; the AWS parts are in progress |
| **Deploy an app to AWS** | [TenantHub-App](https://github.com/charlmex/TenantHub-App): a multi-tenant Node.js API on ECS Fargate behind an ALB and API Gateway, with DynamoDB, SSM Parameter Store, CloudWatch and a GitHub Actions pipeline to ECR. Built during an AWS DevOps bootcamp |
| **Understand the reasoning** | [platform-engineering-handbook](https://github.com/charlmex/platform-engineering-handbook): architecture decision records, lessons learned and troubleshooting guides from building the projects above |

## Security in these projects

| Control | Where to see it |
|---|---|
| Keyless image signing in CI, verified at admission | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (cosign + Kyverno) |
| Workload hardening: non-root, read-only root FS, no privileged containers, dropped capabilities | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap), [helm-charts](https://github.com/charlmex/helm-charts), [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server) (`restricted` Pod Security Standard) |
| Default-deny NetworkPolicies, tested from both sides | [helm-charts](https://github.com/charlmex/helm-charts), [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server) |
| Secrets kept out of git, short-lived database credentials, audited access | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (OpenBao 3-node Raft cluster with auto-unseal, Kubernetes auth for External Secrets, dynamic Postgres credentials, audit log to Loki), [ADR-0010](https://github.com/charlmex/platform-engineering-handbook/blob/main/docs/architecture/decisions/0010-openbao-as-the-secret-manager.md) |
| Least-privilege access, checked in CI | [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform) (fails on wildcards, public OIDC clients, cross-team bindings) |
| Tenant isolation, and what it can't isolate | [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab) (Capsule and vcluster) |
| Vulnerability alerts for fixable critical CVEs | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (Trivy + Alertmanager) |
| Tested recovery | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap) (backup-and-restore drill on every pull request) |
| The reasoning behind each control | [platform-engineering-handbook](https://github.com/charlmex/platform-engineering-handbook) (ADRs) |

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
- **Security:** Kyverno, cosign keyless signing, Trivy, Kubescape, Pod Security Standards, NetworkPolicies, OpenBao, External Secrets; piloting DefectDojo and Dependency-Track
- **Identity:** Keycloak, OIDC, LDAP, oauth2-proxy, RBAC
- **Observability:** Prometheus, Alertmanager, Grafana, Loki, Grafana Alloy
- **Data and backups:** CloudNativePG, Velero, MinIO and S3
- **Ingress:** Traefik, cert-manager
- **Automation and cloud:** Terraform, Ansible, AWS (ECS Fargate, ECR, ALB, API Gateway, DynamoDB, IAM, CloudWatch)
- **Healthcare:** HL7 FHIR R4, SNOMED CT, Snowstorm, Elasticsearch

## Currently

- Preparing for the **Certified Kubernetes Security Specialist (CKS)** and **AWS Solutions Architect Associate**.
- Writing the AWS parts of the Terraform lab.

## Certifications

IBM IT Fundamentals for Cybersecurity Specialization · Cisco Cybersecurity Essentials · Linux Foundation LFS158 Introduction to Kubernetes · Platform Engineering University: Kubernetes Cluster Lifecycle Management

## Get in touch

[LinkedIn](https://www.linkedin.com/in/emeka-oguejiofor-397230144). Questions or feedback on a project? Open an issue on its repo.
