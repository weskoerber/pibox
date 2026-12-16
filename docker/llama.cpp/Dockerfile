ARG LLAMA_VERSION=1.0.0

FROM debian:stable-slim AS fetch

ARG LLAMA_VERSION
ARG ROCM_LLVM_TARGET
ARG ROCM_VERSION=7.13.0
ARG DEBIAN_FRONTEND=noninteractive
# ARG HIPCXX=/opt/rocm/lib/llvm/bin/clang
# ARG HIP_PATH=/opt/rocm

ADD --unpack=true https://repo.amd.com/rocm/tarball/therock-dist-linux-${ROCM_LLVM_TARGET}-${ROCM_VERSION}.tar.gz /opt/rocm
ADD --unpack=true https://github.com/ggml-org/llama.cpp/archive/refs/tags/v${LLAMA_VERSION}.tar.gz /usr/src/

FROM fetch AS base

# llama.cpp build dependencies
RUN rm -f /etc/apt/apt.conf.d/docker-clean; echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt update && \
    apt install -y --no-install-recommends \
        cmake \
        clang \
        gcc \
        g++ \
        libssl-dev \
        ninja-build

FROM base AS build

ARG LLAMA_VERSION

RUN --mount=type=cache,target=/usr/src/llama.cpp-${LLAMA_VERSION}/build \
    HIPCXX=/opt/rocm/lib/llvm/bin/clang \
    HIP_PATH=/opt/rocm \
    cmake \
        -S /usr/src/llama.cpp-${LLAMA_VERSION} \
        -B /usr/src/llama.cpp-${LLAMA_VERSION}/build \
        -G Ninja \
        -DGGML_HIP=ON \
        -DGGML_BLAS=OFF \
        -DGGML_CUDA=OFF \
        -DGGML_VULKAN=OFF \
        -DGGML_OPENCL=OFF \
        -DGGML_OPENMP=OFF \
        -DGGML_METAL=OFF \
        -DGGML_SYCL=OFF \
        -DGGML_MUSA=OFF \
        -DGPU_TARGETS=${ROCM_LLVM_TARGET} \
        -DLLAMA_BUILD_TESTS=OFF \
        -DLLAMA_BUILD_EXAMPLES=OFF \
        -DLLAMA_BUILD_UI=OFF \
        -DLLAMA_USE_PREBUILT_UI=OFF \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr/src/llama.cpp-${LLAMA_VERSION}/install && \
    cmake --build /usr/src/llama.cpp-${LLAMA_VERSION}/build --config Release -j $(nproc) && \
    cmake --install /usr/src/llama.cpp-${LLAMA_VERSION}/build --config Release

FROM debian:stable-slim

ARG LLAMA_VERSION
ARG DEBIAN_FRONTEND=noninteractive

COPY --from=build /opt/rocm/ /opt/rocm/
COPY --from=build /usr/src/llama.cpp-${LLAMA_VERSION}/install/bin/ /usr/bin/
COPY --from=build /usr/src/llama.cpp-${LLAMA_VERSION}/install/include/ /usr/include/
COPY --from=build /usr/src/llama.cpp-${LLAMA_VERSION}/install/lib/ /usr/lib/x86_64-linux-gnu/

RUN rm -f /etc/apt/apt.conf.d/docker-clean; echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt update && \
    apt install -y --no-install-recommends \
        libatomic1 \
        libquadmath0 \
        python3

RUN echo '/opt/rocm/lib' >> /etc/ld.so.conf && ldconfig

CMD ["llama"]
