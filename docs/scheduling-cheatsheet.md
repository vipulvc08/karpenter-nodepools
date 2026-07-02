# Scheduling cheatsheet

Which tolerations / nodeSelectors do you add to a workload to land on the right pool?

## General purpose (default)

Nothing. If a pod has no matching taint toleration, Karpenter puts it here.

## Spot pool

```yaml
tolerations:
  - key: workload
    value: spot
    effect: NoSchedule
nodeSelector:
  workload: spot
```

Only use for interruption-tolerant workloads: CI runners, batch jobs, dev/QA services, replayable consumers.

## ARM / Graviton pool

Your container image must be ARM-native (multi-arch manifest or `--platform=linux/arm64`).

```yaml
tolerations:
  - key: arch
    value: arm64
    effect: NoSchedule
nodeSelector:
  arch: arm64
```

## Memory-intensive / DB pool

```yaml
tolerations:
  - key: workload
    value: db
    effect: NoSchedule
nodeSelector:
  workload: db
```

Combine with anti-affinity so replicas spread across AZs:

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: mongodb
        topologyKey: topology.kubernetes.io/zone
```

## Common mistakes

- **Forgetting the nodeSelector.** Toleration alone lets a pod *tolerate* the taint but doesn't *steer* it toward the pool. Karpenter may still put you on general-purpose. Always pair toleration + nodeSelector.
- **Setting `requests.memory` too low on DB pods.** Karpenter provisions to `requests`, not `limits`. If MongoDB requests 4Gi but actually uses 24Gi, you'll OOM.
- **No `podAntiAffinity` on stateful sets.** Two MongoDB replicas on the same node is a single point of failure — one drain kills quorum.
