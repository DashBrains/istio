# Project rules

## Layout and manifest ownership

- This public GitOps repository holds Kubernetes manifests deployed by Argo CD for Istio and Knative Serving.
- `istio/` is a Kustomize bundle defined by `istio/kustomization.yaml`. It includes `crds.yaml`, `istio.yaml`, `net-istio.yaml`, `prometheus-operator.yaml`, and patches under `istio/patches/`.
- `knative-serving/` holds vendored upstream Knative Serving manifests (`serving-crds.yaml` and `serving-core.yaml`).
- Do not hand-edit vendored upstream manifests (`istio/crds.yaml`, `istio/istio.yaml`, `istio/net-istio.yaml`, `knative-serving/serving-crds.yaml`, `knative-serving/serving-core.yaml`). Express local cluster overrides as Kustomize patches in `istio/patches/` and register them in `istio/kustomization.yaml`.
- Keep `istio/crds.yaml` separate from `istio/istio.yaml` so CustomResourceDefinitions stay isolated from workload resources.
- Never commit TLS certificates, private keys, or populated `Secret` data. Keep upstream placeholder `Secret` manifests (`webhook-certs` and `net-istio-webhook-certs`) empty.

## Updating and validating manifests

- Refresh Istio manifests from inside `istio/` with `./generate.sh <version>` (default `knative-v1.22.0`). The script requires `bash`, `curl`, and `yq` and writes relative files in `istio/`. Note that `istio/README.md` mentions `update.sh`, while the real script is `istio/generate.sh`.
- Check shell script edits with `bash -n istio/generate.sh`.
- Validate Kustomize rendering locally before opening a pull request with `kubectl kustomize istio > /dev/null` (or `kustomize build istio > /dev/null`).
- This repository has no automated CI workflow. Local manifest rendering and YAML checks are the only pre-merge verification.

## Deployment

- Argo CD reconciles changes merged to `main`. Treat `main` as a deploying branch and review rendered Kustomize output before merging.
