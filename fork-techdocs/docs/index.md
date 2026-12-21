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

Pushed to the public `loki-oci` OCIR repository by `cd.yml` on a push to `main` that changes an image input (or by
a manual run), as `latest` plus an immutable short-sha tag, arm64 only (the cluster is OKE Ampere A1). The cluster
pins the sha through `images/kustomization.yaml` in docker-apps, because its image policy rejects `latest`. The `trigger-bump`
job in `cd.yml` then dispatches `bump-image-pin` to docker-apps, which opens the pin PR (`bump/<source>-<sha>`, source
`loki-oci`); merge it to deploy. A dispatch that fails does not fail the run, so if no PR appears, bump `newTag` by hand.

## Taking upstream

`.fork-base` holds the upstream release tag `main` is built on, and `main` is that tag plus our commits, so taking
upstream is a rebase of ours. The weekly **upstream watch** (`scheduled.yml`, job `Check upstream`) fails, and so
pings Discord through `notify-failure.yml`, when upstream has a newer patch release in our line (`v3.7.x`) or a
newer release line. Its summary lists the files both sides changed, which is where conflicts will be. Run it by
hand with `gh workflow run scheduled.yml -R tnoff/loki -f upstream_watch=true`.

```bash
git remote add upstream https://github.com/grafana/loki.git   # once
git fetch upstream --tags
git checkout -b rebase-v3.7.12 main
git rebase --onto v3.7.12 "$(cat .fork-base)" rebase-v3.7.12
echo v3.7.12 > .fork-base && git commit -am "chore: rebase onto upstream v3.7.12"
```

Then regenerate `vendor/` (`go mod vendor`) and the config reference (`make doc`), re-run the bucket tests, and
open a PR into `main`. Merge it with **rebase or squash**: it is our commits only, so there is no upstream history to
keep. The image builds on the merge. If upstream's `go.mod` moves its pinned `grafana/objstore` commit, rebase the
objstore fork's `loki-grafana-base` branch onto it first.

## CI

`ci.yml` builds `cmd/loki` and runs the `pkg/storage/bucket` tests. A PR that changes only prose (root `*.md`,
`docs/`, `fork-techdocs/`, `catalog-info.yaml`, `renovate.json`, `CODEOWNERS`, `.fork-base`) skips the build; the
secret scan always runs. `CI result` is the one required check. Upstream's own workflows (about thirty, for a large
team) are removed.

## Ownership

`.github/CODEOWNERS` is `* @tnoff`. Upstream's own `CODEOWNERS` at the repo root names Grafana teams, which do not
exist here; GitHub reads `.github/CODEOWNERS` first, so the upstream file is left alone and a rebase does not
conflict on it.

## Renovate

`renovate.json` manages only the workflow pins. Go modules and `vendor/` are not managed: bumping them here would
make the fork something upstream never released. Nothing automerges.
