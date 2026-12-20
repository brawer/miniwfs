# MiniWFS

Miniature WFS3 implementation that serves out the contents of GeoJSON files loaded from local disk. Experimental prototype, not yet ready for production.

## Running the server

Container images for x86-64 and arm64 are published as `ghcr.io/brawer/miniwfs`.
To pull the latest release and serve the sample data in this repository, use
[Podman](https://podman.io/):

```sh
podman pull ghcr.io/brawer/miniwfs:latest

podman run --rm --name miniwfs \
  --publish 8080:8080 \
  --volume "$(pwd)/testdata:/var/miniwfs:ro" \
  ghcr.io/brawer/miniwfs:latest \
  --collections=castles=/var/miniwfs/castles.geojson,lakes=/var/miniwfs/lakes.geojson
```

To serve your own data, mount the directory with your GeoJSON files instead of
`testdata`, and list each file in `--collections` as `name=path`. On systems
with SELinux, such as Fedora, replace `:ro` by `:ro,Z`.

In another terminal, try some requests:

```sh
curl http://localhost:8080/collections
curl http://localhost:8080/collections/castles/items
curl 'http://localhost:8080/collections/castles/items?bbox=11.18,47.91,11.19,47.92'
curl http://localhost:8080/collections/castles/items/N34729562
curl http://localhost:8080/metrics
```

If clients reach the server at a different address, also pass it as
`--pathPrefix=https://example.org/`, so that links in responses are correct.
Press Ctrl-C to stop the server.

## Verifying a release

Each image has signed build provenance and a signed
[CycloneDX](https://cyclonedx.org/) bill of materials. To verify them:

```sh
IMAGE=ghcr.io/brawer/miniwfs
SIGNER=brawer/miniwfs/.github/workflows/release-build.yml

# Build provenance
gh attestation verify oci://$IMAGE:latest --repo brawer/miniwfs --signer-workflow $SIGNER

# Bill of materials, which is attached to the image for each architecture
DIGEST=$(podman manifest inspect $IMAGE:latest |
  jq -r '.manifests[] | select(.platform.architecture == "amd64") | .digest')
gh attestation verify oci://$IMAGE@$DIGEST --repo brawer/miniwfs --signer-workflow $SIGNER \
  --predicate-type https://cyclonedx.org/bom --format json |
  jq '.[0].verificationResult.statement.predicate'
```

## Releasing

[release-please](https://github.com/googleapis/release-please) keeps a release
PR open with the next version and changelog, based on the titles of merged PRs.
To release, merge that PR. This tags the commit, creates a GitHub release, and
publishes the container image. Before 1.0, breaking changes (`feat!:`) bump the
minor version and everything else bumps the patch version.
