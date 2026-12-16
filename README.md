# Zero-Trust Service Networking with Istio and Mutual TLS

[![Zero-Trust Service Networking with Istio](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[View SVG](docs/diagrams/architecture.svg) · [Download PNG](docs/diagrams/architecture.png) · [Edit in draw.io](docs/diagrams/architecture.drawio)

## The Business Problem

Network reachability alone should not let every pod call a protected service.

## What Was Built

EKS namespaces → Istio proxies → AuthorizationPolicy → Proxy telemetry. The diagram follows the implementation and verification sequence.

## Tools Used and What They Do

| Component | Responsibility |
| --- | --- |
| EKS namespaces | Separate test clients and destination. |
| Istio proxies | Authenticate peer workloads. |
| AuthorizationPolicy | Match the permitted principal. |
| Proxy telemetry | Check requests and TLS identity. |

## Step by Step

### Step 1 — Prepare the test

Deploy an isolated echo service and two clients with distinct service accounts. Capture a reachable baseline before applying authorization.

### Step 2 — Implement the control

Enable mutual TLS and allow one workload principal. Exercise identical requests from the allowed and denied clients.

### Step 3 — Verify the outcome

Inspect proxy telemetry for both principals and repeat after changing the test service account. Check which human roles can create workloads using that identity.

## Verification Command

Select the mesh namespace. This command shows policy configuration; replay approved, denied and plaintext requests to verify enforcement.

```bash
kubectl get authorizationpolicy -n "$NAMESPACE" -o yaml
```

## Proof It Works

Proxy counters identified mutual TLS and both successful and denied requests. Changing the control workload's service account changed its effective identity.

During policy rollback both meshed clients returned HTTP 200 while the plaintext connection was still reset. After reapplying the policy the approved caller returned 200, the control caller received 403, and plaintext still failed. This separates peer encryption from application authorization.

## Troubleshooting Lessons

Mutual TLS authenticates peers; policy decides which authenticated caller is allowed. Namespace permissions also determine who can launch a pod using an approved account.

## Scope and Closeout

The destination was an isolated echo service. The shared Orders application was outside the mesh test.

## Scaling and Tradeoffs

Workload identity supports precise service access rules but adds proxies and policy to troubleshoot. A trusted service account also depends on who can launch pods with that identity.

Roll out one service boundary at a time. Track proxy resource use, certificate renewal and the owners of policies that affect several namespaces.

## Before Production

Test an approved caller, a different authenticated caller and a plaintext caller during policy updates and rollback. Verify who may create workloads using the approved service account.

## Cost and Cleanup

Remove the fixture policies and namespaces. Check for other mesh users before removing shared controllers.
