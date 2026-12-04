# ADR-02: Deploy one LibreChat and one Kubernetes MCP server per cluster

| **Metadata**       | **Value**                                          |
|--------------------|-----------------------------------------------------|
| **Status**         | Proposed                                            |
| **Authors**        | @wenbierrr                                          |
| **Decision Date**  | 2026-12-03                                          |
| **Source**         | [service-design.md §10](../design/service-design.md#10-deployment-shape) |

---

## Context

[ADR-01](adopt-librechat-and-kubernetes-mcp.md) adopted LibreChat with the Kubernetes MCP server. What remains open is where it runs, because there are several clusters to cover. Either one LibreChat and one MCP server run inside each cluster, or one central LibreChat reaches every cluster. A central LibreChat can do that in two ways: through one MCP server that holds a credential for every cluster (the MCP server can load several clusters from a kubeconfig), or through an MCP server in each cluster, exposed so that the central LibreChat can call it. Whichever path crosses a cluster boundary carries read access to that whole cluster, except Secrets. That is because the MCP server reads as its own ServiceAccount, not as the DE, and its `/mcp` endpoint has no authentication by default.

## Decision

**Run one LibreChat and one Kubernetes MCP server inside each cluster, so that nothing crosses a cluster boundary.**

- **No kube-apiserver is exposed across clusters.** Each MCP server reaches its own cluster's API server from inside the cluster. A central MCP server would need port 6443 of every cluster opened to it.
- **No unauthenticated endpoint is exposed across clusters.** `/mcp` stays a ClusterIP Service that only pods in the same cluster can reach. A central LibreChat would need every cluster's `/mcp` exposed through a Route, and anyone who reached that Route could read the cluster.
- **No single credential or login reads every cluster.** Each MCP server uses its own cluster's ServiceAccount token, which the kubelet mounts, rotates and binds to the pod. A central MCP server would instead keep a token for every cluster in one kubeconfig. And because LibreChat does not pass the DE's identity to the MCP server, one LibreChat login would read every cluster.
- **A failure stays in one cluster.** An outage, a looping LLM or a prompt injection affects one cluster only.
- **The LLM cannot query the wrong cluster.** Each instance sees exactly one cluster, so there is nothing to choose. A multi-cluster MCP server makes the LLM pick a cluster on every call. 

## Consequences

### Positive

- **Network boundaries stay as they are.** There are no new firewall rules, Routes or cross-cluster paths to approve and maintain.
- **Each cluster's guardrails stand alone.** The read-only ClusterRole, the APF rate limit and the detection queries each cover one cluster's API server and audit log.
- **The rollout goes one cluster at a time.** Stg goes first, then each remaining cluster, and each can be rolled back on its own.
- **No scaling work needed.** Each cluster's LibreChat serves only that cluster's DEs, so one pod of each component is sufficient.

### Trade-offs we accept

- **Many installs.** Every cluster runs two Helm releases to deploy and upgrade.
- **No cross-cluster view.** An issue that spans two clusters takes two chats, in two LibreChats, and each cluster's MongoDB keeps only its own conversations. Reviewing a multi-cluster incident means looking in several places.
- **The DE must use the right instance.** To investigate a cluster, the DE opens that cluster's LibreChat.
- **Each cluster pays the footprint.** LibreChat, MongoDB and Meilisearch run on every cluster.

### What this triggers

- **One Argo CD Application per release per cluster**, all using the same chart and overlay.
- **A new ADR if a central LibreChat is ever needed for multi-cluster troubleshooting.** Two things must be in place first:
  - **The MCP server checks who is calling and reads as that DE, instead of as its own ServiceAccount**, so that exposing it outside its cluster no longer gives open read access.
  - **A network path from the central LibreChat to each cluster's MCP server**, approved for every cluster.
