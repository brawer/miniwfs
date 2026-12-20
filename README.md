[![Travis Build Status](https://travis-ci.org/brawer/miniwfs.svg?branch=master)](https://travis-ci.org/brawer/miniwfs)

# MiniWFS

Miniature WFS3 implementation that serves out the contents of GeoJSON files loaded from local disk. Experimental prototype, not yet ready for production.

## Container image

Tagged releases are published for x86-64 and arm64 as `ghcr.io/brawer/miniwfs`.
Each image has signed build provenance and a signed
[CycloneDX](https://cyclonedx.org/) bill of materials. To verify a release:

```sh
IMAGE=ghcr.io/brawer/miniwfs
SIGNER=brawer/miniwfs/.github/workflows/release-build.yml

# Build provenance
gh attestation verify oci://$IMAGE:latest --repo brawer/miniwfs --signer-workflow $SIGNER

# Bill of materials, which is attached to the image for each architecture
DIGEST=$(docker buildx imagetools inspect $IMAGE:latest --raw |
  jq -r '.manifests[] | select(.platform.architecture == "amd64") | .digest')
gh attestation verify oci://$IMAGE@$DIGEST --repo brawer/miniwfs --signer-workflow $SIGNER \
  --predicate-type https://cyclonedx.org/bom --format json |
  jq '.[0].verificationResult.statement.predicate'
```
