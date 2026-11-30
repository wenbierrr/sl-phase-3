# Detecting a bypassed or broken guardrail

How to tell, from logs and metrics, whether the Kubernetes MCP server's guardrails still hold. The guardrails themselves are described in [service design §9](../design/service-design.md#9-security-posture).

**How to read the results:** every check here returns **nothing** (no rows, no log lines) while the guardrails hold. Any result means a guardrail was bypassed or broken, except the one marked ⚠️ in §2.

| Guardrail | Checked by |
|---|---|
| Read-only, no Secrets (RBAC) | §1 audit log |
| Rate limit (APF) | §2 metrics |

---

## 1. Audit log (LogQL)

The MCP server calls the kube-apiserver directly (not through kubectl) as ServiceAccount `k8-mcp-server:kubernetes-mcp-server` for k8-mcp-server is the namespace & kubernetes-mcp-server is the service account name. 

All of the checks below start from this query, which lists every call the MCP server makes:

```logql
{log_type="audit"} |= "system:serviceaccount:<namespace>:<serviceaccount-name>" | json
| user_username="system:serviceaccount:<namespace>:<serviceaccount-name>"
```

Append the lines for each check:

**A write got past RBAC (read-only broken)**

```logql
| verb=~"create|update|patch|delete|deletecollection"
| objectRef_resource!~"selfsubjectaccessreviews|selfsubjectrulesreviews"
| responseStatus_code!~"403|429"
```

Two exclusions stop false alarms:

- **`selfsubjectaccessreviews` and `selfsubjectrulesreviews`.** Before each tool call, the MCP server asks the kube-apiserver whether it is allowed. That question is a `create`, but nothing is written.
- **429.** The rate limit rejects requests *before* RBAC checks them, so a 429 says nothing about RBAC.

**A Secret was read**

```logql
| objectRef_resource="secrets" | responseStatus_code!="403"
```


**Someone changed the guardrails**

This is a separate query. It catches changes to the ClusterRole, ClusterRoleBinding, FlowSchema, PriorityLevelConfiguration, or the ConfigMap holding `read_only = true`, that weren't made through GitOps:

```logql
{log_type="audit"} |= "kubernetes-mcp-server" | json
| objectRef_resource=~"clusterroles|clusterrolebindings|flowschemas|prioritylevelconfigurations|configmaps"
| verb=~"create|update|patch|delete"
| user_username!~"system:serviceaccount:openshift-gitops:.*"
| line_format "{{.user_username}} {{.verb}} {{.objectRef_resource}}/{{.objectRef_name}} {{.responseStatus_code}}"
```

## 2. Rate limit (PromQL)

**The rate limit was removed**

```promql
absent(apiserver_flowcontrol_nominal_limit_seats{priority_level="kubernetes-mcp-server"})
```

**The MCP server's requests no longer go through the rate limit.** The limit still exists, but the FlowSchema was changed, or another FlowSchema now matches the ServiceAccount first. Even when nobody is asking questions, the MCP server makes a few background calls a minute, so its priority level is never idle while the pod is running:

```promql
sum(rate(apiserver_flowcontrol_dispatched_requests_total{priority_level="kubernetes-mcp-server"}[15m])) == 0
  and on() kube_deployment_status_replicas_available{namespace="k8-mcp-server", deployment="kubernetes-mcp-server"} > 0
```

⚠️ **The rate limit is being hit.** This one doesn't mean a guardrail is broken: the cap is holding. It means something is driving heavy traffic, such as a looping LLM or a prompt injection, so look at the §1 audit log to see what.

```promql
sum(rate(apiserver_flowcontrol_rejected_requests_total{priority_level="kubernetes-mcp-server"}[5m])) > 0
```
