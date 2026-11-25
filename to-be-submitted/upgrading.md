# Upgrading the Kubernetes MCP server

Upgrade the Kubernetes MCP server image or its Helm chart. For the first install, see the [installation guide](installation.md).

---

## 1. Upgrade the image

1. Pull the new release from `quay.io/containers/kubernetes_mcp_server` and push it to the image registry the cluster pulls from, **tagged with the corresponding release version**.
2. In the values overlay, set `image.version` to that tag.
3. Apply it the same way you deployed ([installation §3](installation.md#3-deploy)):

   ```bash
   helm upgrade --install kubernetes-mcp-server <chart> -n k8-mcp-server -f values-sf.yaml
   ```

   With GitOps (e.g. Argo CD), commit the overlay change, review the diff, then sync.

Upgrade a non-production cluster first and verify (§3), then the other clusters.

> ⚠️ Always use a new tag.

## 2. Upgrade the chart (if needed)

Only needed when upstream has changed `charts/kubernetes-mcp-server`. Most releases only change the image.

1. Replace the chart with the new upstream [`charts/kubernetes-mcp-server`](https://github.com/containers/kubernetes-mcp-server/tree/main/charts/kubernetes-mcp-server), wherever your deploy tool reads it from.
2. Add [`apf.yaml`](../recipes/manifests/apf.yaml) to its **`templates/`** folder. Without it, the rate limit is removed.
3. Configure the values overlay, render the chart and check that nothing is missing:

   ```bash
   helm template kubernetes-mcp-server <chart> -n k8-mcp-server -f values-sf.yaml | grep -E 'read_only|image:|kind: (FlowSchema|PriorityLevelConfiguration)'
   ```

   Want to see:
   - `read_only = true`
   - `image:` with your image and the new tag
   - `kind: FlowSchema` and `kind: PriorityLevelConfiguration` (the rate limit)

   If any is missing, upstream renamed a values key: update the overlay to match.
4. Apply it as in §1 step 3.

## 3. Verify

Run the checks in [installation §5](installation.md#5-verify).

## 4. Roll back

- **With Helm:**

  ```bash
  helm rollback kubernetes-mcp-server -n k8-mcp-server
  ```

- **With GitOps:** revert the commit and sync.

The MCP server is stateless, so nothing needs migrating and the old version is back as soon as its pod is running.


---
 🗓️ *Last Updated: 23/11/2026*
