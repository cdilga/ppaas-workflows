# ppaas-workflows

Public satellite of the (private) `cdilga/ppaas` control plane. Holds the
reusable GitHub Actions deploy pipeline that ppaas-managed project repos
call. It contains **only generic pipeline logic** — all credentials live as
GitHub secrets managed from `cdilga/ppaas` (rotate-secrets), and all
infrastructure specifics arrive via caller secrets/variables at runtime.

This repo is public because GitHub personal accounts cannot share reusable
workflows between private repositories.

Usage (from a managed project repo):

```yaml
jobs:
  deploy:
    uses: cdilga/ppaas-workflows/.github/workflows/deploy-service.yml@main
    with:
      image_name: cdilga/my-project
      deploy_dir: ~/my-project
    secrets:
      runtime_env: ${{ secrets.RUNTIME_ENV }}
      CF_CLIENT_ID: ${{ secrets.CF_CLIENT_ID }}
      CF_CLIENT_SECRET: ${{ secrets.CF_CLIENT_SECRET }}
      DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
      TRUENAS_SSH_KEY: ${{ secrets.TRUENAS_SSH_KEY }}
```

See `cdilga/ppaas` for the full architecture, secrets model and onboarding.
