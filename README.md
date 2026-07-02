# karpenter-nodepools

Real Karpenter `NodePool` and `EC2NodeClass` configs I use in production EKS, sanitised.

Backs the cost-optimisation work I do at Intangles Lab — where a mix of general-purpose, spot, ARM/Graviton, and memory-intensive NodePools keep the cluster spend ~30% lower than a single blanket managed node group.

If you're rolling Karpenter for the first time and want a starting point that isn't just "one NodePool with everything," this is it.

---

## What's in here

| Pool | Purpose | Instance families | Capacity type |
|---|---|---|---|
| [`general-purpose`](nodepools/general-purpose.yaml) | Default for most stateless workloads | `m6i`, `m6a`, `m7i`, `m7a` | on-demand + spot mix |
| [`spot-workloads`](nodepools/spot-workloads.yaml) | Batch, dev, CI runners, anything interruption-tolerant | `m5`, `m6i`, `c6i`, `c7i` | 100% spot |
| [`arm64-graviton`](nodepools/arm64-graviton.yaml) | ARM-native workloads for ~15–20% cost saving | `m7g`, `c7g` | on-demand + spot mix |
| [`memory-intensive`](nodepools/memory-intensive.yaml) | MongoDB, PostgreSQL, ScyllaDB shards | `r6i`, `r7i`, `x2iedn` | on-demand only |

Each NodePool references an `EC2NodeClass` under `nodeclasses/` — one for AL2023 x86, one for AL2023 Graviton.

## Design notes

I picked this pool split after a few things bit me running a "one big NodePool" setup:

1. **Databases on spot is a bad idea.** MongoDB replica sets survive one interruption; two at once (spot reclaim) can lose quorum. Memory-intensive pool is on-demand only.
2. **Karpenter's default consolidation is aggressive.** With mixed workloads on one pool, it kept trying to pack DB pods next to noisy CPU-heavy pods, tanking p99 latency. Splitting pools stops that.
3. **Graviton is real money.** Once we identified the workloads that compile clean on ARM, moving them to a dedicated Graviton pool saved ~18% on those workloads' EC2 bill. But you *have* to schedule them explicitly (see the taints in `arm64-graviton.yaml`) — otherwise x86-only workloads land there and CrashLoop.
4. **Spot pools need heavier disruption budgets.** Setting `disruption.consolidationPolicy: WhenEmpty` on the spot pool (not `WhenUnderutilized`) avoids Karpenter flapping when spot reclaims are already churning the pool.

Real numbers from the last quarter — take with a grain of salt, they're workload-dependent:

| Pool | Avg node lifetime | % of cluster spend | Interruption rate |
|---|---|---|---|
| general-purpose | ~8 days | 45% | n/a (mostly on-demand) |
| spot-workloads | ~2 days | 25% | ~5% weekly |
| arm64-graviton | ~5 days | 15% | ~2% weekly |
| memory-intensive | ~30 days (stable) | 15% | 0% |

## Install

Assumes Karpenter v1.0+ is already installed via Helm and has the IAM permissions to launch EC2 instances.

```bash
# apply node classes first (NodePools reference them)
kubectl apply -f nodeclasses/

# then node pools
kubectl apply -f nodepools/
```

Verify Karpenter picks them up:

```bash
kubectl get nodepools
kubectl get ec2nodeclasses
```

Then schedule a test pod against each and watch a node get provisioned:

```bash
kubectl run test-spot --image=nginx --overrides='{"spec": {"nodeSelector": {"workload": "spot"}}}'
kubectl get nodes -L karpenter.sh/nodepool -w
```

## What this repo is *not*

- **Not the Karpenter install.** Use the official Helm chart — this repo assumes the controller is already running.
- **Not IAM.** The IAM role Karpenter uses to launch instances is out of scope. See the Karpenter docs.
- **Not a cost dashboard.** For that, pair with [`EKS-Instance-Cost-Optimizer`](https://github.com/vipulvc08/EKS-Instance-Cost-Optimizer) and Grafana.

## Related repos

- [`EKS-Instance-Cost-Optimizer`](https://github.com/vipulvc08/EKS-Instance-Cost-Optimizer) — picks the cheapest EC2 instance types for EKS
- [`eks-upgrade-runbook`](https://github.com/vipulvc08/eks-upgrade-runbook) — zero-downtime EKS 1.33 → 1.34 upgrade
- [`k8s-rbac-template`](https://github.com/vipulvc08/k8s-rbac-template) — per-team RBAC Helm chart

## License

MIT.
