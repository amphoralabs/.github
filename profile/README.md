# Amphora Labs

We build security infrastructure for AI model serving on Kubernetes.

[Amphora](https://github.com/amphoralabs/amphora) is an open-source AI security gate for Kubernetes. It
enforces access, isolation, residency and release controls for AI model serving on shared GPU clusters:

- **Access:** callers authenticate with client certificates, and each tenant can reach only its own models.
- **Isolation:** tenancy classes decide who may share a node or a GPU, and model pods are reachable only
  through the proxy.
- **Residency:** models run only on nodes in their allowed regions.
- **Release:** a new model version takes traffic only after passing its health and canary checks.

Every check fails closed. Learn more at [amphora.sh](https://amphora.sh).
