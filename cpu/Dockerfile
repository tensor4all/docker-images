FROM ubuntu:24.04@sha256:168a88cc61bdd95c8f871e3903d4e0a525e340c2b28a70dadd6d1503ecc7c391

LABEL org.opencontainers.image.source="https://github.com/tensor4all/docker-images"
LABEL org.opencontainers.image.description="Generic CPU benchmark image for tensor4all projects (Rust, Julia, Python, OpenBLAS, oneAPI MKL, AOCL 6.0.0, PyTorch CPU, JAX CPU)"

ENV DEBIAN_FRONTEND=noninteractive
ENV PATH=/root/.cargo/bin:$PATH

# Base toolchain, OpenBLAS, LAPACK, and LLVM OpenMP (pinned to Ubuntu 24.04 versions)
ARG BUILD_ESSENTIAL_VERSION=12.10ubuntu1
ARG GCC_META_VERSION=4:13.2.0-7ubuntu1
ARG GCC_13_VERSION=13.3.0-6ubuntu2~24.04.2
ARG OPENBLAS_VERSION=0.3.26+ds-1ubuntu0.1
ARG LAPACK_VERSION=3.12.0-3build1.1
ARG LIBOMP_META_VERSION=1:18.0-59~exp2
ARG LIBOMP_18_VERSION=1:18.1.3-1ubuntu1
RUN apt-get update && apt-get install -y --no-install-recommends \
    "build-essential=${BUILD_ESSENTIAL_VERSION}" \
    "gcc=${GCC_META_VERSION}" \
    "g++=${GCC_META_VERSION}" \
    "gcc-13=${GCC_13_VERSION}" \
    "g++-13=${GCC_13_VERSION}" \
    cmake pkg-config git curl wget ca-certificates gnupg \
    python3 python3-pip python3-venv \
    "libopenblas-dev=${OPENBLAS_VERSION}" \
    "libopenblas-pthread-dev=${OPENBLAS_VERSION}" \
    "liblapack-dev=${LAPACK_VERSION}" \
    "libomp-dev=${LIBOMP_META_VERSION}" \
    "libomp-18-dev=${LIBOMP_18_VERSION}" \
    libhdf5-dev \
    && rm -rf /var/lib/apt/lists/*

# Intel oneAPI MKL (versioned prefix /opt/intel/oneapi/mkl/2026.2; compiler/OpenMP
# runtime under /opt/intel/oneapi/compiler/2026.2; do not use .../latest)
ARG ONEAPI_SERIES=2026.2
ARG MKL_VERSION=2026.2.2-7
ARG ONEAPI_OPENMP_SERIES=2026.2
ARG ONEAPI_OPENMP_VERSION=2026.2.1-990
RUN wget -qO- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB \
      | gpg --dearmor > /usr/share/keyrings/intel-oneapi.gpg \
    && echo 'deb [signed-by=/usr/share/keyrings/intel-oneapi.gpg] https://apt.repos.intel.com/oneapi all main' \
      > /etc/apt/sources.list.d/intel-oneapi.list \
    && apt-get update && apt-get install -y --no-install-recommends \
      "intel-oneapi-mkl-devel-${ONEAPI_SERIES}=${MKL_VERSION}" \
      "intel-oneapi-mkl-core-${ONEAPI_SERIES}=${MKL_VERSION}" \
      "intel-oneapi-mkl-core-devel-${ONEAPI_SERIES}=${MKL_VERSION}" \
      "intel-oneapi-openmp-${ONEAPI_OPENMP_SERIES}=${ONEAPI_OPENMP_VERSION}" \
    && rm -rf /var/lib/apt/lists/*

# AMD AOCL 6.0.0 (versioned prefix /opt/AMD/aocl/6.0.0/gcc/MT; LP64 libs in .../lib_LP64)
RUN mkdir -p /opt/AMD/aocl \
    && wget -q https://download.amd.com/developer/eula/aocl/aocl-6-0/aocl-linux-gcc-6.0.0.tar.gz -O /tmp/aocl.tgz \
    && tar xzf /tmp/aocl.tgz -C /tmp \
    && cd /tmp/aocl-linux-gcc-6.0.0 && ./install.sh -t /opt/AMD/aocl -l blis libflame utils -i lp64 \
    && rm -rf /tmp/aocl*

# Rust toolchain
ARG RUST_VERSION=1.100.1
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --default-toolchain "${RUST_VERSION}" --profile minimal

# Python reference arms
ARG NUMPY_VERSION=2.5.5
ARG SCIPY_VERSION=1.18.1
ARG TORCH_VERSION=2.15.0+cpu
ARG JAX_VERSION=0.12.1
RUN python3 -m pip install --break-system-packages --no-cache-dir \
      "numpy==${NUMPY_VERSION}" \
      "scipy==${SCIPY_VERSION}" \
      "jax[cpu]==${JAX_VERSION}" \
      "jaxlib==${JAX_VERSION}" \
    && python3 -m pip install --break-system-packages --no-cache-dir \
      --index-url https://download.pytorch.org/whl/cpu \
      "torch==${TORCH_VERSION}"

# Julia (pinned official tarball verified by sha256; no Julia packages baked in).
# JULIA_DEPOT_PATH puts /opt/julia-depot first so runs can mount a host cache
# volume over it (e.g. `-v <cache>:/opt/julia-depot`) to reuse instantiated
# packages across container runs; the trailing `:` preserves Julia's bundled
# stdlib depot (/opt/julia/share/julia) without falling back to ~/.julia.
ARG JULIA_VERSION=1.13.5
ARG JULIA_SHA256=3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1
ENV JULIA_DEPOT_PATH=/opt/julia-depot:
ENV PATH=/opt/julia/bin:$PATH
RUN julia_minor="${JULIA_VERSION%.*}" \
    && curl -fsSL "https://julialang-s3.julialang.org/bin/linux/x64/${julia_minor}/julia-${JULIA_VERSION}-linux-x86_64.tar.gz" \
       -o /tmp/julia.tar.gz \
    && echo "${JULIA_SHA256}  /tmp/julia.tar.gz" | sha256sum -c - \
    && mkdir -p /opt/julia /opt/julia-depot \
    && chmod 0777 /opt/julia-depot \
    && tar -xzf /tmp/julia.tar.gz -C /opt/julia --strip-components=1 \
    && rm -f /tmp/julia.tar.gz

# Image smoke check
RUN cargo --version && rustc --version && julia --version

WORKDIR /work
CMD ["/bin/bash"]
