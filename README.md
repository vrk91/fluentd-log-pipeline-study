# Fluentd Log Pipeline Study

> ⚠️ **Learning Project** — Personal study of Fluentd log collection,
> filtering, routing, and transformation. Not production code.

## What This Covers

| Directory | What I Studied |
|-----------|---------------|
| `configs/inputs/` | Kubernetes container log collection via tail plugin |
| `configs/filters/` | JSON parsing, metadata enrichment, PII redaction, noise dropping |
| `configs/outputs/` | Fan-out to Elasticsearch + GCS + Cloud Logging + Pub/Sub |
| `kubernetes/` | DaemonSet deployment with RBAC for metadata API access |

## The Pipeline I Studied

```
/var/log/containers/*.log (node)
          │
          ▼
    [tail input]  ← reads new lines, tracks position
          │
    [kubernetes_metadata filter]  ← adds pod name, namespace, labels
          │
    [parser filter]  ← extracts JSON fields from log message
          │
    [record_transformer]  ← adds environment, cluster name
          │
    [grep filter]  ← drops health check noise
          │
    [copy output]
    ├── Elasticsearch  (real-time search)
    ├── GCS            (long-term archive, cheaper)
    └── Cloud Logging  (security events → SCC)
```

## Key Things I Learned

**Buffer configuration matters most:** Without file-backed buffers, Fluentd
drops events when destinations are slow or down. `@type file` buffers writes
events to disk first — survives restarts and destination outages.

**Drop health check logs early:** /health is called every 10 seconds.
That's 864,000 log entries per day for 10 services. Drop them at the
grep filter before they reach Elasticsearch to save significant storage.

**Redact PII at source:** Don't trust downstream systems to handle PII.
Redact credit card numbers, SSNs, and email addresses in the filter stage
before logs leave the cluster. Easier to prevent than to clean up.

## Resources
- [Fluentd documentation](https://docs.fluentd.org/)
- [fluentd-kubernetes-daemonset](https://github.com/fluent/fluentd-kubernetes-daemonset)
- [Fluentd buffer configuration](https://docs.fluentd.org/configuration/buffer-section)
