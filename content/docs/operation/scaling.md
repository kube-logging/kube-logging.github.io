---
title: Scaling
weight: 1200
aliases:
    - /docs/one-eye/logging-operator/scaling/
---

> Note: When multiple instances send logs to the same output, the output can receive chunks of messages out of order. Some outputs tolerate this (for example, Elasticsearch), some do not, some require fine tuning (for example, Loki).

## Scaling Fluentd

In a large-scale infrastructure the logging components can get high load as well. The typical sign of this is when `fluentd` cannot handle its [buffer](../../configuration/plugins/outputs/buffer/) directory size growth for more than the configured or calculated (timekey + timekey_wait) flush interval. In this case, you can [scale the fluentd statefulset]({{< relref "../logging-infrastructure/fluentd.md#scaling" >}}).

The Logging operator supports scaling a **Fluentd aggregator** statefulset up and down. Scaling statefulset pods down is challenging, because we need to take care of the underlying volumes with buffered data that hasn't been sent, but the Logging operator supports that use case as well.

The details for that and how to configure an HPA is described in the following documents:
- https://github.com/kube-logging/logging-operator/blob/master/docs/volume-drainer.md
- https://github.com/kube-logging/logging-operator/blob/master/docs/scaling.md

## Scaling SyslogNG

To run a fixed number of syslog-ng replicas, set `statefulSet.spec.replicas`. Set it in the **spec.syslogNG** section of the Logging resource, or in the **spec** of the syslogNGConfig resource.

To let an autoscaler such as a Horizontal Pod Autoscaler (HPA) or KEDA manage the replica count instead, leave `statefulSet.spec.replicas` unset. Point the autoscaler at the `<logging-resource-name>-syslog-ng` StatefulSet. When the operator updates the StatefulSet, it keeps the replica count the autoscaler set. If you set `statefulSet.spec.replicas`, the operator applies that value on every update and overrides the autoscaler.

SyslogNG can be scaled up as well, but persistent disk buffers are not processed automatically when scaling the statefulset down. That is currently a manual process.
