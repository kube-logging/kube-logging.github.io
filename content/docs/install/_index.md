---
title: Install
weight: 100
aliases:
    - /docs/one-eye/logging-operator/deploy/
---

> Caution: The **master branch** is under heavy development. Use [releases](https://github.com/kube-logging/logging-operator/releases) instead of the master branch to get stable software.

## Prerequisites

- Logging operator requires Kubernetes v1.22.x or later.
- For the [Helm-based installation](#helm) you need Helm v3.8.1 or later.

> With the 4.3.0 release, the chart is now distributed through an OCI registry. <br>
  For instructions on how to interact with OCI registries, please take a look at [Use OCI-based registries](https://helm.sh/docs/topics/registries/).
  For instructions on installing the previous 4.2.3 version, see [Installation for 4.2](/4.2/docs/install). 


## Deploy Logging operator with Helm {#helm}

<p align="center"><img src="../img/helm.svg" alt="Logos" width="150"></p>
<p align="center">

{{< include-headless "deploy-helm-intro.md" >}}

1. {{< include-headless "helm-install-logging-operator.md" >}}

    {{< include-headless "note-helm-chart-logging-resource.md" >}}

## Pull images from a private registry {#private-registry}

If your cluster pulls images from a private registry or mirror, set the `global.registry` Helm value instead of overriding the image of every component:

- The chart uses the registry for the operator image and the test receiver image. It does so even if you set their repository in the values, such as `image.repository` or `testReceiver.image`. To pull these images from another registry, leave `global.registry` empty, set the full images in the values, and pass the [`--default-image-registry`](#images) argument in `extraArgs` instead.
- The chart passes the registry to the operator in the [`--default-image-registry`](#images) argument. The operator then pulls the default images of the components it deploys from that registry. This covers the images of Fluentd, Fluent Bit, syslog-ng, and their sidecars, such as the config reloaders and the drain watch image. It also covers the images of the HostTailer, EventTailer, and File Tailer Webhook extensions.
- If you set `logging.eventTailer.enabled`, the chart uses the registry for the image of the EventTailer it creates, as long as `logging.eventTailer.image.repository` keeps its default value. If you set another repository there, the chart uses it as it is. The tag in `logging.eventTailer.image.tag` applies in both cases.

`global.registry` doesn't apply to the images of the Telemetry Controller subchart that the chart installs when you set `telemetry-controller.install=true`. Set the subchart's own image values to pull them from your mirror.

Set the registry to a registry host, optionally with a port and a path, such as `mirror.example.com` or `harbor:5000/logging`. The host must contain a dot or a port, or be `localhost`. Each path segment can contain only lowercase letters, digits, and the separators `.`, `_`, and `-`. Don't include a scheme such as `https://`, spaces, or empty path segments.

The chart checks `global.registry`, so `helm install` or `helm upgrade` fails on an invalid value before it deploys anything. The operator checks its `--default-image-registry` argument at startup: it exits on an invalid value, and otherwise logs the registry it uses.

For example:

```shell
helm upgrade --install --wait --create-namespace --namespace logging logging-operator oci://ghcr.io/kube-logging/helm-charts/logging-operator \
    --set global.registry=mirror.example.com
```

The registry replaces only the registry part of each image name, so your mirror must host the images under their original paths. For example:

- `ghcr.io/fluent/fluent-bit` becomes `mirror.example.com/fluent/fluent-bit`
- `docker.io/library/busybox` becomes `mirror.example.com/library/busybox`
- `registry.k8s.io/pause` becomes `mirror.example.com/pause`

An image name without a registry gets the registry added in front. Image tags don't change. For the default images and versions to mirror, see {{% xref "/docs/image-versions.md" %}}.

The default images come from several upstream registries (`ghcr.io`, `docker.io`, and `registry.k8s.io`), and all of them are mapped to the same registry. Use a mirror that holds the images of all these registries under one address. A pull-through cache of a single upstream registry doesn't work.

The operator applies the registry only to default images. If a `Logging` or other resource sets an image repository explicitly, the operator uses that value as it is. The Helm chart itself is still pulled from the address in the install command.

If your mirror requires credentials, add them as pull secrets:

- The placeholder pod that Fluentd drain creates pulls the pause image with the pull secrets of the Fluentd image. Set them in the `imagePullSecrets` field of the Fluentd `image`, not of `scaling.drain.pauseImage`.
- The File Tailer Webhook injects its sidecar into your own pods, so the operator can't add pull secrets for the sidecar image. Provide them at the node level or in the pods that get the sidecar.

## Operator arguments {#arguments}

### Metrics and Performance

- `--metrics-addr` (string, default `:8080`): Address for metric endpoint
- `--health-probe-bind-address` (string, default `:8081`): Address the health probe endpoint binds to. Serves the `/healthz` (liveness) and `/readyz` (readiness) endpoints backing the operator pod's Kubernetes probes.
- `--pprof` (boolean, default `false`): Enable performance profiling

### Logging Configuration

- `--verbose` (boolean, default `false`): Enable verbose logging
- `--klogLevel` (integer, default `0`): Global log level for klog (0-9)
- `--output-format` (string, default `""`): Logging output format (`json` or `console`)
- `-stderrthreshold` (integer, default `0`): Log messages at or above this severity level are written to stderr in addition to log files. Severity levels: 0=INFO, 1=WARNING, 2=ERROR, 3=FATAL

### Resource Watching

- `--watch-namespace` (string, default `""`): Filter watched objects by namespace
- `--watch-logging-name` (string, default `""`): Filter objects by logging resource name
- `--watch-labeled-children` (boolean, default `false`): Watch child resources only with logging operator's name label (`app.kubernetes.io/name: fluentd|fluentbit|syslog-ng`)
- `--watch-labeled-secrets` (boolean, default `false`): Watch secrets only with `logging.banzaicloud.io/watch: enabled` label

> **Note on Combinations:**
> - If `watch-namespace` is set, it narrows the scope for ALL watched resources
> - `watch-logging-name` and `watch-labeled-children` can be combined to further restrict child resource watching
> - `watch-labeled-children` and `watch-labeled-secrets` apply independent label filters
> - Using multiple filters creates an increasingly restrictive watch scope
> - Most restrictive scenario: All three flags set will significantly limit the operator's resource visibility

### Controller Management

- `--enable-leader-election` (boolean, default `false`): Ensure only one active controller manager
- `--finalizer-cleanup` (boolean, default `false`): Remove finalizers during operator shutdown, useful for `Helm` uninstallation
- `--enable-telemetry-controller-route` (boolean, default `false`): Enable Telemetry Controller routing for Logging resources
- `--sync-period` (string, default `""`): Minimum frequency for reconciling watched resources, for example, `30s`, or `2h45m`. Valid time units are "ms", "s", "m", "h".

### Images

- `--default-image-registry` (string, default `""`): Registry to pull the default images of the deployed components from, for example, a private mirror. Images set explicitly in the resources don't change. The operator exits at startup if the value isn't a valid registry. When you install with Helm, set the `global.registry` value instead, see [Pull images from a private registry](#private-registry).

To add arguments with `Helm` you can use the `extraArgs` field e.g:

```bash
helm install logging-operator ./charts/logging-operator/ --set extraArgs='{"-enable-leader-election=true","-enable-telemetry-controller-route"}'
```

## Validate the deployment {#validate}

To verify that the installation was successful, complete the following steps.

1. Check the status of the pods. You should see a new logging-operator pod.

    ```bash
    kubectl -n logging get pods
    ```

    Expected output:

    ```
    NAME                                READY   STATUS    RESTARTS   AGE
    logging-operator-5df66b87c9-wgsdf   1/1     Running   0          21s
    ```

1. Check the CRDs. You should see the following five new CRDs.

    ```bash
    kubectl get crd
    ```

    Expected output:

    ```
    NAME                                    CREATED AT
    clusterflows.logging.banzaicloud.io              2023-08-10T12:05:04Z
    clusteroutputs.logging.banzaicloud.io            2023-08-10T12:05:04Z
    eventtailers.logging-extensions.banzaicloud.io   2023-08-10T12:05:04Z
    flows.logging.banzaicloud.io                     2023-08-10T12:05:04Z
    fluentbitagents.logging.banzaicloud.io           2023-08-10T12:05:04Z
    hosttailers.logging-extensions.banzaicloud.io    2023-08-10T12:05:04Z
    loggings.logging.banzaicloud.io                  2023-08-10T12:05:05Z
    outputs.logging.banzaicloud.io                   2023-08-10T12:05:05Z
    syslogngclusterflows.logging.banzaicloud.io      2023-08-10T12:05:05Z
    syslogngclusteroutputs.logging.banzaicloud.io    2023-08-10T12:05:05Z
    syslogngflows.logging.banzaicloud.io             2023-08-10T12:05:05Z
    syslogngoutputs.logging.banzaicloud.io           2023-08-10T12:05:06Z
    ```

## Image and chart verification {#verify}

Images and charts are signed with GitHub Actions OIDC token. We sign the digests of the images and the charts to ensure the integrity and authenticity of the artifacts.

To verify signatures, you must have [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) installed.

### Image verification

You can verify our images by running the following command.

```shell
cosign verify "ghcr.io/kube-logging/logging-operator@{sha256-IMAGE-DIGEST}" \ 
--certificate-identity "https://github.com/ghcr.io/kube-logging/logging-operator/.github/workflows/artifacts.yaml@{refs/heads/main || refs/tags/<tag_name>}" \ 
--certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

- Replace `{sha256-IMAGE-DIGEST}` with the digest of the image you want to verify. You can find the digests at [ghcr.io/kube-logging/logging-operator](https://ghcr.io/kube-logging/logging-operator). For example, for the 4.11.0 release it's `sha256:50550883905ffe484f210ae65a8e0dbcbc0836c240b1fec454945d8b97830ede`.
- Replace `{refs/heads/main || refs/tags/<tag_name>}` with the reference to the image you want to verify. For example, for the 4.11.0 release, use `refs/tags/4.11.0`.

For example:

```shell
cosign verify "ghcr.io/kube-logging/logging-operator@sha256:50550883905ffe484f210ae65a8e0dbcbc0836c240b1fec454945d8b97830ede" \
    --certificate-identity "https://github.com/kube-logging/logging-operator/.github/workflows/artifacts.yaml@refs/tags/4.11.0" \
    --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

### Pin the operator image by digest {#pin-image-digest}

The logging-operator Helm chart accepts an optional `image.digest` value that pins the operator image to a specific digest instead of a tag. It is unset by default. Omitting it keeps the chart's standard tag-based behavior, so upgrades remain backward compatible.

Pinning by digest is useful in two cases:

- To pin a digest you just verified in the [image verification](#image-verification) step above, as an extra safeguard.
- To run a specific pre-release or `master` image by digest. For the tag-based alternative, see [How can I run the unreleased master version](/docs/faq/#how-can-i-run-the-unreleased-master-version). That approach uses `--set image.tag=master`.

The value must include the full `sha256:` prefix. When set, the chart renders the operator image in digest form as `<repository>@<digest>`, for example `ghcr.io/kube-logging/logging-operator@sha256:...`. To set it, add `--set image.digest=<digest>` to the OCI install command.

For example, using the 4.11.0 image digest (substitute the digest you verified):

```shell
helm upgrade --install --wait --create-namespace --namespace logging logging-operator oci://ghcr.io/kube-logging/helm-charts/logging-operator \
    --set image.digest=sha256:50550883905ffe484f210ae65a8e0dbcbc0836c240b1fec454945d8b97830ede
```

> Note: When `image.digest` is set, it overrides both `image.tag` and the chart's `appVersion`. Setting a tag alongside it has no effect because the digest wins.

### Chart verification

You can verify our charts by running the following command.

```shell
cosign verify "ghcr.io/kube-logging/logging-operator@{sha256-CHART-DIGEST}" \ 
--certificate-identity "https://github.com/ghcr.io/kube-logging/logging-operator/.github/workflows/artifacts.yaml@{refs/heads/main || refs/tags/<tag_name>}" \ 
--certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

- Replace `{sha256-CHART-DIGEST}` with the digest of the image you want to verify. You can find the digests at [ghcr.io/kube-logging/helm-charts/logging-operator](https://ghcr.io/kube-logging/helm-charts/logging-operator). For example, for the 4.11.0 release it's `sha256:233407195e1c97382e7fc0dfb00f9c6cadbba2928a64bfce6be072fc37df20eb`.
- Replace `{refs/heads/main || refs/tags/<tag_name>}` with the reference to the image you want to verify. For example, for the 4.11.0 release, use `refs/tags/4.11.0`.

For example:

```shell
cosign verify "ghcr.io/kube-logging/helm-charts/logging-operator@sha256:233407195e1c97382e7fc0dfb00f9c6cadbba2928a64bfce6be072fc37df20eb" \
    --certificate-identity "https://github.com/kube-logging/logging-operator/.github/workflows/artifacts.yaml@refs/tags/4.11.0" \
    --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```
