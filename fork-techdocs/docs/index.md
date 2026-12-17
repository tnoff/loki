# loki-oci (tnoff fork of grafana/loki)

Fork of [grafana/loki](https://github.com/grafana/loki) that writes to Oracle Object Storage with the pod's
federated identity, so Loki needs no `rclone serve s3` gateway sidecar. Tracked in
[tnoff/docker-apps#1945](https://github.com/tnoff/docker-apps/issues/1945). The live Loki is the `loki`
component in `tnoff/docker-apps`; this repo builds the image for a separate test instance.

## What differs from upstream

- `main` is the release tag we run (`v3.7.11`) plus our commits, not upstream `main`.
- An `oci` object store backend (from grafana/loki#23710, re-applied on the tag), with a `resource-principal`
  provider: it reads `OCI_RESOURCE_PRINCIPAL_*` from the environment, and the token file is re-read as it
  nears expiry, so the pod's `rpst` sidecar can rotate it. An optional `namespace` skips the namespace lookup.
- `go.mod` replaces `thanos-io/objstore` with the [objstore](../objstore) fork's `loki-grafana-base` branch,
  which is the `grafana/objstore` commit Loki pins plus the OCI provider changes.

## Image

Pushed to a private OCIR repository by `cd.yml` on a push to `main`, as one moving `latest` tag, arm64 only
(the cluster is OKE Ampere A1). The cluster pins it through `images/kustomization.yaml` in docker-apps.

## Taking upstream

Move to a new release tag by rebasing our commits onto it, regenerating `vendor/` (`go mod vendor`) and the
config reference (`make doc`), then re-running the bucket tests.

## CI

`ci.yml` builds `cmd/loki` and runs the `pkg/storage/bucket` tests. Upstream's own workflows (about thirty,
for a large team) are removed.
