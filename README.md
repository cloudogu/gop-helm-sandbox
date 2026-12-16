# cloudogu/gop-helm

A Helm chart for [GOP](https://github.com/cloudogu/gitops-playground).

Create a job that starts the GOP pod, which in turns installs an IDP on your cluster.

Afterward, you could run helm uninstall. This would only uninstall the initial job, the IDPs stays where it is.

We recommend adding an application that allows for managing [GOP via GitOps](#managing-gop-via-gitops).
This allows for upgrading all cluster-resources managed by GOP or adding more features later via a single git commit.

## GOP version and configuration

This chart pins the GOP image to version `0.50.18`. If `image.tag` is empty, the chart uses the pinned
`appVersion` from `Chart.yaml` as a fallback. Set `image.tag` only when you deliberately want to override
the GOP version shipped with this chart.

The complete GOP configuration is maintained in the GitOps Playground repository:

* [Configuration reference for GOP 0.50.18](https://github.com/cloudogu/gitops-playground/blob/0.50.18/docs/Configuration.md)
* [Configuration schema for GOP 0.50.18](https://raw.githubusercontent.com/cloudogu/gitops-playground/refs/tags/0.50.18/docs/configuration.schema.json)

Use the documentation matching the GOP image version. Configuration keys may change between GOP releases.

## Simple local installation

```bash
GOP_VERSION='0.50.18'
CHART_VERSION='0.4.5'
bash <(curl -s "https://raw.githubusercontent.com/cloudogu/gitops-playground/${GOP_VERSION}/scripts/init-cluster.sh")

# Pin the chart version for a reproducible installation.
helm upgrade -i gop oci://ghcr.io/cloudogu/gop-helm --version "${CHART_VERSION}" -n gop --create-namespace \
  --set extraArgs="{ --argocd, --ingress-nginx, --base-url=http://localhost}"

# Alternative: use heredoc. Advantage: config map stays in cluster for reference
helm upgrade gop -i oci://ghcr.io/cloudogu/gop-helm --version "${CHART_VERSION}" -n gop --create-namespace --values - <<EOF
config:
  application:
    baseUrl: http://localhost
  features:
    argocd:
      active: true
    ingressNginx:
      active: true
EOF
```

## Recommended: Use secret for passwords

We recommend configuring passwords via a secret.

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: gop
---
apiVersion: v1
kind: Secret
metadata:
  name: gop
  namespace: gop
type: Opaque
stringData:
  config.yaml: |
    application:
      password: "admin2"
EOF

helm upgrade gop -i oci://ghcr.io/cloudogu/gop-helm --version 0.4.3 -n gop --create-namespace --values - <<EOF
configSecret: gop
config:
  application:
    baseUrl: http://localhost
  features:
    argocd:
      active: true
    ingressNginx:
      active: true
EOF
```

# Managing GOP via GitOps

After the initial version is deployed, we recommend adding an application that allows for managing GOP via GitOps.

This allows for upgrading all cluster-resources managed by GOP or adding more features later via a single git commit.

## Simple example
Commit this Argo CD app to 

* Repo `argocd/cluster-resources`
* Path: `argocd`
* Filename: `gop.yaml`

e.g. via http://scmm.localhost/scm/repo/argocd/cluster-resources/code/sourceext/create/main/argocd

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gop
  namespace: argocd
spec:
  destination:
    namespace: gop
    server: https://kubernetes.default.svc
  project: argocd
  sources:
    - repoURL: ghcr.io/cloudogu
      chart: gop-helm
      targetRevision: 0.4.3
      helm:
        valuesObject:
          # configSecret: gop
          extraArgs:
            - --argocd
            - --ingress-nginx
            - --base-url=http://localhost
  syncPolicy:
    automated:
      selfHeal: true
```

## Separate values.yaml / config

Create separate config in 
 * Repo `argocd/cluster-resources`, 
 * Path: `apps/gop`
 * Filename: `values.yaml`

e.g. via http://scmm.localhost/scm/repo/argocd/cluster-resources/code/sourceext/create/main/apps/gop

```yaml
# Uncomment if you are using a config secret  
# configSecret: gop
config:
  # yaml-language-server: $schema=https://raw.githubusercontent.com/cloudogu/gitops-playground/refs/tags/0.50.18/docs/configuration.schema.json
  application:
    baseUrl: http://localhost
  features:
    argocd:
      active: true
    ingressNginx:
      active: true
```

Then commit Argo CD app to 
 
* Repo `argocd/cluster-resources`
* Path: `argocd` 
* Filename: `gop.yaml`

e.g. via http://scmm.localhost/scm/repo/argocd/cluster-resources/code/sourceext/create/main/argocd

```yaml
apiVersion: argoproj.io/v1alpha1  
kind: Application  
metadata:  
  name: gop  
  namespace: argocd  
spec:  
  destination:
    namespace: gop
    server: https://kubernetes.default.svc  
  project: argocd
  sources:
   - repoURL: ghcr.io/cloudogu
     chart: gop-helm
     targetRevision: 0.4.3
     helm:
       valueFiles:
         - $clusterResources/apps/gop/values.yaml
   - repoURL: http://scmm.scm-manager.svc.cluster.local/scm/repo/argocd/cluster-resources
     path: apps/gop1
     targetRevision: main
     ref: clusterResources
  syncPolicy:  
    automated:  
      selfHeal: true
```

## Releasing

A chart version is released when it reaches `main`: the GOP release build opens a pull request that bumps the chart,
and merging it starts the release. Changes merged without a version bump are not released.

Before releasing the chart by hand, on a pull request against `main`:

1. Set `version` in `Chart.yaml` to the new chart version.
2. Set `appVersion` in `Chart.yaml` and `image.tag` in `values.yaml` to the same released GOP version.
3. Update the version-specific GOP configuration and schema links in `README.md` and `values.yaml`.
4. Run `helm lint .` and `helm unittest .`.

Keeping `image.tag` and `appVersion` pinned prevents installations from unexpectedly using `latest`.

To release from another branch, start its build with `performRelease` checked
(Build with Parameters). The build pauses in the `Resolve release` stage: hover over it in the stage view and click
Confirm within 5 minutes, otherwise the build is aborted. With `performRelease`, a version that is already tagged fails
the build.

When the `main` build or a build with `performRelease` finds no Git tag for `version` from `Chart.yaml`, it:

1. creates a draft GitHub release,
2. attaches a signed CycloneDX SBOM of the chart (`<chart>-<version>.sbom.cdx.json` with `.sha256` and `.asc`),
   listing the chart and the GOP image pinned to its digest,
3. pushes the chart to `oci://ghcr.io/cloudogu` (`gop-helm-sandbox`: `oci://ghcr.io/cloudogu/gop-helm-sandbox`) and
   attaches the SBOM with `.asc` and `.sha256` to the chart's digest as OCI artifacts,
4. pushes the signed tag `<version>` and publishes the release.

### Verifying the SBOM

The SBOM signature is created with the key of our bot account ces-marvin (key UID: `Renovate Bot <cesmarvin@cloudogu.com>`).

|                         |                                                                                |
|-------------------------|--------------------------------------------------------------------------------|
| Primary key fingerprint | `8605 0FEF A0D7 B166 541F 5B35 503C 1B6C 9673 D8BF`                            |
| Keyserver               | [keys.openpgp.org](https://keys.openpgp.org/search?q=cesmarvin%40cloudogu.com) |

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys 86050FEFA0D7B166541F5B35503C1B6C9673D8BF
gpg --verify gop-helm-<version>.sbom.cdx.json.asc gop-helm-<version>.sbom.cdx.json
```

`gpg --verify` must report `Good signature`, and the fingerprint must match the one above.
The warning `This key is not certified with a trusted signature` is expected unless you have certified the key locally.
