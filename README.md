<p align="center"><img src="./.github/assets/header.svg" width="100%" alt="Reusable workflows. One set of GitHub Actions workflows that all my repositories call, so one fix reaches every project."/></p>

<p align="center">
  <a href="https://github.com/Yousefa7medmaher/microservices-devops-lab"><img src="./.github/assets/nav-lab.svg" height="31" alt="DevOps lab"/></a>
  <a href="https://github.com/Yousefa7medmaher/auth-service"><img src="./.github/assets/nav-auth.svg" height="31" alt="auth-service"/></a>
  <a href="https://github.com/Yousefa7medmaher/product-service"><img src="./.github/assets/nav-product.svg" height="31" alt="product-service"/></a>
  <a href="https://github.com/Yousefa7medmaher/cart-service"><img src="./.github/assets/nav-cart.svg" height="31" alt="cart-service"/></a>
  <a href="https://github.com/Yousefa7medmaher/order-service"><img src="./.github/assets/nav-order.svg" height="31" alt="order-service"/></a>
  <a href="https://github.com/Yousefa7medmaher/reusable-workflows"><img src="./.github/assets/nav-workflows.svg" height="31" alt="Workflows (you are here)"/></a>
</p>

Shared GitHub Actions workflows used by all of my repositories (personal and organization repos).
Each repository keeps a small caller file in `.github/workflows/` and the real logic lives here,
so a fix in this repo reaches every project.

## <img src="./.github/assets/icon-cicd.svg" width="30" align="top" alt=""/> Workflows

| Workflow | What it does | Main inputs |
|---|---|---|
| `node-ci.yml` | Detects npm / pnpm / yarn, installs, runs `lint`, `test`, `build` when the script exists | `working-directory`, `node-version`, `fail-on-lint`, `fail-on-test` |
| `python-ci.yml` | Installs requirements, byte-compiles, `ruff`, `pytest` (passes when there are no tests) | `working-directory`, `python-version`, `fail-on-lint` |
| `php-ci.yml` | `composer install`, `php -l` on every file, PHPUnit when configured | `working-directory`, `php-version` |
| `go-ci.yml` | `go vet`, `go build`, `go test -race` | `working-directory` |
| `terraform-ci.yml` | `terraform fmt -check` and `init -backend=false` + `validate` for every folder with `.tf` files | `working-directory`, `terraform-version`, `fail-on-fmt` |
| `docker-build.yml` | Builds the image with cache, optional Trivy scan, pushes to GHCR / ECR / Docker Hub on push events only | `context`, `dockerfile`, `image-name`, `push`, `registry`, `dockerhub-namespace`, `aws-role-arn`, `scan-image` |
| `shell-ci.yml` | `shellcheck` on every `*.sh` | `severity` |
| `security-scan.yml` | `gitleaks` secret scan + `actionlint` on the repo's workflows | `fail-on-secrets`, `scan-history`, `fail-on-workflow-lint` |
| `deploy-eks.yml` | Renders `k8s/` manifests with the ECR image, `kubectl apply`, waits for rollout | `image_tag`, `environment`, `cluster_name`, `service_name`, `repo_name` |

Callers reference `@main`. For a stable pin, create a `v1` tag and point callers at `@v1`.

## <img src="./.github/assets/icon-usage.svg" width="30" align="top" alt=""/> Usage

### Node.js service with Docker image pushed to ECR

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  node:
    uses: Yousefa7medmaher/reusable-workflows/.github/workflows/node-ci.yml@main
    with:
      node-version: "20"

  security:
    uses: Yousefa7medmaher/reusable-workflows/.github/workflows/security-scan.yml@main

  docker:
    needs: node
    permissions:
      contents: read
      packages: write
      id-token: write
    uses: Yousefa7medmaher/reusable-workflows/.github/workflows/docker-build.yml@main
    with:
      image-name: my-service
      registry: ecr
      push: ${{ github.ref_name == 'main' }}
      environment: production
    secrets:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### Monorepo (several folders)

```yaml
jobs:
  node:
    strategy:
      fail-fast: false
      matrix:
        dir: [backend, frontend]
    uses: Yousefa7medmaher/reusable-workflows/.github/workflows/node-ci.yml@main
    with:
      working-directory: ${{ matrix.dir }}
```

### Deploy to EKS

```yaml
jobs:
  deploy:
    permissions:
      contents: read
      id-token: write
    uses: Yousefa7medmaher/reusable-workflows/.github/workflows/deploy-eks.yml@main
    with:
      image_tag: ${{ inputs.image_tag }}
      environment: production
      cluster_name: my-cluster
      service_name: auth-service
      repo_name: auth-service
      # aws_role_arn: arn:aws:iam::123456789012:role/github-deploy   # OIDC, recommended
    secrets:
      AWS_ACCOUNT_ID: ${{ secrets.AWS_ACCOUNT_ID }}
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

The target repo needs a `k8s/` folder whose Deployment uses `image: IMAGE_PLACEHOLDER`.

## <img src="./.github/assets/icon-docs.svg" width="30" align="top" alt=""/> Notes

- A called workflow can't get more token permissions than the caller job gives it.
  Jobs that call `docker-build.yml` or `deploy-eks.yml` must grant `packages: write` / `id-token: write`.
- For AWS, prefer `aws-role-arn` (GitHub OIDC) over long-lived access keys.
- `security-scan.yml` fails when it finds a committed secret. Rotate the secret, then remove it from the repo.
