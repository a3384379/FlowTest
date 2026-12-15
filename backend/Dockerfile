ARG FLOWTEST_PYTHON_BASE=python-base-source
ARG FLOWTEST_K6_BASE=k6-base-source
ARG FLOWTEST_DOCKER_CLI_BASE=docker-cli-base-source
ARG FLOWTEST_ENVIRONMENT_DAEMON_BASE=environment-daemon-source

FROM ghcr.io/astral-sh/uv:0.11.32 AS uv
FROM golang:1.26.9-alpine3.23@sha256:6750308561953d451210ed1a8086d36c8c8bdcbf672d38d9d0d424b8a7a0216c AS go-toolchain

RUN apk add --no-cache git make
ENV GOTOOLCHAIN=local

FROM go-toolchain AS k6-builder
WORKDIR /src/k6-build
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    set -eux; \
    go mod init flowtest.local/k6-build; \
    go get go.k6.io/k6/v2@v2.2.0 google.golang.org/grpc@v1.83.2 \
        github.com/andybalholm/brotli@v1.2.7 github.com/klauspost/compress@v1.20.2 \
        golang.org/x/net@v0.62.0; \
    GOBIN=/out CGO_ENABLED=0 go install go.k6.io/k6/v2; \
    go version -m /out/k6 | grep -F 'go1.26.9'; \
    go version -m /out/k6 | grep -F 'google.golang.org/grpc' | grep -F 'v1.83.2'; \
    go version -m /out/k6 | grep -F 'github.com/andybalholm/brotli' | grep -F 'v1.2.7'; \
    go version -m /out/k6 | grep -F 'github.com/klauspost/compress' | grep -F 'v1.20.2'; \
    go version -m /out/k6 | grep -F 'golang.org/x/net' | grep -F 'v0.62.0'; \
    /out/k6 version | grep -F 'k6 v2.2.0'

FROM scratch AS k6-base-source
COPY --from=k6-builder /out/k6 /out/k6

FROM go-toolchain AS docker-cli-builder
WORKDIR /go/src/github.com/docker/cli
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    set -eux; \
    git init; \
    git remote add origin https://github.com/docker/cli.git; \
    git fetch --depth 1 origin a7dcaa6fdb6ed04aacbfdc76357fdae01605609e; \
    git checkout --detach FETCH_HEAD; \
    test "$(git rev-parse HEAD)" = a7dcaa6fdb6ed04aacbfdc76357fdae01605609e; \
    cp vendor.mod go.mod; \
    cp vendor.sum go.sum; \
    go get google.golang.org/grpc@v1.83.2 github.com/klauspost/compress@v1.20.2 \
        golang.org/x/net@v0.62.0; \
    go mod vendor; \
    grep -Fx '# google.golang.org/grpc v1.83.2' vendor/modules.txt; \
    mv go.mod vendor.mod; \
    mv go.sum vendor.sum; \
    SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)" \
        VERSION=29.7.2 \
        GITCOMMIT=a7dcaa6fdb6ed04aacbfdc76357fdae01605609e \
        CGO_ENABLED=0 \
        GO_STRIP=1 \
        ./scripts/build/binary; \
    install -D build/docker /out/docker; \
    go version -m /out/docker | grep -F 'go1.26.9'; \
    /out/docker --version | grep -F 'Docker version 29.7.2'

FROM scratch AS docker-cli-base-source
COPY --from=docker-cli-builder /out/docker /out/docker

FROM ${FLOWTEST_DOCKER_CLI_BASE} AS selected-docker-cli-base

FROM go-toolchain AS dockerd-builder
RUN apk add --no-cache bash build-base libseccomp-dev libseccomp-static linux-headers pkgconf
WORKDIR /src/moby
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    set -eux; \
    git init; \
    git remote add origin https://github.com/moby/moby.git; \
    git fetch --depth 1 origin 6a43e3d5afddf4111da0f864bbc7cae5d7e95001; \
    git checkout --detach FETCH_HEAD; \
    test "$(git rev-parse HEAD)" = 6a43e3d5afddf4111da0f864bbc7cae5d7e95001; \
    go get github.com/containerd/containerd/v2@v2.3.7 \
        github.com/go-openapi/swag/yamlutils@v0.27.1 google.golang.org/grpc@v1.83.2 \
        github.com/go-jose/go-jose/v4@v4.1.6 github.com/klauspost/compress@v1.20.2 \
        golang.org/x/crypto@v0.58.0 \
        golang.org/x/net@v0.62.0; \
    go mod vendor; \
    SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)" \
        VERSION=29.7.2 \
        DOCKER_GITCOMMIT=6a43e3d5afddf4111da0f864bbc7cae5d7e95001 \
        DOCKER_STATIC=1 \
        BUILDFLAGS=-buildvcs=false \
        PREFIX=/out \
        ./hack/make.sh binary-daemon; \
    go version -m /out/bundles/binary-daemon/dockerd | grep -F 'go1.26.9'; \
    go version -m /out/bundles/binary-daemon/dockerd | grep -F 'github.com/containerd/containerd/v2' | grep -F 'v2.3.7'; \
    go version -m /out/bundles/binary-daemon/dockerd | grep -F 'google.golang.org/grpc' | grep -F 'v1.83.2'; \
    go version -m /out/bundles/binary-daemon/dockerd | grep -F 'golang.org/x/crypto' | grep -F 'v0.58.0'; \
    /out/bundles/binary-daemon/dockerd --version | grep -F 'Docker version 29.7.2'

FROM go-toolchain AS containerd-builder
WORKDIR /src/containerd
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    set -eux; \
    git init; \
    git remote add origin https://github.com/containerd/containerd.git; \
    git fetch --depth 1 origin 6f589cf13dc01a5b493911355427e05b2ff005d7; \
    git checkout --detach FETCH_HEAD; \
    test "$(git rev-parse HEAD)" = 6f589cf13dc01a5b493911355427e05b2ff005d7; \
    git tag v2.3.7; \
    go get \
        golang.org/x/sync@v0.24.0 \
        golang.org/x/text@v0.43.0 \
        golang.org/x/net@v0.62.0 \
        github.com/go-jose/go-jose/v4@v4.1.6 \
        github.com/klauspost/compress@v1.20.2 \
        google.golang.org/grpc@v1.83.2; \
    go mod download all; \
    go mod vendor; \
    make \
        VERSION=v2.3.7 \
        REVISION=6f589cf13dc01a5b493911355427e05b2ff005d7 \
        bin/containerd bin/ctr bin/containerd-shim-runc-v2; \
    go version -m bin/containerd | grep -F 'google.golang.org/grpc' | grep -F 'v1.83.2'; \
    go version -m bin/ctr | grep -F 'google.golang.org/grpc' | grep -F 'v1.83.2'; \
    go version -m bin/containerd-shim-runc-v2 | grep -F 'google.golang.org/grpc' | grep -F 'v1.83.2'

FROM docker:29.7.2-dind@sha256:12e683a161823b2a839aeea999b9d960e6e1f9a97b1679ad6b441982e2d9cf07 AS environment-daemon-base
# Alpine 3.24's x86_64 repository has not backported util-linux 2.42.3 yet.
# Install only the two signed, fixed-version library APKs when needed; keep
# stable repositories and normal signature/dependency validation unchanged.
RUN set -eux; \
    apk upgrade --no-cache; \
    for patch_package in libblkid libuuid; do \
        if ! apk info --exists "${patch_package}>=2.42.3-r0"; then \
            wget -T 30 -O "/tmp/${patch_package}-2.42.3-r0.apk" \
                "https://dl-cdn.alpinelinux.org/alpine/edge/main/$(apk --print-arch)/${patch_package}-2.42.3-r0.apk"; \
            apk add --no-cache "/tmp/${patch_package}-2.42.3-r0.apk"; \
            rm "/tmp/${patch_package}-2.42.3-r0.apk"; \
        fi; \
        apk info --exists "${patch_package}>=2.42.3-r0"; \
    done; \
    ldd /usr/lib/libblkid.so.1; \
    ldd /usr/lib/libuuid.so.1; \
    mkfs.ext4 -V; \
    btrfs version; \
    rm -f \
        /usr/local/libexec/docker/cli-plugins/docker-buildx \
        /usr/local/libexec/docker/cli-plugins/docker-compose

FROM environment-daemon-base AS environment-daemon-source
COPY --from=selected-docker-cli-base /out/docker /usr/local/bin/docker
COPY --from=dockerd-builder /out/bundles/binary-daemon/dockerd /usr/local/bin/dockerd
COPY --from=containerd-builder /src/containerd/bin/containerd /usr/local/bin/containerd
COPY --from=containerd-builder /src/containerd/bin/ctr /usr/local/bin/ctr
COPY --from=containerd-builder /src/containerd/bin/containerd-shim-runc-v2 /usr/local/bin/containerd-shim-runc-v2
RUN set -eux; \
    containerd --version; \
    ctr --version

FROM ${FLOWTEST_ENVIRONMENT_DAEMON_BASE} AS environment-daemon
RUN apk add --no-cache --upgrade 'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32' \
    'libcrypto3>=3.5.10-r0' 'libssl3>=3.5.10-r0' 'openssl>=3.5.10-r0' \
    'pcre2>=10.49-r0' 'libexpat>=2.9.0-r0' \
    'musl>=1.2.6-r3' 'musl-utils>=1.2.6-r3' 'zlib>=1.4-r0' \
    'brotli-libs>=1.2.1-r0' 'libcurl>=8.23.0-r0' \
    'openssh-client-common>=10.3_p1-r2' 'openssh-client-default>=10.3_p1-r2' \
    'openssh-keygen>=10.3_p1-r2' \
    && apk info --exists 'libexpat>=2.9.0-r0'

FROM debian:trixie-slim AS python-base-source

ENV PATH="/usr/local/bin:$PATH" \
    PYTHON_VERSION="3.13.18" \
    PYTHON_SHA256="abb0102e6d4ae027509bcb82327d9dd85515b44a3ba8ad538cfc5e9847029f68"

# Build the signed CPython maintenance release with an explicit checksum.
# 3.13.18 adds the CA distrust fix for CVE-2026-115557.
RUN set -eux; \
    saved_apt_mark="$(apt-mark showmanual)"; \
    apt-get update; \
    apt-get upgrade -y; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        dpkg-dev \
        gcc \
        gnupg \
        libbluetooth-dev \
        libbz2-dev \
        libc6-dev \
        libdb-dev \
        libffi-dev \
        libgdbm-dev \
        liblzma-dev \
        libncursesw5-dev \
        libreadline-dev \
        libsqlite3-dev \
        libssl-dev \
        make \
        netbase \
        patch \
        tk-dev \
        tzdata \
        uuid-dev \
        wget \
        xz-utils \
        zlib1g-dev; \
    wget -O python.tar.xz \
        "https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tar.xz"; \
    echo "${PYTHON_SHA256} *python.tar.xz" | sha256sum -c -; \
    wget -O python.tar.xz.asc \
        "https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tar.xz.asc"; \
    export GNUPGHOME="$(mktemp -d)"; \
    gpg --batch --keyserver hkps://keys.openpgp.org \
        --recv-keys 7169605F62C751356D054A26A821E680E5FA6305; \
    gpg --batch --verify python.tar.xz.asc python.tar.xz; \
    gpgconf --kill all; \
    rm -rf "${GNUPGHOME}" python.tar.xz.asc; \
    mkdir -p /usr/src/python; \
    tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; \
    rm python.tar.xz; \
    cd /usr/src/python; \
    build_arch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; \
    ./configure \
        --build="${build_arch}" \
        --enable-loadable-sqlite-extensions \
        --enable-optimizations \
        --enable-option-checking=fatal \
        --enable-shared \
        --with-ensurepip; \
    make -j "$(nproc)"; \
    LD_LIBRARY_PATH=. ./python -m test -m test_sneaky_hardlink_relocation test_tarfile; \
    make install; \
    cd /; \
    rm -rf /usr/src/python; \
    find /usr/local -depth \
        \( \
            \( -type d -a \( -name test -o -name tests -o -name idle_test \) \) \
            -o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) \
        \) -exec rm -rf '{}' +; \
    ldconfig; \
    apt-mark auto '.*' > /dev/null; \
    if test -n "${saved_apt_mark}"; then apt-mark manual ${saved_apt_mark}; fi; \
    find /usr/local -type f -executable -not -name '*tkinter*' -exec ldd '{}' ';' \
        | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' \
        | sort -u \
        | xargs -rt dpkg-query --search \
        | awk 'sub(":$", "", $1) { print $1 }' \
        | sort -u \
        | xargs -r apt-mark manual; \
    apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; \
    apt-get dist-clean; \
    python3 --version; \
    pip3 --version

RUN set -eux; \
    for source_name in idle3 pip3 pydoc3 python3 python3-config; do \
        target_name="$(echo "${source_name}" | tr -d 3)"; \
        test -s "/usr/local/bin/${source_name}"; \
        test ! -e "/usr/local/bin/${target_name}"; \
        ln -s "${source_name}" "/usr/local/bin/${target_name}"; \
    done

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

FROM ${FLOWTEST_PYTHON_BASE} AS python-runtime
# Refresh fixed Debian libraries after selecting the reusable Python base.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends --only-upgrade \
        libc6 libc-bin libssl3t64 openssl-provider-legacy libpcre2-8-0; \
    dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libc6)" ge '2.41-12+deb13u6'; \
    dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libc-bin)" ge '2.41-12+deb13u6'; \
    dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libssl3t64)" ge '3.5.10-1~deb13u1'; \
    dpkg --compare-versions "$(dpkg-query -W -f='${Version}' openssl-provider-legacy)" ge '3.5.10-1~deb13u1'; \
    dpkg --compare-versions "$(dpkg-query -W -f='${Version}' libpcre2-8-0)" ge '10.46-1~deb13u3'; \
    apt-get dist-clean
WORKDIR /app

COPY --from=uv /uv /uvx /bin/
COPY pyproject.toml uv.lock README.md ./
RUN uv sync --frozen --no-dev --no-install-project
COPY app ./app
COPY alembic.ini ./alembic.ini
COPY migrations ./migrations
RUN uv sync --frozen --no-dev

ENV PATH="/app/.venv/bin:$PATH"

EXPOSE 8000

CMD ["sh", "-c", "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port 8000"]

FROM ${FLOWTEST_K6_BASE} AS selected-k6-base

FROM python-runtime AS performance-runtime
COPY --from=selected-k6-base /out/k6 /usr/local/bin/k6
RUN set -eux; \
    groupadd --gid 65532 flowtest; \
    useradd --uid 65532 --gid 65532 --no-create-home --home-dir /tmp \
        --shell /usr/sbin/nologin flowtest; \
    k6 version | grep -F 'k6 v2.2.0'
ENV HOME=/tmp
USER flowtest

FROM python-runtime AS environment-runtime
COPY --from=selected-docker-cli-base /out/docker /usr/local/bin/docker
RUN set -eux; \
    groupadd --gid 65532 flowtest; \
    useradd --uid 65532 --gid 65532 --no-create-home --home-dir /tmp \
        --shell /usr/sbin/nologin flowtest; \
    docker --version
ENV HOME=/tmp
USER flowtest

FROM python-runtime AS runner-runtime
RUN set -eux; \
    groupadd --gid 65532 flowtest; \
    useradd --uid 65532 --gid 65532 --no-create-home --home-dir /tmp \
        --shell /usr/sbin/nologin flowtest; \
    install --directory --owner=65532 --group=65532 --mode=0700 /var/lib/flowtest-runner
ENV HOME=/tmp
USER flowtest
ENTRYPOINT ["python", "-m", "app.runner.agent"]

FROM python-runtime AS application-runtime
