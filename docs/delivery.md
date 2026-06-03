# Delivery

## Build → artifact → promotion

| Stage | Mechanism | Output |
| --- | --- | --- |
| Build | CI pipeline (container image build) | OCI image tagged with commit SHA |
| Artifact | Container registry | `REGISTRY_HOST/teleportai/motion-detection-service:<tag>` |
| Promotion | GitOps (Argo CD) | Kubernetes resources reconciled from `k8s/` in this repo |

### GitOps controller

No Argo CD or Flux manifests were present in the repository at setup time. **Argo CD is assumed** as the GitOps controller and an `Application` manifest is provided under `argocd/application.yaml`.

The Application watches the `k8s/` directory on the `master` branch and reconciles workloads into the `motion-detection-service` namespace. Add Kubernetes manifests to `k8s/` before enabling automated sync in a live cluster.

If your environment uses Flux CD or manual promotion instead, replace or remove the Argo CD Application and update this section accordingly.

### Manual or out-of-repo promotion

If GitOps is not used in your environment, promotion is manual: publish the built image to the registry and apply manifests (or trigger an external deployment pipeline) outside this repository.
