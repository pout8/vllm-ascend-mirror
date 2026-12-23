# vllm-ascend-mirror

Mirror `quay.io/ascend/vllm-ascend:<tag>` to GHCR (`ghcr.io/pout8/vllm-ascend:<tag>`) and to a GitHub Release (`<tag>-<arch>`) of split docker-archive parts.

## Usage

Actions → **sync-vllm-ascend** → Run workflow, with `tag` (default `v0.35.0rc1-a3`) and `arch` (default `arm64`).

### Load from release

```bash
sha256sum -c SHA256SUMS.txt
cat vllm-ascend-<tag>-<arch>.tar.gz.part-* | docker load
```

### Pull from GHCR

```bash
docker pull ghcr.io/pout8/vllm-ascend:<tag>
```
