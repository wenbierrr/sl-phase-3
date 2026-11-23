# Upgrading the Kubernetes MCP server

Upgrade the Kubernetes MCP server image or its Helm chart via Argo CD/GitOps. For the first install, see the [installation guide](installation.md).

---

## 1. Upgrade the image

1. Pull the new release from `quay.io/containers/kubernetes_mcp_server`, bring it into the air-gapped environment and push it to Quay **tagged with the corresponding release version**.
2. In the values overlay in **`starlab-operations/argohub`**, set `image.version` to that tag.
3. Raise an MR, then **diff**, have a **second person review it**, then **sync**.

Upgrade stg first and verify (§3), then the other clusters.

> ⚠️ Always use a new tag.

## 2. Upgrade the chart (if needed)

Only needed when upstream has changed `charts/kubernetes-mcp-server`. Most releases only change the image.

1. Copy the new upstream chart into the **`helm-charts`** repository.
2. Add **`templates/apf.yaml`**. Without it, the rate limit is removed.
3. Configure the values overlay, render the chart it and check that nothing is missing:

   ```bash
   helm template kubernetes-mcp-server <chart-dir> -n k8-mcp-server -f values-sf.yaml | grep -E 'read_only|image:|kind: (FlowSchema|PriorityLevelConfiguration)'
   ```

   Want to see:
   - `read_only = true`
   - `image:` with your Quay image and the new tag
   - `kind: FlowSchema` and `kind: PriorityLevelConfiguration` (the rate limit)

   If any is missing, upstream renamed a values key: update the overlay to match.
4. Raise an MR, then **diff**, **review** and **sync**.

## 3. Verify

Run the checks in [installation §5](installation.md#5-verify).

## 4. Roll back

Revert the MR and sync. The MCP server is stateless, so nothing needs migrating and the old version is back as soon as its pod is running.


---
 🗓️ *Last Updated: 23/11/2026*
