# keywitness-agent and keywitness-witness, built from source. Published as ghcr.io/clm-mt/keywitness
# (linux/amd64, linux/arm64) by .github/workflows/images.yml.
FROM rust:1-bookworm AS build
WORKDIR /src
COPY . .
RUN cargo build --release --locked -p keywitness-server --bin keywitness-agent -p keywitness-witness --bin keywitness-witness

FROM debian:bookworm-slim
LABEL org.opencontainers.image.source=https://github.com/clm-mt/keywitness org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.description="KeyWitness agent and witness"
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/* \
 && useradd -r -u 10001 -m keywitness \
 && mkdir -p /var/lib/keywitness /etc/keywitness /srv/keywitness \
 && chown keywitness /var/lib/keywitness /etc/keywitness /srv/keywitness
COPY --from=build /src/target/release/keywitness-agent /src/target/release/keywitness-witness /usr/local/bin/
USER keywitness
ENV KEYWITNESS_DIR=/etc/keywitness
CMD ["keywitness-agent", "--help"]
