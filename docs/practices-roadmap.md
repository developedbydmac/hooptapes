# Practices roadmap

The DevOps and SRE practices HoopTapes is meant to show, when each one lands, and what
proves it. Sprints follow the plan: the foundation in Sprint 1, EKS with Helm and Argo CD
in Sprint 4 (see [ADR-003](adr/003-compute.md)), go-live with real users in Sprint 6.
Move a row if the plan moves. A practice counts as done only when its evidence is linked
in the README.

| Practice | What it means here | When | Evidence that it's done |
|---|---|---|---|
| Platform thinking | One shared GitHub Actions workflow (build, test, scan, deploy through OIDC) that every HoopTapes service calls, so a new service gets the whole pipeline by declaring its name | Sprint 1, with the first service | The reusable workflow file, and a second service using it unchanged |
| SLOs and error budgets | `docs/slo.md` defines each SLO as good events divided by valid events, the error budget it allows, and a burn-rate alarm to SNS | First SLO in Sprint 1 (feed freshness), the user-facing alert SLO at go-live in Sprint 6 | `docs/slo.md`, the alarm in Terraform, one month of real numbers |
| Supply-chain security | Every image is scanned, gets an SBOM, and is signed in CI. Only signed images are deployed | Scan from Sprint 1; SBOM and signing with the first container image; signature check at deploy in Sprint 4 | The CI step, a signed image in ECR, a deploy refused for an unsigned image |
| GitOps | Argo CD deploys the EKS services from the `k8s/` folder. A merged pull request is the only way to change what runs | Sprint 4 | Argo CD synced, and a change made by pull request instead of `kubectl` |
| Canary releases | Argo Rollouts sends a small share of traffic to a new alerts-service version, watches the SLO metric, and rolls back on its own if it gets worse | Sprint 5, once Argo CD works | A rollout that promoted, and one that rolled back on purpose |
| Tracing | OpenTelemetry follows one score update from the poller through the queue to the alert that goes out | Sprint 5, once there is more than one service | A trace screenshot showing every hop and its timing |

## How each practice changes the build

The foundation being built now plans one GitHub Actions workflow: build the poller image, scan
it, push it to ECR, and deploy it to ECS Fargate through OIDC with Terraform. Logs go to
CloudWatch, a metric filter feeds an alarm, and the alarm emails through SNS. Each practice
adds to that flow instead of replacing it.

| Practice | In the foundation | What it adds to the build | Where the change lives |
|---|---|---|---|
| Platform thinking | One workflow, written for the poller | The steps move into a reusable workflow (`workflow_call`). The poller's workflow becomes a few lines that call it with the service name, and later services call the same one | `.github/workflows/` |
| SLOs and error budgets | One alarm that fires when the feed breaks or goes stale | The stale-feed alarm becomes the feed freshness SLO: a target, an error budget, and fast and slow burn-rate alarms beside the existing alarm | `docs/slo.md`, the alarm module in `infra/` |
| Supply-chain security | Image scan in CI | Right after the scan, CI writes an SBOM and signs the image before it's pushed. From Sprint 4 the deploy checks the signature first | The workflow; an admission policy on EKS |
| GitOps | Terraform applies from CI | Terraform still builds AWS (network, EKS, ECR, alarms). For the alerts service on EKS, CI stops at "image pushed" and updates the tag in `k8s/`; Argo CD sees the merged change and deploys it. The poller stays on ECS | `k8s/` (Helm values), Argo CD on EKS |
| Canary releases | A deploy replaces the old version all at once | The alerts service's Deployment becomes an Argo Rollout: a small share of traffic first, an analysis step that reads the SLO metric, then promote or roll back | `k8s/` (Rollout and AnalysisTemplate) |
| Tracing | Structured logs only | The poller and alerts service send OpenTelemetry spans, so one score update can be followed from feed to alert | Service code, a collector, a trace viewer |

### The pipeline, start to finish

```
 pull request ─▶ build ─▶ test ─▶ scan ─▶ SBOM + sign ─▶ push to ECR
                                                            │
               ┌────────────────────────────────────────────┴───────────┐
               ▼                                                         ▼
   poller: Terraform deploys to ECS          alerts service: CI updates the tag in k8s/
   through OIDC (foundation)                 ─▶ Argo CD syncs to EKS
                                             ─▶ Rollout: canary, check the SLO,
                                                promote or roll back
               │                                                         │
               └───────────────▶ SLO burn-rate alarms ─▶ SNS ◀───────────┘
                                 traces show where the time went
```

The foundation covers build, test, scan, push, the ECS deploy and the single alarm.
Everything else arrives in the sprint the table at the top gives it.

## How the pieces fit

The SLO decides what "healthy" means, the canary uses that SLO to decide whether a release
continues, tracing shows where the time goes when it doesn't, and GitOps plus signed images
make every change traceable to a reviewed pull request. That chain is the story for
interviews.

## Keep it small

Each row is one or two build sessions, not a new project. If time runs short, the order to
cut is tracing, then canary releases. The other four come first.
