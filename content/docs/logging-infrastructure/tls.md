---
title: TLS encryption
weight: 800
aliases:
    - /docs/one-eye/logging-operator/configuration/tls/
---

To use TLS encryption in your logging infrastructure, you have to configure encryption:

- for the log collection part of your logging pipeline (between Fluent Bit and Fluentd or Fluent bit and syslog-ng), and
- for the output plugin (between Fluentd or syslog-ng and the output backend).

For configuring the output, see the documentation of the output plugin you want to use at {{% xref "/docs/configuration/plugins/outputs/_index.md" %}}.

For Fluentd and Fluent Bit, you can configure encryption in the `logging` resource using the following parameters:

| Name                    | Type           | Default | Description |
|-------------------------|----------------|---------|-------------|
| enabled | bool | "Yes" | Enable TLS encryption |
| secretName | string | "" | Kubernetes secret that contains: **tls.crt, tls.key, ca.crt** |
| sharedKey | string | "" | Shared secret for fluentd authentication |

For example:

```yaml
apiVersion: logging.banzaicloud.io/v1beta1
kind: Logging
metadata:
  name: default-logging-tls
spec:
  fluentd:
    tls:
      enabled: true
      secretName: fluentd-tls
      sharedKey: example-secret
  fluentbit:
    tls:
      enabled: true
      secretName: fluentbit-tls
      sharedKey: example-secret
  controlNamespace: logging
```

For other parameters of the logging resource, see {{% xref "/docs/configuration/crds/v1beta1/logging_types.md" %}}.

## Verify the Fluentd certificate in Fluent Bit (mutual TLS)

When TLS is enabled, Fluentd requires Fluent Bit to present a client certificate signed by the CA in the Fluentd secret. By default, Fluent Bit doesn't check the certificate of Fluentd. To make both sides authenticate each other, set the following options in the `tls` section of the Fluent Bit configuration. They work the same in the `fluentbit` section of the `logging` resource and in the `FluentbitAgent` resource.

| Name | Type | Default | Description |
|------|------|---------|-------------|
| verify | bool | false | Verify the Fluentd server certificate against the `ca.crt` file of the Fluent Bit secret. |
| verifyHostname | bool | false | Also check that the Fluentd server certificate is issued for the host that Fluent Bit connects to. Requires `verify`. |
| vhost | string | "" | Hostname that Fluent Bit sends as TLS Server Name Indication (SNI) and checks when `verifyHostname` is `true`. |

To set up mutual TLS:

1. Make sure that the `ca.crt` file of the Fluent Bit secret contains the CA that signed the Fluentd server certificate. For example, issue both certificates from the same CA. If Fluent Bit doesn't trust the CA of the Fluentd certificate, the connection fails and no logs reach Fluentd.
1. If you enable `verifyHostname`, include the name that Fluent Bit checks in the Subject Alternative Names (SANs) of the Fluentd server certificate. If you set `vhost`, Fluent Bit checks that name. Otherwise, it checks the host it connects to:

    - By default, the Fluentd service, for example, `default-logging-tls-fluentd.logging.svc.cluster.local`, or the value of `targetHost` if you set it.
    - If you set `enableUpstream: true`, each Fluentd pod, for example, `default-logging-tls-fluentd-0.default-logging-tls-fluentd-headless.logging.svc.cluster.local`. Include the name of every Fluentd pod in the certificate, including pods added when Fluentd scales up. A certificate that contains only the service name fails the check.
1. Set `verify`, and optionally `verifyHostname`, in the Fluent Bit configuration. If you set `verifyHostname` without `verify`, the operator logs an error and doesn't update the Fluent Bit configuration until you also set `verify`.

For example:

```yaml
apiVersion: logging.banzaicloud.io/v1beta1
kind: Logging
metadata:
  name: default-logging-tls
spec:
  fluentd:
    tls:
      enabled: true
      secretName: fluentd-tls
      sharedKey: example-secret
  fluentbit:
    tls:
      enabled: true
      secretName: fluentbit-tls
      sharedKey: example-secret
      verify: true
      verifyHostname: true
  controlNamespace: logging
```
