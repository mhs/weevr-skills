# CI/CD Patterns for weevr

Templates and guidance for automating weevr validation and deployment in CI/CD pipelines.

## Prerequisites

- **Service Principal:** An Azure AD app registration with a client secret or federated credential.
- **Fabric Permissions:** The service principal must have Contributor (or higher) access to the target Fabric workspace and lakehouse.
- **Python 3.11+:** weevr-cli requires Python 3.11 or later.
- **pip package:** `weevr-cli` available from PyPI.

---

## GitHub Actions

### Basic Deploy on Push to Main

```yaml
name: Deploy weevr

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install weevr CLI
        run: pip install weevr-cli

      - name: Validate artifacts
        run: weevr validate --strict

      - name: Deploy to production
        run: weevr deploy --target prod
        env:
          AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
          AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
          AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}
```

### Validate on PR, Deploy on Merge

```yaml
name: weevr CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install weevr CLI
        run: pip install weevr-cli

      - name: Validate artifacts (strict)
        run: weevr validate --strict

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: validate
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install weevr CLI
        run: pip install weevr-cli

      - name: Dry run
        run: weevr deploy --dry-run --target prod
        env:
          AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
          AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
          AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}

      - name: Deploy to production
        run: weevr deploy --target prod
        env:
          AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
          AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
          AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}
```

### Multi-Environment (Dev + Prod)

```yaml
name: weevr Multi-Env Deploy

on:
  push:
    branches:
      - develop
      - main

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install weevr-cli
      - run: weevr validate --strict

  deploy-dev:
    if: github.ref == 'refs/heads/develop'
    needs: validate
    runs-on: ubuntu-latest
    environment: development
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install weevr-cli
      - name: Deploy to dev
        run: weevr deploy --target dev
        env:
          AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
          AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
          AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}

  deploy-prod:
    if: github.ref == 'refs/heads/main'
    needs: validate
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install weevr-cli
      - name: Deploy to production (full clean)
        run: weevr deploy --full --clean --target prod
        env:
          AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
          AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
          AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}
```

---

## Azure DevOps

### Basic Pipeline

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: "ubuntu-latest"

steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: "3.11"

  - script: pip install weevr-cli
    displayName: "Install weevr CLI"

  - script: weevr validate --strict
    displayName: "Validate artifacts"

  - script: weevr deploy --target prod
    displayName: "Deploy to production"
    env:
      AZURE_CLIENT_ID: $(AZURE_CLIENT_ID)
      AZURE_TENANT_ID: $(AZURE_TENANT_ID)
      AZURE_CLIENT_SECRET: $(AZURE_CLIENT_SECRET)
```

### With Service Connection

If using an Azure DevOps service connection instead of explicit credentials:

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: "ubuntu-latest"

steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: "3.11"

  - script: pip install weevr-cli
    displayName: "Install weevr CLI"

  - script: weevr validate --strict
    displayName: "Validate artifacts"

  - task: AzureCLI@2
    displayName: "Deploy to production"
    inputs:
      azureSubscription: "my-service-connection"
      scriptType: "bash"
      scriptLocation: "inlineScript"
      inlineScript: |
        weevr deploy --target prod
```

The `AzureCLI@2` task authenticates via the service connection, making credentials available to `DefaultAzureCredential` automatically.

### Multi-Stage Pipeline

```yaml
trigger:
  branches:
    include:
      - main
      - develop

stages:
  - stage: Validate
    jobs:
      - job: ValidateArtifacts
        pool:
          vmImage: "ubuntu-latest"
        steps:
          - task: UsePythonVersion@0
            inputs:
              versionSpec: "3.11"
          - script: pip install weevr-cli
          - script: weevr validate --strict

  - stage: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    dependsOn: Validate
    jobs:
      - deployment: DeployToDev
        environment: "development"
        pool:
          vmImage: "ubuntu-latest"
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: UsePythonVersion@0
                  inputs:
                    versionSpec: "3.11"
                - script: pip install weevr-cli
                - script: weevr deploy --target dev
                  env:
                    AZURE_CLIENT_ID: $(AZURE_CLIENT_ID)
                    AZURE_TENANT_ID: $(AZURE_TENANT_ID)
                    AZURE_CLIENT_SECRET: $(AZURE_CLIENT_SECRET)

  - stage: DeployProd
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    dependsOn: Validate
    jobs:
      - deployment: DeployToProd
        environment: "production"
        pool:
          vmImage: "ubuntu-latest"
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self
                - task: UsePythonVersion@0
                  inputs:
                    versionSpec: "3.11"
                - script: pip install weevr-cli
                - script: weevr deploy --full --clean --target prod
                  env:
                    AZURE_CLIENT_ID: $(AZURE_CLIENT_ID)
                    AZURE_TENANT_ID: $(AZURE_TENANT_ID)
                    AZURE_CLIENT_SECRET: $(AZURE_CLIENT_SECRET)
```

---

## Service Principal Setup

### 1. Create an Azure AD App Registration

```bash
az ad app create --display-name "weevr-ci-deploy"
```

### 2. Create a Client Secret

```bash
az ad app credential reset \
  --id <app-id> \
  --display-name "weevr-ci-secret" \
  --years 1
```

Save the output values:
- `appId` -> `AZURE_CLIENT_ID`
- `tenant` -> `AZURE_TENANT_ID`
- `password` -> `AZURE_CLIENT_SECRET`

### 3. Create a Service Principal

```bash
az ad sp create --id <app-id>
```

### 4. Grant Fabric Permissions

In the Fabric portal:
1. Navigate to the target workspace.
2. Go to **Manage access**.
3. Add the service principal (by app ID or display name) with **Contributor** role.

### 5. Store Secrets in CI/CD

**GitHub Actions:** Add secrets in repo Settings > Secrets and variables > Actions:
- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_CLIENT_SECRET`

**Azure DevOps:** Add variables in Pipeline settings (mark as secret):
- `AZURE_CLIENT_ID`
- `AZURE_TENANT_ID`
- `AZURE_CLIENT_SECRET`

Or use a Variable Group linked to an Azure Key Vault.

---

## Best Practices

1. **Always validate before deploy.** Run `weevr validate --strict` as a gate before any deploy step. If validation fails, the pipeline should stop.

2. **Use `--dry-run` in PR checks.** Add a dry-run step to pull request pipelines so reviewers can see what would change.

3. **Separate environments.** Use different GitHub environments or Azure DevOps stages with approval gates for production.

4. **Pin weevr-cli version.** Use `pip install weevr-cli==X.Y.Z` in pipelines for reproducibility.

5. **Rotate secrets.** Set a reminder to rotate the service principal client secret before it expires.

6. **Use `--full --clean` for production.** Production deploys should be deterministic — a full clean deploy ensures remote exactly matches local.

7. **Cache pip packages.** Speed up pipelines by caching the pip install:

   **GitHub Actions:**
   ```yaml
   - uses: actions/setup-python@v5
     with:
       python-version: "3.11"
       cache: "pip"
   ```

   **Azure DevOps:**
   ```yaml
   - task: Cache@2
     inputs:
       key: 'pip | "$(Agent.OS)" | requirements.txt'
       path: $(PIP_CACHE_DIR)
   ```
