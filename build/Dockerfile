FROM debian:13-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747 AS download-tools

# Only used to fetch checksum-pinned artifacts; never copied into the runtime.
RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl python3 && \
    rm -rf /var/lib/apt/lists/*

FROM download-tools AS code-server-download
# Defaults are synchronized from build/versions.json by just sync-pins.
ARG CODE_SERVER_VERSION=4.151.0
ARG CODE_SERVER_SHA256_AMD64=e1b6f213383e0c5021ee5652a68769b99879fbdcc01cc0eac01a16967143be01
ARG CODE_SERVER_SHA256_ARM64=a7bfacea27dd6540399102df2f4e82197090e933081212d1187b170a809466f2
RUN --mount=type=bind,source=build/tools/fetch-pinned.py,target=/tmp/fetch-pinned.py \
    arch=$(dpkg --print-architecture) && \
    case "$arch" in \
        amd64) checksum="$CODE_SERVER_SHA256_AMD64" ;; \
        arm64) checksum="$CODE_SERVER_SHA256_ARM64" ;; \
        *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; \
    esac && \
    python3 /tmp/fetch-pinned.py code-server "$CODE_SERVER_VERSION" "$arch" "$checksum" /tmp/code-server.deb

FROM download-tools AS envoy-download
# Defaults are synchronized from build/versions.json by just sync-pins.
ARG ENVOY_VERSION=1.40.2
ARG ENVOY_SHA256_AMD64=1d64506e25c1844f146162ddb2ece7010fa4e784faddb40a079021491f1f03cc
ARG ENVOY_SHA256_ARM64=b9d6d1e06dd5838a3506de9f4deebad3de9a2ce6cadb87cd76222ca286213baf
RUN --mount=type=bind,source=build/tools/fetch-pinned.py,target=/tmp/fetch-pinned.py \
    arch=$(dpkg --print-architecture) && \
    case "$arch" in \
        amd64) checksum="$ENVOY_SHA256_AMD64" ;; \
        arm64) checksum="$ENVOY_SHA256_ARM64" ;; \
        *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; \
    esac && \
    python3 /tmp/fetch-pinned.py envoy "$ENVOY_VERSION" "$arch" "$checksum" /tmp/envoy

FROM debian:13-slim@sha256:353279db7fe205451ab3aaf24621c31ce51c344b72fc8a1e9e8003dc03833747 AS runtime

ENV DEBIAN_FRONTEND=noninteractive \
    SHELL=/bin/bash

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
        bubblewrap \
        build-essential \
        ca-certificates \
        curl \
        dbus \
        dbus-user-session \
        docker-cli \
        docker-compose \
        docker.io \
        file \
        git \
        iproute2 \
        iputils-ping \
        jq \
        just \
        less \
        locales \
        openssh-client \
        procps \
        python3 \
        python3-venv \
        ripgrep \
        sudo \
        supervisor \
        systemd \
        unzip \
        zip && \
    sed -i 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen && \
    rm -rf /var/lib/apt/lists/*

# Mount verified downloads so temporary artifacts do not occupy image layers.
RUN --mount=type=bind,from=code-server-download,source=/tmp/code-server.deb,target=/tmp/code-server.deb \
    --mount=type=bind,from=envoy-download,source=/tmp/envoy,target=/tmp/envoy \
    apt-get update && \
    apt-get install -y --no-install-recommends /tmp/code-server.deb && \
    install -m 755 /tmp/envoy /usr/local/bin/envoy && \
    rm -rf /var/lib/apt/lists/*

RUN groupadd --gid 10000 cloud-user && \
    useradd --uid 10000 --gid 10000 --create-home --shell /bin/bash --groups sudo,docker cloud-user && \
    printf 'cloud-user ALL=(ALL:ALL) NOPASSWD: ALL\n' > /etc/sudoers.d/cloud-user && \
    chmod 0440 /etc/sudoers.d/cloud-user && \
    visudo -cf /etc/sudoers.d/cloud-user

RUN groupadd --gid 10001 tunnel-origin && \
    useradd --system --gid 10000 --no-create-home --shell /usr/sbin/nologin envoy && \
    install -d /var/lib/systemd/linger && touch /var/lib/systemd/linger/cloud-user
COPY build/runtime/envoy/ /etc/envoy/
COPY build/runtime/envoy.json.template /etc/envoy/envoy.json.template
COPY build/runtime/start-envoy.py /usr/local/lib/start-envoy.py

# Docker and systemd derive HOME from the account running each process.
ENV LANG=en_US.UTF-8 \
    container=docker

WORKDIR /home/cloud-user

COPY --chmod=755 build/runtime/entrypoint.sh /usr/local/bin/entrypoint.sh
COPY build/runtime/start-code-server.sh /usr/local/lib/start-code-server.sh
COPY build/runtime/systemd/ /etc/systemd/system/
COPY --chmod=755 build/runtime/envoy-console-generator.sh /usr/lib/systemd/system-generators/workspace-envoy-console
COPY build/runtime/workspace-tasks.conf /etc/systemd/system.conf.d/workspace.conf
COPY build/runtime/workspace-tasks.conf /etc/systemd/user.conf.d/workspace.conf
COPY build/runtime/workspace-journald.conf /etc/systemd/journald.conf.d/workspace.conf
COPY build/runtime/dbus-socket-recovery.conf /etc/systemd/user/dbus.socket.d/recovery.conf
COPY build/runtime/workspace-tmpfiles.conf /etc/tmpfiles.d/workspace.conf
COPY build/runtime/supervisord.conf /etc/supervisor/supervisord.conf
COPY build/runtime/legacy-supervisor.py build/runtime/supervisor-events.py /usr/local/lib/
COPY --chmod=755 build/runtime/container-healthcheck.sh /usr/local/bin/container-healthcheck
COPY build/runtime/update-notice.py /usr/local/lib/update-notice.py
# dockerd starts its own containerd. Start Supervisor only in legacy mode
# and keep the login prompt off the Docker log console.
RUN systemctl --root=/ mask docker.service docker.socket containerd.service supervisor.service console-getty.service && \
    systemctl --root=/ enable dockerd.service code-server.service envoy.service update-notice.service
# Let systemd initialize a different machine ID for each new container.
RUN ln -sf /etc/machine-id /var/lib/dbus/machine-id && truncate -s 0 /etc/machine-id
ARG AIO_RELEASE_TAG
ARG AIO_RELEASE_REPOSITORY
ENV AIO_RELEASE_TAG=${AIO_RELEASE_TAG} AIO_RELEASE_REPOSITORY=${AIO_RELEASE_REPOSITORY}
STOPSIGNAL SIGRTMIN+3
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
