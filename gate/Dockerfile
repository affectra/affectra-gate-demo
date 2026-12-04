# affectra-gate in enforce mode, as its own user, with gate.yaml baked in: enforce mode refuses
# a config not owned by root (ADR 0059 §3), and a bind mount keeps the host's owner.
#
# The `dist` stage downloads the release. To use tarballs you already have instead, replace the
# stage (the sums below still apply; for a gate you built yourself, change them):
#   docker buildx build --load --build-context dist=<dir with the tarball> -t gate-demo-gate gate
#   docker compose up -d --no-build gate notes
ARG GATE_VERSION=0.2.0

FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e AS fetch
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl && rm -rf /var/lib/apt/lists/*

FROM fetch AS dist
ARG GATE_VERSION
ARG TARGETARCH
ARG GATE_BASE_URL=https://packages.affectra.eu/releases/affectra-gate
WORKDIR /
RUN curl -fsSLO "$GATE_BASE_URL/$GATE_VERSION/affectra-gate_${GATE_VERSION}_linux_${TARGETARCH}.tar.gz"

FROM debian:bookworm-slim@sha256:e67eeead736ff7bbe258ef088bff683635c561b1fcfefad0806c1df4ab49ce0e
ARG GATE_VERSION
ARG TARGETARCH
# From the release's SHA256SUMS. A bump changes GATE_VERSION and both sums.
ARG GATE_SHA256_amd64=cfa45069356aa016ed08f5e3884a17c768b899fc9cb766bf261ced8289a8de96
ARG GATE_SHA256_arm64=e664ddc13ccaac17f6a1eaa7cf0f50361cf571119a801ec2290ddc67488f33d6
COPY --from=dist /affectra-gate_${GATE_VERSION}_linux_${TARGETARCH}.tar.gz /tmp/gate.tar.gz
# caller.sha256: the agent's token's hash, written by ./demo up (a file, so a new token rebuilds this layer)
COPY gate.yaml.tmpl caller.sha256 /tmp/
RUN set -e; \
    GATE_TOKEN_SHA256=$(cat /tmp/caller.sha256); \
    case "$TARGETARCH" in amd64) want=$GATE_SHA256_amd64;; arm64) want=$GATE_SHA256_arm64;; *) echo "no gate for $TARGETARCH" >&2; exit 1;; esac; \
    echo "$want  /tmp/gate.tar.gz" | sha256sum -c -; \
    tar -xzf /tmp/gate.tar.gz -C /tmp --strip-components=1; \
    install -m 0755 /tmp/affectra-gate /usr/local/bin/affectra-gate; \
    echo "$GATE_TOKEN_SHA256" | grep -Eqx '[0-9a-f]{64}' || { echo "no caller token hash: run ./demo up" >&2; exit 1; }; \
    install -d -m 0755 /etc/affectra; \
    sed "s/\${GATE_TOKEN_SHA256}/$GATE_TOKEN_SHA256/" /tmp/gate.yaml.tmpl > /etc/affectra/gate.yaml; \
    chmod 0644 /etc/affectra/gate.yaml; \
    useradd --system --user-group --no-create-home --shell /usr/sbin/nologin affectra-gate; \
    install -d -m 0755 /var/lib/affectra; \
    install -d -m 0700 -o affectra-gate -g affectra-gate /var/lib/affectra/gate; \
    rm -rf /tmp/*
USER affectra-gate
ENTRYPOINT ["affectra-gate"]
CMD ["--listen", "127.0.0.1:8765"]
