# argocd

Argo CD Applications for the nurse training app on the shared k3s cluster (`kubectl` context
`default`), branch `cluster-jelco`.

The cluster's own Argo CD syncs this folder through the `nurse-training-app` Application, which is
defined in `jelcoo/cluster-argocd` (`nurse-training-app.yml`) together with everything this repo
may not change itself: the `env-test` namespace and its ResourceQuota, the AppProjects and the
admission policies. The cluster already runs its own monitoring stack, Headlamp,
argocd-image-updater and CloudNativePG, so this branch only holds:

| File                              | What                                                          |
|-----------------------------------|---------------------------------------------------------------|
| `nurse-training-app-env-test.yml` | `overlays/test` of It-depends-IT/deployment, branch `cluster-jelco`, into `env-test` |
| `image-updater.yml`               | `ImageUpdater` that commits new `develop`/`pre-release` digests to that branch |

What these may do is limited on the cluster side:

- This folder is synced in the `nurse-training-app-orchestrator` project: only `Application` and
  `ImageUpdater` objects, only in the `argocd` namespace.
- A ValidatingAdmissionPolicy rejects any Application or ImageUpdater synced from here whose name
  doesn't start with `nurse-training-app`, any Application not in the `nurse-training-app` project,
  and any ImageUpdater that selects other Applications. So it can't take over the cluster's own
  Applications (`monitoring`, `headlamp`, `argocd-image-updater`, ...).
- The `nurse-training-app` project only syncs It-depends-IT/deployment into `env-test`, only the
  kinds the app uses, and no cluster-scoped objects.
- In `env-test`, a second policy rejects privileged pods, host namespaces, hostPath volumes,
  hostPorts and added capabilities, and Ingress hosts other than `*-env-test.kube.jelco.xyz`.
- A ResourceQuota caps the CPU, memory, storage and pods of `env-test`, and allows no NodePort or
  LoadBalancer Services.
