# Project rules

## Layout and manifest ownership

- This public GitOps repository holds Kubernetes manifests for Istio and Knative Serving.
- `istio/` is a Kustomize bundle defined by `istio/kustomization.yaml`. It includes `crds.yaml`, `istio.yaml`, `net-istio.yaml`, `prometheus-operator.yaml`, and patches under `istio/patches/`.
- `knative-serving/` holds vendored upstream Knative Serving manifests (`serving-crds.yaml` and `serving-core.yaml`). `istio/kustomization.yaml` does not load `knative-serving/`.
- Do not hand-edit vendored upstream manifests (`istio/crds.yaml`, `istio/istio.yaml`, `istio/net-istio.yaml`, `knative-serving/serving-crds.yaml`, `knative-serving/serving-core.yaml`). Express local cluster overrides for the Istio bundle as Kustomize patches in `istio/patches/` and register them in `istio/kustomization.yaml`.
- Keep `istio/crds.yaml` separate from `istio/istio.yaml` so CustomResourceDefinitions stay isolated from workload resources.
- Never commit TLS certificates, private keys, or populated `Secret` data. Keep upstream placeholder `Secret` manifests (`webhook-certs` and `net-istio-webhook-certs`) empty.

## Updating and validating manifests

- Refresh Istio manifests from inside `istio/` with `./generate.sh <version>` (default `knative-v1.22.0`). The script requires `bash`, `curl`, and Mike Farah's `yq` v4 and writes relative files in `istio/`. Note that `istio/README.md` mentions `update.sh`, while the real script is `istio/generate.sh`.
- Check shell script edits with `bash -n istio/generate.sh`.
- Validate Istio Kustomize rendering locally with `kubectl kustomize istio > /dev/null` (or `kustomize build istio > /dev/null`).
- Validate `knative-serving/` YAML locally with Mike Farah's `yq` v4 using `yq eval 'true' knative-serving/serving-crds.yaml knative-serving/serving-core.yaml > /dev/null`.
- This repository has no CI workflow. Local render and YAML checks do not satisfy the `git-hygiene` CI gate.

## Deployment

- `main` is the branch this project treats as deploying (Argo CD, see `istio/README.md`). Because this repository has no CI workflow, updates to `main` need the owner's explicit approval after reviewing the rendered Kustomize output and YAML checks.
