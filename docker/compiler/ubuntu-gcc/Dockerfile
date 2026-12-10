#
# Used for:
#
#   moose-compiler-ubuntu24-cuda-gcc
#   moose-compiler-ubuntu24-rocm-gcc
#   moose-compiler-ubuntu24-gcc
#
# Required build arguments:
#
#   BUILD_FROM: FROM image
#   CONTAINER_NAME: Name for the container
#   GCC_VERSION: Full version of GCC to install
#

ARG BUILD_FROM=unset
FROM $BUILD_FROM

# Install GCC and basic build utilities
ARG GCC_VERSION
RUN test -n "$GCC_VERSION" && \
    GCC_MAJOR_VERSION="$(/bin/bash -c "cut -d '.' -f 1,1 <<< $GCC_VERSION")" && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        gcc-${GCC_MAJOR_VERSION} \
        g++-${GCC_MAJOR_VERSION} \
        gfortran-${GCC_MAJOR_VERSION} \
        binutils \
        libc6-dev \
        make && \
    apt-get autoremove -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Test GCC version
RUN GCC_MAJOR_VERSION="$(/bin/bash -c "cut -d '.' -f 1,1 <<< $GCC_VERSION")" && \
    "/usr/bin/gcc-${GCC_MAJOR_VERSION}" --version && \
    "/usr/bin/gcc-${GCC_MAJOR_VERSION}" --version | grep -q ") ${GCC_VERSION}"

# Setup separate compiler environment
ARG GCC_DIR=/opt/gcc
RUN GCC_MAJOR_VERSION="$(/bin/bash -c "cut -d '.' -f 1,1 <<< $GCC_VERSION")" && \
    GCC_BIN="${GCC_DIR}/bin" && \
    mkdir -p "$GCC_BIN" && \
    ln -s "/usr/bin/gcc-${GCC_MAJOR_VERSION}" "${GCC_BIN}/gcc" && \
    ln -s "/usr/bin/g++-${GCC_MAJOR_VERSION}" "${GCC_BIN}/g++" && \
    ln -s "/usr/bin/gfortran-${GCC_MAJOR_VERSION}" "${GCC_BIN}/gfortran"

# Install valgrind
ARG VALGRIND_DIR=/opt/valgrind
ARG VALGRIND_VERSION=3.28.0
RUN --mount=type=bind,source=files/install_valgrind.bash,target=/root/install_valgrind.bash \
    GCC_MAJOR_VERSION="$(/bin/bash -c "cut -d '.' -f 1,1 <<< $GCC_VERSION")" && \
    export CC=/usr/bin/gcc-${GCC_MAJOR_VERSION} && \
    export CXX=/usr/bin/g++-${GCC_MAJOR_VERSION} && \
    export AR=/usr/bin/ar && \
    export RANLIB=/usr/bin/ranlib && \
    export NM=/usr/bin/nm && \
    export LTO_AR=/usr/bin/gcc-ar-${GCC_MAJOR_VERSION} && \
    export LTO_RANLIB=/usr/bin/gcc-ranlib-${GCC_MAJOR_VERSION} && \
    eval "/bin/bash /root/install_valgrind.bash \"$VALGRIND_VERSION\" \"$VALGRIND_DIR\""

# Add to environment script
ARG MOOSE_ENV=/moose_env.sh
ARG CONTAINER_NAME
RUN test -n "$CONTAINER_NAME" && \
    test -f "$MOOSE_ENV" && \
    echo "# From ${CONTAINER_NAME}" >> ${MOOSE_ENV} && \
    echo "export PATH=${GCC_DIR}/bin:${VALGRIND_DIR}/bin:${PATH}" >> ${MOOSE_ENV} && \
    . ${MOOSE_ENV} && \
    gcc --version | grep ${GCC_VERSION} && \
    g++ --version | grep ${GCC_VERSION} && \
    gfortran --version | grep ${GCC_VERSION}
