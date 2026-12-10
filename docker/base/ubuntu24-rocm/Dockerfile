#
# moose-base-ubuntu24-rocm
#
# Required build arguments:
#
#   CONTAINER_NAME: Name for the container
#   ROCM_VERSION: Version of ROCm
#   UBUNTU_VERSION: Version of ubuntu
#   ORAS_VERSION: Version of oras
#
# Builds on AMD's rocm/dev-ubuntu-<ubuntu> "full" image, which includes
# the HIP compiler and the ROCm math libraries (hipBLAS, rocSPARSE, RCCL, ...).
#

ARG ROCM_VERSION=unset
ARG UBUNTU_VERSION=unset
FROM rocm/dev-ubuntu-${UBUNTU_VERSION}:${ROCM_VERSION}-full

# Update, install basic packages + python
COPY files/ubuntu_base.bash /root/ubuntu_base.bash
RUN /bin/bash /root/ubuntu_base.bash && rm /root/ubuntu_base.bash

# Install ORAS
COPY files/install_oras.bash /root/install_oras.bash
ARG ORAS_VERSION
RUN /bin/bash /root/install_oras.bash "$ORAS_VERSION" /usr/local/bin && rm /root/install_oras.bash

# Add to environment
ARG ROCM_VERSION
ARG CONTAINER_NAME
ARG MOOSE_ENV=/moose_env.sh
ARG ROCM_DIR=/opt/rocm
RUN test -n "$CONTAINER_NAME" && \
    test -n "$ROCM_VERSION" && \
    test -d "${ROCM_DIR}" && \
    test -x "${ROCM_DIR}/bin/hipcc" && \
    "${ROCM_DIR}/bin/hipcc" --version && \
    if [ -f "${ROCM_DIR}/.info/version" ]; then \
        grep -q "^${ROCM_VERSION}" "${ROCM_DIR}/.info/version"; \
    fi && \
    echo "# From ${CONTAINER_NAME}" >> ${MOOSE_ENV} && \
    echo "export ROCM_PATH=${ROCM_DIR}" >> ${MOOSE_ENV} && \
    echo "export HIP_PATH=${ROCM_DIR}" >> ${MOOSE_ENV} && \
    echo "export PATH=${ROCM_DIR}/bin:\${PATH}" >> ${MOOSE_ENV} && \
    echo "export LD_LIBRARY_PATH=${ROCM_DIR}/lib:\${LD_LIBRARY_PATH:-}" >> ${MOOSE_ENV} && \
    chmod +x ${MOOSE_ENV}
