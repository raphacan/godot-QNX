# syntax=docker/dockerfile:1
# Private build image: Ubuntu 24.04 + QNX SDP 8.0 (QCC, aarch64le target).
# The QNX SDP is proprietary: never push this image to a public registry.
#
# Build:
#   docker build \
#     --secret id=myqnx_user,env=MYQNX_USER \
#     --secret id=myqnx_password,env=MYQNX_PASSWORD \
#     --build-arg QSC_URL=<URL of the Linux QNX Software Center installer> \
#     -t ghcr.io/<owner>/qnx-sdp:8.0 docker/qnx
FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive
ARG QSC_URL
ARG QNX_ROOT=/opt/qnx/qnx800

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential ca-certificates curl git libxml2 mold nodejs \
        pkg-config python3 python3-pip python3-venv unzip xz-utils \
    && rm -rf /var/lib/apt/lists/*

# Install QNX Software Center (headless) and the SDP 8.0 baseline with the aarch64le target.
# Credentials come from BuildKit secrets and are not stored in any layer.
RUN --mount=type=secret,id=myqnx_user \
    --mount=type=secret,id=myqnx_password \
    set -eu; \
    test -n "${QSC_URL}" || { echo "QSC_URL build-arg is required"; exit 1; }; \
    curl -fsSL "${QSC_URL}" -o /tmp/qsc.run; \
    chmod +x /tmp/qsc.run; \
    /tmp/qsc.run --accept-licenses --confirm-command install /opt/qsc; \
    /opt/qsc/qnxsoftwarecenter/qnxsoftwarecenter_clt \
        -syncBaseline com.qnx.qnx800 \
        -myqnx.user="$(cat /run/secrets/myqnx_user)" \
        -myqnx.password="$(cat /run/secrets/myqnx_password)" \
        -installBaseline com.qnx.qnx800 \
        -destination "${QNX_ROOT}" \
        -cleanInstall; \
    rm -rf /tmp/qsc.run /opt/qsc ~/.qnx

ENV QNX_BASE=/opt/qnx \
    QNX_HOST=${QNX_ROOT}/host/linux/x86_64 \
    QNX_TARGET=${QNX_ROOT}/target/qnx \
    QNX_SYSTEM_VERSION=8.0.0 \
    MAKEFLAGS=-I${QNX_ROOT}/target/qnx/usr/include
ENV PATH=${QNX_ROOT}/host/linux/x86_64/usr/bin:${PATH}

# SCons for the Godot build (the workflow's godot-deps action can override it).
RUN pip install --no-cache-dir --break-system-packages scons

# The QNX licence is not baked in. Mount it at runtime to ~/.qnx/license/licenses
# (the workflow writes it from the QNX_LICENSE secret).
