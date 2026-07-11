---
name: monitoring-observability
description: Monitoring and observability setup. Use when the user asks about monitoring, logging, metrics, alerting, or observability. Triggers on monitoring, logging, metrics, alerting, observability, Grafana, Prometheus, Datadog.
---

# Monitoring & Observability

## Three Pillars
1. **Logs**: Structured logging (JSON)
2. **Metrics**: Counters, gauges, histograms
3. **Traces**: Request flow across services

## Key Metrics (RED)
- **Rate**: Requests per second
- **Errors**: Error rate
- **Duration**: Response time (p50, p95, p99)

## Logging Best Practice
```python
import structlog
logger = structlog.get_logger()
logger.info("user_created", user_id=123, email="user@example.com")
```

## Alerting Rules
- Alert on symptoms, not causes
- Set thresholds based on SLOs
- Avoid alert fatigue (too many alerts)
- Include runbook links in alerts

## Tools
- Logs: ELK, Loki, CloudWatch
- Metrics: Prometheus, Datadog, CloudWatch
- Traces: Jaeger, Zipkin, X-Ray
- Dashboards: Grafana, K