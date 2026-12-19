# docker-images

Container images used across `tensor4all` projects (Dockerfiles, build provenance, and published digests).

## CPU benchmark image (`cpu/Dockerfile`)

`cpu/Dockerfile` defines the generic CPU benchmark image for `tensor4all` repositories (`linux/amd64`):

- **Base**: `ubuntu:24.04@sha256:168a88cc61bdd95c8f871e3903d4e0a525e340c2b28a70dadd6d1503ecc7c391` (`build-essential` `12.10ubuntu1`, `gcc-13`/`g++-13` `13.3.0-6ubuntu2~24.04.2`, `libopenblas-dev` `0.3.26+ds-1ubuntu0.1`, `liblapack-dev` `3.12.0-3build1.1`, `libomp-18-dev` `1:18.1.3-1ubuntu1`)
- **Rust**: `1.100.1` (pinned via `ARG RUST_VERSION`, installed with `rustup --profile minimal`, `cargo` and `rustc` on `PATH`)
- **Julia**: `1.13.5` (pinned via `ARG JULIA_VERSION` and `ARG JULIA_SHA256`, downloaded from the official release tarball and verified with `sha256sum` before unpacking)
  - No Julia packages are baked into the image; each benchmark repository instantiates its own committed `Manifest.toml`.
  - `JULIA_DEPOT_PATH=/opt/julia-depot:` places `/opt/julia-depot` first so container runs can mount a host cache volume over `/opt/julia-depot` (`-v <cache>:/opt/julia-depot`) while keeping Julia's bundled stdlib depot (`/opt/julia/share/julia`) available without falling back to `~/.julia`.
- **Linear algebra & Python reference arms**: OpenBLAS (`0.3.26+ds-1ubuntu0.1`), Intel oneAPI MKL (`2026.2.2-7`, OpenMP `2026.2.1-990`), AMD AOCL `6.0.0`, Python 3 + `venv`, NumPy `2.5.5`, SciPy `1.18.1`, PyTorch CPU `2.15.0+cpu`, JAX CPU `0.12.1` (`jaxlib` `0.12.1`).
- **Runtime conventions**: source repositories are mounted at `/work` (not baked in). Default command is `CMD ["/bin/bash"]` (no `ENTRYPOINT`), so `docker run <image> bash -lc '...'` works directly.

**Selecting a BLAS vendor (OpenBLAS vs MKL vs AOCL):** The image intentionally sets no container-wide `LD_LIBRARY_PATH`, `MKLROOT`, or `AOCL_ROOT` so each benchmark arm and Python wheel keeps its own BLAS/OpenMP runtime isolated. OpenBLAS is resolved directly from the system `ld.so.cache` with no extra environment variables. For Intel oneAPI MKL, link against `/opt/intel/oneapi/mkl/2026.2` with `-Wl,--disable-new-dtags,-rpath,/opt/intel/oneapi/mkl/2026.2/lib:/opt/intel/oneapi/compiler/2026.2/lib` or run that arm with `MKLROOT=/opt/intel/oneapi/mkl/2026.2 LD_LIBRARY_PATH=/opt/intel/oneapi/mkl/2026.2/lib:/opt/intel/oneapi/compiler/2026.2/lib <cmd>` (avoid `/opt/intel/oneapi/mkl/latest`). For AMD AOCL, use the versioned prefix `/opt/AMD/aocl/6.0.0/gcc/MT` and its LP64 library directory `/opt/AMD/aocl/6.0.0/gcc/MT/lib_LP64` (not the `lib` fallback symlink) via `-Wl,--disable-new-dtags,-rpath,/opt/AMD/aocl/6.0.0/gcc/MT/lib_LP64` or `AOCL_ROOT=/opt/AMD/aocl/6.0.0/gcc/MT LD_LIBRARY_PATH=/opt/AMD/aocl/6.0.0/gcc/MT/lib_LP64 <cmd>`.

### Published tags and digests

Repository: `shinaoka/tenferro-bench-cpu` (dated tags `cpu-YYYYMMDD`; no separate `-julia` tag).

| Tag | Digest | Julia | Build date | Source revision | Notes |
| --- | --- | --- | --- | --- | --- |
| `cpu-20261215` | `sha256:49ae13ac96ee130891d455d594ab7178a43fe897de55dbe2122c31335a88fb73` | `1.13.5` | `2026-12-15` | `969cf88796ad3dd30e6ca35ddf5bcd86f4cffc7e` | First image from `cpu/Dockerfile` (rustc/cargo `1.100.1`; SLSA `provenance=max`) |

For new runs, use `shinaoka/tenferro-bench-cpu:cpu-20261215@sha256:49ae13ac96ee130891d455d594ab7178a43fe897de55dbe2122c31335a88fb73` (Julia `1.13.5`).
The legacy image `cpu-20261120-julia`
(`sha256:14e6b8b99973d583518fbb96952a9486815c3fd90919c5e9dd35428734b03dfb`)
predates `cpu/Dockerfile` and has no build record in this repository; keep its
original tag and digest in historical run records.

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
record the tag, digest, Julia version, build date, source revision, and notes in the table above:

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
