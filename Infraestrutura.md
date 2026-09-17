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

1. **homelab-infra**: adicionar o repo em `github_allowed_repositories` (tfvars) + `terraform apply` → WIF/OIDC. Aplicar com `-target`: o root tem drift preexistente que planeja destruir recursos de CI de outro projeto
2. **App repo**: Dockerfile + caller workflow + secrets `GCP_WIF_PROVIDER`, `GCP_SERVICE_ACCOUNT`, `GITOPS_DEPLOY_KEY` (deploy key SSH com escrita só no repo GitOps — preferida ao PAT: escopo de um repositório, sem expiração, e o GitHub não tem API para criar PAT)
3. **homelab-gitops**: `clusters/homelab/workloads/dev/manifests/<app>/` (copiar de `myapp`) + registrar no `kustomization.yaml`
4. **DNS**: `<app>.dev.homelab.local` → `192.168.15.97`
5. **Banco dedicado**, se a app precisar: `scripts/provision-app-database.sh <app>_dev <app>_app` no homelab-gitops (idempotente) + os dois secrets `homelab-dev-<app>-database-{password,url}` no Secret Manager + `ExternalSecret` no diretório da app

Procedimento completo em [`docs/app-onboarding.md`](https://github.com/bhenriq-souza/homelab-gitops/blob/main/docs/app-onboarding.md) do homelab-gitops. Executado pela primeira vez pelo `finances-control-backend` (FCB-003 a FCB-005).

## Armadilhas conhecidas

- 1 app-name = 1 deployment com 1 imagem → frontend e backend são apps separadas no GitOps (`finances-frontend` e `finances-backend`), mas no **mesmo host**: Traefik roteia `/` para a SPA estática e `/api` para o backend (ADR-0001)
- Backend precisa da label de pod `homelab.io/database-access: postgresql` (NetworkPolicy do Postgres)
- Usar `ingressClassName: traefik` (a annotation do `myapp` está deprecada)
- Segregação dev/prd é por **diretório** no GitOps (branch `main`), não por branch
- CI/CD validado ponta a ponta pela primeira vez em **2026-08-28**, pelo `finances-control-backend`; antes disso a imagem do `myapp` havia sido publicada à mão
- Uma app **nunca** usa o `appuser`/`homelab_ai`: cada uma tem database e role próprios na mesma instância
- O ExternalSecret do `finances-backend` chama-se `finances-backend-secrets` e carrega banco **e** identidade (`DATABASE_URL`, `FIREBASE_SERVICE_ACCOUNT`, `IDENTITY_BOOTSTRAP_ADMIN_EMAIL`). `FIREBASE_PROJECT_ID` fica como valor no deployment: é identificador, não credencial
- Credencial do Firebase: use a service account `firebase-adminsdk-*` do projeto, **nunca** uma com `roles/owner`. Verificar ID token não exige papel nenhum — a assinatura é conferida contra as chaves públicas do Google
- No PostgreSQL 15+ o schema `public` não aceita `CREATE` de qualquer role — o role da app precisa ser dono do schema, ou a primeira migration falha por permissão
- Sem TLS interno (sem cert-manager); backup do Postgres ainda não implementado — e agora já existe schema para perder
- Recursos conservadores no single-node: ~50m CPU / 96–128Mi por pod
