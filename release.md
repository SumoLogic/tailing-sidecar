# Release Process

Releases are driven by three GitHub Actions workflows in `.github/workflows/`.
A human starts the chain and merges one PR. The rest is automatic.

```
 HUMAN
   │  version (e.g. 0.21.0)
   ▼
┌─────────────────────────────────────────────┐
│ prepare-release.yml                         │
│  job: prepare-release                       │
│  IN : version input, main branch,           │
│       previous git tag                      │
│  OUT: branch prepare-release-<version>,     │
│       updated Chart.yaml + CHANGELOG.md,    │
│       PR to main labeled "release"          │
└─────────────────────────────────────────────┘
   │  PR
   ▼
 HUMAN reviews and merges the PR
   │  PR closed + merged
   ▼
┌─────────────────────────────────────────────┐
│ finalize-release.yml                        │
│  job: finalize-release                      │
│  IN : merged "release" PR                   │
│       (head branch prepare-release-*),      │
│       version from Chart.yaml               │
│  OUT: tag v<version>,                       │
│       branch release-vMAJOR.MINOR,          │
│       draft GitHub Release,                 │
│       dispatch of release_builds_otelcol    │
└─────────────────────────────────────────────┘
   │  tag v<version> (push + explicit dispatch)
   ▼
┌─────────────────────────────────────────────┐
│ release_builds_otelcol.yaml                 │
│                                             │
│  validate                                   │
│   IN : git ref   OUT: pass/fail (tag check) │
│     │                                       │
│     ├──────────────┬───────────────┐        │
│     ▼              ▼               ▼        │
│  build-sidecar  build-operator  push-helm-  │
│   IN : tag       IN : tag        chart      │
│   OUT: sidecar   OUT: operator   IN : tag   │
│    images        images          OUT: helm  │
│    (GHCR, ECR,   (GHCR, ECR,      chart     │
│    Docker Hub;   Docker Hub;      pushed    │
│    <version> +   <version> +                │
│    latest)       latest)                    │
└─────────────────────────────────────────────┘
   │
   ▼
 HUMAN publishes the draft GitHub Release
```

## Steps

1. Run **Prepare Release** (`workflow_dispatch`) with the version, semver without a `v` prefix (for example `0.21.0`).
2. Review the generated PR. Edit `CHANGELOG.md` if needed and check `version` and `appVersion` in `helm/tailing-sidecar-operator/Chart.yaml`. Approve and merge.
3. **Finalize Release** runs on merge. It tags `v<version>`, creates the `release-vMAJOR.MINOR` branch if missing, creates a draft GitHub Release and triggers the image builds.
4. **Releases Otelcol** builds and pushes the sidecar and operator images to GHCR, ECR and Docker Hub (tagged `<version>` and `latest`) and pushes the Helm chart.
5. Publish the draft GitHub Release.

## Notes

- Tags pushed with the default `GITHUB_TOKEN` do not trigger other workflows. `finalize-release` therefore dispatches `release_builds_otelcol.yaml` explicitly.
- Finalize is skipped if the tag already exists.
- `release_builds_otelcol.yaml` fails unless it runs on a `v*` tag ref.
