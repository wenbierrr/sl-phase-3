# AI troubleshooting tool: user guide

An AI tool in LibreChat that reads the cluster on the DE's behalf and works back to a root cause and a fix. It can only read: **the DE** decides whether to apply the fix.

> ⚠️ **The DE never pastes Secrets, tokens or passwords into the chat.**

---

## 1. Getting started

1. The DE starts a **new chat**, opens **MCP Servers** in the chat box and selects **kubernetes**.
2. The DE asks their question. Ideally, the DE keeps to one problem per chat -> an unrelated issue gets a new chat.

## 2. Asking a good question

A good question says **where** the problem is and **what** the DE sees. The namespace (or the Argo CD Application) matters most. Without it, the AI tool asks for it before doing anything.

| Instead of | The DE asks |
|---|---|
| *"Why is my app broken?"* | *"Pods in namespace `payments` are in CrashLoopBackOff. Why?"* |
| *"Check the cluster for problems."* | *"Service `orders` in namespace `shop` returns 503 through the gateway. Why?"* |
| *"Argo is broken."* | *"Argo CD Application `payments-api` is OutOfSync and won't sync. Why?"* |

While it investigates, the AI tool may ask follow-up questions when the cluster can't tell it something, such as which port the app should serve.

## 3. Reading the answer

Every answer has the same four parts:

| Part | What it tells the DE |
|---|---|
| **Root cause** | The exact object and field at fault |
| **Evidence** | Up to 3 points, each naming the tool and object it came from |
| **Fix** | The exact command or complete YAML to apply, with the changed lines marked |
| **Confidence** | `Confirmed`: nothing was assumed. `Probable`: something was inferred, so the DE checks it before applying |

**Before applying a fix,** the DE checks that the Evidence matches what they see themselves, especially when Confidence is `Probable`. The DE applies it the normal way: through git and Argo CD for anything GitOps-managed.

## 4. What it can and can't do

| Can help with | Can't |
|---|---|
| Pods that won't start, crashloop or can't be reached | Change anything in the cluster |
| Following the evidence into another namespace | Read Secrets, or Helm release history (stored in Secrets) |
| Istio: sidecars, routing, mTLS, AuthorizationPolicy | `exec` into pods, port-forward, or inspect Envoy live (`istioctl proxy-config`) |
| Argo CD Applications that won't sync | See git: it sees what is running, not what the repository says |


## 5. When something goes wrong

| The DE sees | Meaning | The DE |
|---|---|---|
| A tool error mentioning **403 / forbidden** | The AI tool isn't allowed to read that, e.g. a Secret | Checks it themselves |
| *"Cannot read the cluster"*, or every tool call fails | The MCP server is down | Contacts the platform team |
| Slow answers, or errors mentioning **429** | The AI tool hit its API rate limit | Waits a minute and asks again |
| The answer looks wrong | It reasoned from incomplete evidence | Asks it to show what it read, or gives it more context |

---
 🗓️ *Last Updated: 23/11/2026*
