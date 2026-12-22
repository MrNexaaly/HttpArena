ARG RUST_VERSION=1.98-bookworm
ARG CAPH_REF=5c4ba12c49bc4aa9191697a47d949f37fa04f763

FROM rust:${RUST_VERSION} AS build
ARG CAPH_REF

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates cmake git && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN git init && \
    git remote add origin https://github.com/Nexaaly/Caph.git && \
    git fetch --depth 1 origin "${CAPH_REF}" && \
    git checkout --detach FETCH_HEAD && \
    RUSTFLAGS="-C target-cpu=native" cargo build --release --locked --bin caph && \
    strip /src/target/release/caph

FROM debian:bookworm-slim

COPY --from=build /src/target/release/caph /usr/local/bin/caph
COPY Caphfile /etc/caph/Caphfile

EXPOSE 8080 8081 8443/tcp 8443/udp

CMD ["/usr/local/bin/caph", "run", "--config", "/etc/caph/Caphfile"]
