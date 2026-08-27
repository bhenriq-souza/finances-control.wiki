# Infraestrutura

Snapshot em [docs/infra/cluster-status.md](https://github.com/bhenriq-souza/finances-control/blob/main/docs/infra/cluster-status.md); fontes de verdade: [homelab-infra](https://github.com/bhenriq-souza/homelab-infra) (Terraform) e [homelab-gitops](https://github.com/bhenriq-souza/homelab-gitops) (Argo CD).

## O que o cluster oferece

- K3s single-node (Beelink, Ubuntu 24.04), rede restrita a `192.168.15.0/24`, DNS manual `*.homelab.local` → Traefik em `192.168.15.97`
- Argo CD (app-of-apps, auto-sync) — workloads em `clusters/homelab/workloads/{dev,prd}` no homelab-gitops
- External Secrets Operator + GCP Secret Manager (convenção `homelab-{env}-{recurso}-{chave}`)
- PostgreSQL 16 (pgvector) em `dev-apps`, porta 5432 protegida por NetworkPolicy
- Observabilidade: Prometheus, Grafana, Loki (logs de stdout coletados automaticamente pelo Alloy)
- CI/CD reutilizável: `homelab-gitops/.github/workflows/docker-build-push.yaml` (build → Artifact Registry → bump de manifest no GitOps)

## Receita de deploy de uma app nova

1. **homelab-infra**: adicionar o repo em `github_allowed_repositories` (tfvars) + `terraform apply` → WIF/OIDC
2. **App repo**: Dockerfile + caller workflow + secrets `GCP_WIF_PROVIDER`, `GCP_SERVICE_ACCOUNT`, `GITOPS_PAT`
3. **homelab-gitops**: `clusters/homelab/workloads/dev/manifests/<app>/` (copiar de `myapp`) + registrar no `kustomization.yaml`
4. **DNS**: `<app>.dev.homelab.local` → `192.168.15.97`

## Armadilhas conhecidas

- 1 app-name = 1 deployment com 1 imagem → frontend e backend são apps separadas no GitOps
- Backend precisa da label de pod `homelab.io/database-access: postgresql` (NetworkPolicy do Postgres)
- Usar `ingressClassName: traefik` (a annotation do `myapp` está deprecada)
- Segregação dev/prd é por **diretório** no GitOps (branch `main`), não por branch
- **CI/CD nunca validado ponta a ponta** — o Finances Control será a primeira app real
- Sem TLS interno (sem cert-manager); backup do Postgres ainda não implementado
- Recursos conservadores no single-node: ~50m CPU / 96–128Mi por pod
