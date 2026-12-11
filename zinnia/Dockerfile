FROM ubuntu:24.04 AS build

ARG LLVM_VERSION=21
ENV DEBIAN_FRONTEND=noninteractive

# Install basic dependencies
RUN apt-get update

RUN apt-get install -y wget curl unzip apt-utils software-properties-common && \
    apt-get install -y build-essential rustc cmake ninja-build ccache pkg-config && \
    apt-get install -y gcc g++ gfortran libblas-dev libcurl4-gnutls-dev liblapack-dev && \
    apt-get install -y python3 python3-dev python3-pip python3-venv

### LLVM  ###
RUN wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | apt-key add - \
    && add-apt-repository "deb http://apt.llvm.org/noble/ llvm-toolchain-noble-${LLVM_VERSION} main" \
    && add-apt-repository "deb-src http://apt.llvm.org/noble/ llvm-toolchain-noble-${LLVM_VERSION} main" \
    && apt-get update \
    && apt-get install -y llvm-${LLVM_VERSION} clang-${LLVM_VERSION} lld-${LLVM_VERSION} libomp-${LLVM_VERSION}-dev clang-format-${LLVM_VERSION}

### CUDA ###
RUN wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb \
    && dpkg -i cuda-keyring_1.1-1_all.deb \
    && rm cuda-keyring_1.1-1_all.deb \
    && apt-get update \
    && apt-get install -y cuda-toolkit-12-8
ENV PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
ENV LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
ENV CPATH=/usr/local/cuda/targets/x86_64-linux/include${CPATH:+:${CPATH}}
ENV LD_LIBRARY_PATH=/usr/local/cuda/targets/x86_64-linux/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}

# ROCM 7.2
RUN wget https://repo.radeon.com/amdgpu-install/7.2.3/ubuntu/noble/amdgpu-install_7.2.3.70203-1_all.deb \
    && apt install -y ./amdgpu-install_7.2.3.70203-1_all.deb \
    && apt update \
    && apt install -y python3-setuptools python3-wheel \
    && apt install -y rocm

### PAPI ###
RUN mkdir -p /tmp/papi-build \
    && cd /tmp/papi-build \
    && wget https://github.com/icl-utk-edu/papi/releases/download/papi-7-2-0-t/papi-7.2.0.tar.gz \
    && tar -xzf papi-7.2.0.tar.gz \
    && cd papi-7.2.0/src \
    && ./configure --with-components="cuda nvml rocm" --with-tests=no \
    && make -j$(nproc) \
    && make install \
    && ldconfig \
    && rm -rf /tmp/papi-build

# Libtorch from pytorch install
RUN apt-get install -y python3-venv \
    && python3 -m venv venv \
    && venv/bin/pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cpu \
    && mkdir -p /usr/local/libtorch \
    && cp -r venv/lib/python3.12/site-packages/torch/lib venv/lib/python3.12/site-packages/torch/share venv/lib/python3.12/site-packages/torch/include /usr/local/libtorch \
    && rm -rf venv

### Final Image (Squash all layers) ###
FROM scratch

COPY --from=build / /

ENV DEBIAN_FRONTEND=noninteractive

### CUDA ###
ENV PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
ENV LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
ENV CPATH=/usr/local/cuda/targets/x86_64-linux/include${CPATH:+:${CPATH}}
ENV LD_LIBRARY_PATH=/usr/local/cuda/targets/x86_64-linux/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}

### PAPI ###
ENV __DAISY_PAPI_VERSION=0x07020000
ENV PAPI_ROCM_ROOT=/opt/rocm/

### LibTorch ###
ENV LD_LIBRARY_PATH=/usr/local/libtorch/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
