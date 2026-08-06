---
title: Local Cluster Lifecycle
owner: platformone
status: draft
classification: public
last_reviewed: 2026-08-06
---

# Local Cluster Lifecycle

This runbook defines the repeatable Stage 4 workflow for creating, updating, validating, and destroying the PlatformOne laptop Kubernetes cluster.

The standard local distribution is `k3d`, using the checked-in config at:

```text
02-platformone/platformone-local-lab/k3d/cluster-dev.k3d.yaml
```

## Standard Commands

Run these from `02-platformone/platformone-local-lab`:

```bash
make cluster-prereqs
make cluster-up
make cluster-verify
make cluster-down
make cluster-reset
```

## Prereqs And Bootstrap

The local workflow expects these tools:

| Tool | Purpose |
| --- | --- |
| Docker | Runs the k3d cluster nodes and local registry containers. |
| k3d | Creates the local k3s-based Kubernetes cluster. |
| kubectl | Operates and validates the cluster. |
| helm | Installs future cluster add-ons. |
| curl | Runs HTTP ingress smoke tests. |

Verify them with:

```bash
make cluster-prereqs
```

The script prints the current tool versions. Those versions become the observed baseline for the current laptop until an ADR or runbook update pins newer versions.

## Create

Create the standard dev cluster with:

```bash
make cluster-up
```

This runs:

```bash
k3d cluster create --config k3d/cluster-dev.k3d.yaml
```

The current standard config creates:

| Setting | Value |
| --- | --- |
| Cluster name | `dev` (`k3d-dev` context) |
| Servers | `1` |
| Agents | `2` |
| Kubernetes image | `rancher/k3s:v1.35.2-k3s1` |
| API endpoint | `127.0.0.1:6445` |
| HTTP ingress port | `127.0.0.1:8080` to cluster port `80` |
| HTTPS ingress port | `127.0.0.1:8443` to cluster port `443` |
| Registry | `registry.localhost:7445` |
| Registry data | `09-runtime/local-registry/k3d-dev` |

The create script also creates these baseline namespaces:

```text
platformone
platformone-system
observability
apps
```

## Post-Create Setup

k3s provides the local baseline add-ons used for the first Stage 4 cluster:

| Add-on | Source | Current role |
| --- | --- | --- |
| CoreDNS | k3s default | Service discovery and cluster DNS. |
| Traefik | k3s default | Local ingress through ports `8080` and `8443`. |
| local-path storage | k3s default | Default laptop persistent volume provisioning. |
| metrics-server | k3s default | Basic Kubernetes resource metrics when available. |
| k3d registry | k3d config | Local image push/pull path for laptop builds. |

Future add-ons should be installed through scripts or GitOps manifests, not by hand. If an add-on becomes mandatory, add it to `scripts/cluster/create.sh` or the bootstrap GitOps layer and update this page.

## Validate

Validate the cluster with:

```bash
make cluster-verify
```

The validation script proves:

| Check | Evidence |
| --- | --- |
| Current Kubernetes context | `kubectl config current-context` |
| Nodes are ready | `kubectl get nodes` and `kubectl wait` |
| Core pods are ready | `kubectl get pods -n kube-system` and `kubectl wait` |
| DNS works | BusyBox resolves `kubernetes.default.svc.cluster.local` |
| Ingress works | NGINX sample app is reached through Traefik on `127.0.0.1:8080` |

The smoke namespace is temporary and is removed after validation.

## Update And Change

Prefer editing the checked-in cluster config, then recreating the cluster. This keeps the laptop environment deterministic and easy to explain.

| Change | Default approach |
| --- | --- |
| Add or remove worker nodes | Change `agents` in `k3d/cluster-dev.k3d.yaml`, then run `make cluster-reset`. |
| Change API, HTTP, or HTTPS ports | Change `kubeAPI` or `ports`, then run `make cluster-reset`. |
| Upgrade Kubernetes/k3s | Change the `image` tag, then run `make cluster-reset` and capture validation output. |
| Add baseline namespaces | Update `scripts/cluster/create.sh`, then run `make cluster-reset`. |
| Add mandatory add-ons | Add scripted install steps or GitOps manifests, then run `make cluster-reset`. |

Use in-place changes only for short experiments. If the change needs to be kept, write it into the config or script and prove it with `make cluster-reset`.

## Destroy And Cleanup

Delete the cluster with:

```bash
make cluster-down
```

This removes the k3d cluster containers and k3d-managed network. Runtime directories are preserved so logs, generated configs, kubeconfigs, and registry data can be inspected after teardown.

For a clean rebuild:

```bash
make cluster-reset
```

For a stronger local cleanup that also clears PlatformOne runtime data:

```bash
CLEAN_RUNTIME=1 make cluster-reset
```

Use broader Docker cleanup only when you intentionally want to remove unrelated stopped containers, unused networks, build cache, or images:

```bash
docker system prune
```

That command is intentionally not part of the default lifecycle because it affects more than the PlatformOne k3d cluster.

## Done Criteria

The lifecycle workflow is considered healthy when:

- `make cluster-prereqs` confirms required tools.
- `make cluster-up` creates the cluster from the checked-in config.
- `make cluster-verify` passes DNS and ingress smoke tests.
- `make cluster-down` removes the cluster cleanly.
- `make cluster-reset` can delete, recreate, and validate the cluster without manual repair.
