# Maintaining the SM80 distribution

## Pulling a release

Choose a version from [Releases](https://github.com/yimoxzy/vllm-sm80/releases) and use the same version for the engine, cache and router. Model weights are separate. All three images target Linux AMD64.

```bash
version=v1.0.0
export VLLM_IMAGE=ghcr.io/yimoxzy/vllm-sm80:$version
export LMCACHE_IMAGE=ghcr.io/yimoxzy/vllm-sm80/lmcache-server:$version
export ROUTER_IMAGE=ghcr.io/yimoxzy/vllm-sm80/vllm-router:$version
docker pull "$VLLM_IMAGE"
docker pull "$LMCACHE_IMAGE"
docker pull "$ROUTER_IMAGE"
```

See [DeepSeek deployment examples](models/deepseek-v4.1-flash/README.md) for hardware, model and environment configuration. Pin the three release digests for reproducible deployments. For rollback, restore the prior three digests together.

Maintainers can run [Verify public images](https://github.com/yimoxzy/vllm-sm80/actions/workflows/verify-public.yml) on `main` with a release tag. It performs real `docker pull` operations using an empty Docker configuration on three isolated Linux runners, without logging in to GHCR.

## Branches and updates

- `upstream/main` and `upstream/vllm` fast-forward daily at 02:17 UTC, or manually via **Track upstream**. Rewritten histories require manual review. The workflow never merges code into the release branches.
- `vllm` holds the engine code. Use `fix/*` and `feature/*` branches for individual changes. Review both scheduler and connector changes together.
- Integrate changes on `dev` and update `VLLM_BRANCH_COMMIT` in `manifests/vllm.env` to the tested engine commit. Pushes to `dev` build all three candidates and promote the signed set to `dev`. Check the workflow summary for digests. A documentation-only push skips builds.
- Merge reviewed integration changes into `main`. Pull requests and pushes to `main` run validation. The manual **SM80 images** action on `main` or `dev` can also rebuild staging images.
- Create a fresh `vMAJOR.MINOR.PATCH` Git tag on a reviewed `main` commit. The tag workflow builds the three images, runs image-specific checks and signs each candidate. After all succeed it promotes the signed digests to the version, `stable` and `latest`. The initial release also seeds `dev`. Registry tags update sequentially. Verify the release set before announcing it.
- `sha-<full integration commit>` is a build reference. Record manifest digests as the immutable identity. The OCI label `io.yimoxzy.vllm.revision` identifies the engine commit.

The engine build runs `scripts/test-kv-cancel.py` with synthetic requests and mocked transfer futures. These checks cover both completion orders, duplicate and simultaneous events, mixed worker health, undispatched loads and request completion. Validate actual GPU behaviour separately before a production rollout.
