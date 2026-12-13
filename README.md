# Hi, I'm Emeka Charles Oguejiofor 👋

**Cloud & Platform Engineer | DevOps | Healthcare Technology**

I build Kubernetes platforms that teams can use on their own: GitOps delivery, single sign-on, multi-tenancy, policy, observability and backups.

**Background.** Biochemistry, then an MSc in Digital Health. Now I engineer the platforms that healthcare software runs on, currently in cloud-native infrastructure and platform operations at MeDIC.

**Digital health.** I focus on HL7 FHIR, interoperability between clinical systems, and platforms for health data analytics. [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server) is the public example: a SNOMED CT and FHIR terminology service run as a hardened platform service. I'm also working on an unpublished FHIR R4 health analytics project for patient-level indexing and cohort discovery.

Everything here runs. Each Kubernetes project comes up on a laptop with [kind](https://kind.sigs.k8s.io/), and CI deploys it to a fresh cluster on every change, so what the README says is what actually happens. I also write down **why** each choice was made, not just the commands.

## Start here

| If you want to... | Go to |
|---|---|
| **See a complete platform** you can bring up with one command | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): ArgoCD ApplicationSets across dev, staging and prod, Keycloak SSO, Kyverno and signed images, External Secrets, Prometheus, Loki, Velero, CloudNativePG and an example tenant app |
| **Learn by building it yourself**, step by step | [k8s-multi-tenancy-lab](https://github.com/charlmex/k8s-multi-tenancy-lab): one cluster, Capsule tenants for dev, test and prod, team members deploying apps and Helm charts into their own namespaces, then vcluster for what tenants can't isolate. Every command is explained, and CI runs the tutorial as written |
| **Understand the reasoning** | [platform-engineering-handbook](https://github.com/charlmex/platform-engineering-handbook): architecture decision records (ADRs), lessons learned and troubleshooting guides from building the projects below |
| **Give teams self-service deployments** | [argocd-self-service-platform](https://github.com/charlmex/argocd-self-service-platform): Keycloak groups mapped to Rancher projects and locked-down ArgoCD projects, so teams create namespaces and deploy without admin rights |
| **Add metrics, logs and alerts** | [k8s-observability-platform](https://github.com/charlmex/k8s-observability-platform): Prometheus, Grafana, Loki and Alloy, delivered by ArgoCD |
| **Deploy an app to AWS** | [TenantHub-App](https://github.com/charlmex/TenantHub-App): a multi-tenant Node.js API on ECS Fargate behind an ALB and API Gateway, with DynamoDB, SSM Parameter Store, CloudWatch and a GitHub Actions pipeline to ECR. Built during an AWS DevOps bootcamp |
| **Run a healthcare service** | [Snowstorm-Terminology-Server](https://github.com/charlmex/Snowstorm-Terminology-Server): a SNOMED CT and FHIR R4 terminology server, hardened and behind Keycloak login |

New to Kubernetes platforms? Start with the **lab**, then compare what you built with **bootstrap**, and read the **handbook** ADR behind each piece.

## How the projects fit together

```mermaid
flowchart LR
  lab["k8s-multi-tenancy-lab<br/>learn it step by step"] --> boot["k8s-platform-bootstrap<br/>the finished platform"]
  self["argocd-self-service-platform<br/>team self-service"] --> boot
  obs["k8s-observability-platform<br/>metrics and logs"] --> boot
  boot --> snow["Snowstorm-Terminology-Server<br/>a healthcare service on top"]
  hb["platform-engineering-handbook<br/>the why: ADRs and lessons"] -.- lab
  hb -.- boot
  hb -.- self
  hb -.- obs
  hb -.- snow
```

## Tech I work with

- **Kubernetes:** kind, Helm, Kustomize, Capsule, vcluster, Rancher
- **GitOps:** ArgoCD (app of apps, ApplicationSets, AppProjects), Argo Rollouts, Renovate
- **Identity:** Keycloak, OIDC, LDAP, oauth2-proxy
- **Security:** Kyverno, cosign keyless signing, Trivy, External Secrets, Pod Security Standards, NetworkPolicies
- **Observability:** Prometheus, Alertmanager, Grafana, Loki, Grafana Alloy
- **Data and backups:** CloudNativePG, Velero, SeaweedFS
- **Ingress:** Traefik, cert-manager
- **AWS:** ECS Fargate, ECR, ALB, API Gateway, DynamoDB, SSM Parameter Store, IAM, CloudWatch
- **CI:** GitHub Actions, deploying every change to a throwaway kind cluster
- **Healthcare:** HL7 FHIR R4, SNOMED CT, Snowstorm, Elasticsearch

## Currently learning

AWS and Terraform, internal developer platforms, and data platforms for healthcare.

## Get in touch

I'm always happy to talk about platform engineering, DevOps and healthcare technology. Questions or feedback on a project? Open an issue on its repo.
