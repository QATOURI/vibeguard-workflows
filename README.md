# vibeguard-workflows

Centralized reusable GitHub Actions workflows for VibeGuard-managed repositories.
Contains no secrets, domains, or project-specific code.

## Usage

### SonarQube Scan (`.github/workflows/sonar.yml`)

```yaml
name: VibeGuard SonarQube Scan

on:
  push:
    branches: [main, master]
    paths-ignore: ['docs/SONAR_REPORT.md', '**.md']
  workflow_dispatch:

concurrency:
  group: vibeguard-sonar-${{ github.ref }}
  cancel-in-progress: true

jobs:
  sonarqube:
    uses: QATOURI/vibeguard-workflows/.github/workflows/sonar.yml@v1
    secrets: inherit
```

### Trivy Security Scan (`.github/workflows/security.yml`)

```yaml
name: Trivy Security Scan

on:
  push:
    branches: [main, master]
    paths-ignore: ['docs/SONAR_REPORT.md', 'docs/LUAU_REPORT.md', '**.md']
  pull_request:
    branches: [main, master]
    paths-ignore: ['docs/SONAR_REPORT.md', 'docs/LUAU_REPORT.md', '**.md']
  workflow_dispatch:

concurrency:
  group: trivy-security-${{ github.ref }}
  cancel-in-progress: true

jobs:
  trivy-fs:
    uses: QATOURI/vibeguard-workflows/.github/workflows/security.yml@v1
```
