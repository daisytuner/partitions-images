# Adds the Tenstorrent TT-Metalium runtime to the x64 partition base image by
# copying a prebuilt install from PAYLOAD_IMAGE onto BASE_IMAGE.
#
# TT-Metalium can no longer be built from source at the pinned version (its
# install_dependencies.sh pulls an sfpi release Tenstorrent has since deleted).
# PAYLOAD_IMAGE is the frozen payload also used by docker-images'
# docc-run-env-amd64+tenstorrent; never delete or overwrite its payload- tag.
#
# Paths must stay unchanged: libtt_metal.so has a RUNPATH pointing at
# /opt/openmpi-v5.0.7-ulfm/lib and /tenstorrent/tt-metalium/build_Release/lib.

ARG BASE_IMAGE=daisytuner/x64-base-llvm21
ARG BASE_TAG=latest
ARG PAYLOAD_IMAGE=daisytuner/docc-run-env-llvm21-ubuntu-24.04-tenstorrent:payload-0.63.0-amd64

FROM ${PAYLOAD_IMAGE} AS tt_payload

FROM ${BASE_IMAGE}:${BASE_TAG}

ENV DEBIAN_FRONTEND=noninteractive

# Runtime dependencies of the TT-Metalium libraries and the openmpi-ulfm build
# they link against, plus boost headers needed when compiling against them.
RUN apt-get update && apt-get install -y --no-install-recommends \
    libatomic1 \
    libboost-dev \
    libcap2 \
    libevent-core-2.1-7t64 \
    libevent-pthreads-2.1-7t64 \
    libhwloc15 \
    libnuma1 \
    libudev1 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=tt_payload /opt/tenstorrent /opt/tenstorrent
COPY --from=tt_payload /opt/openmpi-v5.0.7-ulfm /opt/openmpi-v5.0.7-ulfm
COPY --from=tt_payload /tenstorrent /tenstorrent

ENV TT_METAL_HOME=/tenstorrent/tt-metalium
