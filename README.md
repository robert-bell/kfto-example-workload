# KFTO Example Workload

Example workloads for smoke testing Kubeflow Training Operator v1.

Current workloads:
* `manifests/long-running-job.yaml`: creates a PyTorchJob that will run indefinitely. It will need manually removing.

## Prerequisites

* `kubectl` (or `oc` for OpenShift) configured, and connected to the cluster, with namespace, configmap, PyTorchJob create/delete permissions
* the Kubeflow Training Operator installed in the cluster

## Quick Start

```yaml
kubectl apply -f manifests/long-running-job.yaml
```
