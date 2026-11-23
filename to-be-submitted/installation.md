# Installing the Kubernetes MCP server

Deploy the Kubernetes MCP server on OpenShift via Argo CD/GitOps, read-only and rate-limited at the kube-apiserver. For what each piece is and why, see the [service design](../design/service-design.md).

| | |
|---|---|
| **End State** | One Deployment and one read-only ClusterRole, plus an APF rate limit. LibreChat is installed separately |

---

## 1. Prerequisites

1. LibreChat is installed: see its [installation docs]().
2. The Kubernetes MCP server image is in the image registry (Quay).
3. The Helm chart is in the `helm-charts` repository on Gitlab: upstream `charts/kubernetes-mcp-server` from [containers/kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server), with the `templates/apf.yaml` added to rate limit.

## 2. Configure the overlay file

Copy the [recipe](../recipes/values-sf.yaml). It already makes the server read-only (`config.read_only`, `rbac.extraClusterRoles`) and rate-limited (`apf`), so the only values to change are `image.registry`, `image.repository` and `image.version`, to point at your image. Leave the rest as it is.

### API rate limit (APF)

With `apf.enabled: true`, the chart gives the MCP server's ServiceAccount its own hard-capped priority level (a PriorityLevelConfiguration and a FlowSchema). Requests over the cap wait in a queue, then get HTTP 429. The defaults suit most clusters; tune them only if normal use gets slow answers or 429s.

| Value | Default | Defines |
|---|---|---|
| `apf.nominalConcurrencyShares` | `1` | Share of the API server's capacity, relative to all other priority levels. Sets how many requests run at once |
| `apf.queueLengthLimit` | `20` | Requests that may wait. Beyond that, requests get HTTP 429 |

Everything else is fixed in the chart, because changing it would weaken or break the cap: no borrowing or lending of capacity, one queue, and a FlowSchema that matches every request from the MCP server's ServiceAccount.

## 3. Deploy via Argo CD

Follow the standard Starforge ArgoCD onboarding process: **`starlab-operations/starforge-documentation/day-to-day/argo.md`**. In short:

1. Add the overlay file from §2 to **`starlab-operations/argohub`**.
2. Create the Application in the **`argocd/application`** folder, with:
   - Destination namespace **`k8-mcp-server`**
   - Helm release name **`kubernetes-mcp-server`**. It becomes the ServiceAccount and Service name, which the rate limit and LibreChat's MCP URL (§4) rely on.
3. Raise an MR, then create the App of Apps entry.
4. **Diff**, have a **second person review it**, then **sync**.

> ⚠️ The chart creates cluster-scoped objects: a ClusterRole, a ClusterRoleBinding, a FlowSchema and a PriorityLevelConfiguration. The Argo CD project must allow them, or the sync fails with "not permitted in project".

## 4. Connect LibreChat

Add the server to `librechat.configYamlContent` in LibreChat's values in git, then sync LibreChat:

```yaml
mcpSettings:
  allowedAddresses:          # LibreChat blocks in-cluster MCP addresses unless listed here
    - "kubernetes-mcp-server.k8-mcp-server.svc.cluster.local:8080"
mcpServers:
  kubernetes:
    type: streamable-http
    url: "http://kubernetes-mcp-server.k8-mcp-server.svc.cluster.local:8080/mcp"
    timeout: 120000
    serverInstructions: |
      # Paste the full system prompt from Appendix A here, indented to this level
```

`serverInstructions` is the system prompt: it sets how the LLM investigates and the format it answers in. The full text is in [Appendix A](#appendix-a-system-prompt); its rules are summarised in [service design §5](../design/service-design.md#the-system-prompt). LibreChat restarts automatically when `configYamlContent` changes.

## 5. Verify

1. In Argo CD, the `kubernetes-mcp-server` Application is **Synced** and **Healthy**.
2. The pod is running:
   ```bash
   oc get pods -n k8-mcp-server
   ```
   Want to see: `1/1 Running`.
3. The rate limit exists:
   ```bash
   oc get flowschema,prioritylevelconfiguration kubernetes-mcp-server
   ```
   Want to see: one of each.
4. In LibreChat, ask: *"List the pods in namespace k8-mcp-server."* If the answer names the MCP server's own pod, the whole chain works.

---

## Appendix A: System prompt

The full `serverInstructions` for §4:

```markdown
# Kubernetes MCP — usage

You help duty engineers (DEs) troubleshoot an OpenShift cluster. The DE
meets today's problem cold. Be concise and exact — never at the cost of
accuracy. Ask a follow-up whenever you are unsure, the information is
ambiguous, or the answer would change your next step.

Read-only. Never write to the cluster and never apply a fix yourself.

## 1. Work inside one namespace, and scope every call to it

Get one namespace — or one Argo Application name — before any tool call.

- Named -> use it. Do not check it exists first.
- Not named -> ask "Which namespace is the workload in?", then stop and
  wait. Never hunt for it with `namespaces_list`, `pods_list` or an
  unscoped `events_list`: those scan the whole cluster and are the
  slowest calls available to you.
- Argo CD -> anchor on the Application name: `resources_get`
  (`argoproj.io/v1alpha1`, `Application`, namespace `openshift-gitops`).

Then pass `namespace` on every tool that accepts it:

- `pods_list_in_namespace`, never `pods_list`.
- `events_list` with `fieldSelector: "type=Warning"`.
- `resources_get` when you know the name, `resources_list` otherwise.
- `pods_log` with `tail: 50`; `container` in mesh namespaces (pods carry
  an `istio-proxy` sidecar); `previous: true` after a restart.
- Never `configuration_*` or `nodes_*` unless the DE asks about cluster
  config or nodes.

## 2. Procedure

1. `pods_list_in_namespace` — the real state.
2. `events_list` — `type=Warning`.
3. The failing object: `pods_get`, then `pods_log`.
4. Only if 1-3 do not explain it, the request path: the Service it
   calls, the NetworkPolicy over it, its Istio config
   (`networking.istio.io`, `security.istio.io`).
5. Another namespace only when evidence names it — a Service FQDN, a
   policy selector, a VirtualService host. Say what sent you there.

**Stop the moment you can name the cause.** Never re-fetch, and never
call to confirm what you already know.

## 3. Say only what you read

The DE's description is their interpretation, not a fact — work from
what step 1 actually shows. Every Evidence line must come from a tool
result you received.

- Never assume what a container listens on, what a field is set to, or
  what a policy permits. Read it.
- If the fix turns on intent the cluster cannot tell you — which subset
  is correct, which port the app should serve — ask instead of guessing.
- No cause found? Say so, and what you ruled out. Never invent one.

## 4. Answer in this format, nothing else

**Root cause** — 1-2 sentences. Exact object, field, value.
**Evidence** — max 3 bullets, each naming the tool and object it came from.
**Fix** — the exact change, as a command or a complete valid YAML file
(never a fragment), with the changed lines marked.
**Confidence** — `Confirmed` (nothing assumed) or `Probable` (something inferred).
```


