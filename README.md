# docker-images

Container images used across `tensor4all` projects (Dockerfiles, build provenance, and published digests).

## CPU benchmark image (`cpu/Dockerfile`)

`cpu/Dockerfile` defines the generic CPU benchmark image for `tensor4all` repositories (`linux/amd64`):

- **Base**: `ubuntu:24.04`
- **Rust**: `rustup` stable (`--profile minimal`, `cargo` and `rustc` on `PATH`)
- **Julia**: `1.13.5` (pinned via `ARG JULIA_VERSION` and `ARG JULIA_SHA256`, downloaded from the official release tarball and verified with `sha256sum` before unpacking)
  - No Julia packages are baked into the image; each benchmark repository instantiates its own committed `Manifest.toml`.
  - `JULIA_DEPOT_PATH=/opt/julia-depot:` places `/opt/julia-depot` first so container runs can mount a host cache volume over `/opt/julia-depot` (`-v <cache>:/opt/julia-depot`) while keeping Julia's bundled stdlib depot (`/opt/julia/share/julia`) available without falling back to `~/.julia`.
- **Linear algebra & Python reference arms**: OpenBLAS, Intel oneAPI MKL, AMD AOCL 6.0.0, Python 3 + `venv`, NumPy, SciPy, PyTorch CPU, JAX CPU.
- **Runtime conventions**: source repositories are mounted at `/work` (not baked in). Default command is `CMD ["/bin/bash"]` (no `ENTRYPOINT`), so `docker run <image> bash -lc '...'` works directly.

### Published tags and digests

Repository: `shinaoka/tenferro-bench-cpu` (dated tags `cpu-YYYYMMDD`; no separate `-julia` tag).

| Tag | Digest | Julia | Build date | Source revision | Notes |
| --- | --- | --- | --- | --- | --- |
| `cpu-20261215` | `sha256:49ae13ac96ee130891d455d594ab7178a43fe897de55dbe2122c31335a88fb73` | `1.13.5` | `2026-12-15` | `969cf88796ad3dd30e6ca35ddf5bcd86f4cffc7e` | First image from `cpu/Dockerfile` (rustc/cargo `1.100.1`; SLSA `provenance=max`) |

> **Historical note:** `shinaoka/tenferro-bench-cpu:cpu-20261120-julia`
> (`sha256:14e6b8b99973d583518fbb96952a9486815c3fd90919c5e9dd35428734b03dfb`)
> was built separately before this repository existed and predates `cpu/Dockerfile`.
> Going forward, Julia is included in the single `cpu/Dockerfile` recipe and no
> separate `-julia` variant is published.

### Building and pushing

Images are built from a clean commit on `main` using `docker buildx build` with
SLSA provenance (`--provenance=mode=max`) and standard OCI labels:

```bash
TAG="cpu-$(date -u +%Y%m%d)"
REV="$(git rev-parse HEAD)"
CREATED="$(date -u +%Y-%m-%dT%H:%M:%SZ)"

docker buildx build \
  --platform linux/amd64 \
  --provenance=mode=max \
  --label "org.opencontainers.image.source=https://github.com/tensor4all/docker-images" \
  --label "org.opencontainers.image.revision=${REV}" \
  --label "org.opencontainers.image.created=${CREATED}" \
  --label "org.opencontainers.image.title=tensor4all CPU benchmark image" \
  --label "org.opencontainers.image.version=${TAG}" \
  -t "shinaoka/tenferro-bench-cpu:${TAG}" \
  --push \
  cpu
```

After pushing, pull the image back **by digest**, verify the smoke check, and
record the tag, digest, Julia version, and source revision in the table above:

```bash
docker pull "shinaoka/tenferro-bench-cpu@<digest>"
docker run --rm "shinaoka/tenferro-bench-cpu@<digest>" \
  bash -lc 'cargo --version && rustc --version && julia --version'
```

### Local build and usage

Local build without pushing:

```bash
docker buildx build --platform linux/amd64 --load -t tenferro-bench-cpu:local cpu
docker run --rm tenferro-bench-cpu:local \
  bash -lc 'cargo --version && rustc --version && julia --version'
```

Running with a mounted workspace and persistent Julia depot cache:

```bash
docker run --rm \
  -v <repo-root>:/work \
  -v <julia-depot-cache>:/opt/julia-depot \
  -w /work \
  "shinaoka/tenferro-bench-cpu@<digest>" \
  bash -lc 'cargo --version && rustc --version && julia --version'
```
