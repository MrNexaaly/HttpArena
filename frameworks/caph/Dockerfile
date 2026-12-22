ARG RUST_VERSION=1.98-trixie
ARG CAPH_REF=73ebbf03a0371851ba8e35acdd8d09eb8f6366eb

FROM rust:${RUST_VERSION} AS build
ARG CAPH_REF

RUN apt-get update && apt-get install -y --no-install-recommends \
      brotli ca-certificates cmake curl git gzip nghttp2-client openssl util-linux && \
    rm -rf /var/lib/apt/lists/* && \
    rustup component add llvm-tools

WORKDIR /src
COPY pgo-train.sh /tmp/pgo-train.sh

RUN git init && \
    git remote add origin https://github.com/Nexaaly/Caph.git && \
    git fetch --depth 1 origin "${CAPH_REF}" && \
    git checkout --detach FETCH_HEAD && \
    HOST_TRIPLE="$(rustc -vV | sed -n 's/^host: //p')" && \
    LLVM_PROFDATA="$(rustc --print sysroot)/lib/rustlib/${HOST_TRIPLE}/bin/llvm-profdata" && \
    rustc -V && curl --version | head -n 2 && h2load --version && brotli --version && \
    CFLAGS="-O3 -march=native" \
    RUSTFLAGS="-C target-cpu=native -C profile-generate=/tmp/pgo-data" \
      cargo build --release --locked --target "${HOST_TRIPLE}" --bin caph && \
    sh /tmp/pgo-train.sh "/src/target/${HOST_TRIPLE}/release/caph" /tmp/pgo-data && \
    "$LLVM_PROFDATA" merge -o /tmp/pgo.profdata /tmp/pgo-data/caph-pgo-*.profraw && \
    "$LLVM_PROFDATA" show --topn=25 /tmp/pgo.profdata && \
    CFLAGS="-O3 -march=native" \
    RUSTFLAGS="-C target-cpu=native -C profile-use=/tmp/pgo.profdata" \
      cargo build --release --locked --target "${HOST_TRIPLE}" --bin caph && \
    cp "/src/target/${HOST_TRIPLE}/release/caph" /src/caph && \
    strip /src/caph && \
    rm -rf /tmp/pgo-data /tmp/pgo.profdata /tmp/pgo-train.sh

FROM debian:trixie-slim

COPY --from=build /src/caph /usr/local/bin/caph
COPY Caphfile /etc/caph/Caphfile

EXPOSE 8080 8081 8443/tcp 8443/udp

CMD ["/usr/local/bin/caph", "run", "--config", "/etc/caph/Caphfile"]
