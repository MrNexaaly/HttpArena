# Caph

[Caph](https://caphserver.com) ([Nexaaly/Caph](https://github.com/Nexaaly/Caph)) is a reverse proxy, load balancer, and static file server for Linux written in Rust on three pinned runtime crates (`tokio`, `rustls`, and `aws-lc-rs`). Every protocol (HTTP/1.1, HTTP/2, HPACK, QUIC, HTTP/3, QPACK, ACME, DNS, caching, and compression) is implemented directly in the workspace.

## Architecture and fast paths

* Thread per core `SO_REUSEPORT` TCP workers and per worker `SO_REUSEPORT` QUIC UDP reactors run on one `current_thread` Tokio runtime per available CPU (no runtime OS CPU pinning).
* Preformatted HTTP/1.1 static fast paths and inline HTTP/2 (stateless HPACK) and HTTP/3 (stateless QPACK) static fast paths answer cached `GET` and `HEAD` requests directly without per request task spawns.
* The QUIC UDP reactor batches reads with `recvmmsg`, transmits paced bursts with `sendmmsg` and `UDP_SEGMENT` GSO, streams cached `Arc<[u8]>` bodies with zero copy via `Connection::write_shared`, and runs RFC 8899 DPLPMTUD with automatic fallback on `EMSGSIZE` or unsupported offload.

## Configuration

This entry runs stock Caph from `Caphfile` with no custom benchmark handler module:

* `accessLog off`: disables per request JSON access logs during benchmarks.
* `httpPort 8080` and `httpsPort 8443`: binds only the arena ports (`:8080` plaintext HTTP/1.1 for readiness and resilience probes, `:8081` HTTP/1.1 over TLS, and `:8443` HTTP/2 over TCP and HTTP/3 over QUIC) without opening port 80.
* `maxConnectionsPerClient off`: disables the default 512 per IP connection cap so all load generator connections from `localhost` are admitted while `maxConnections auto` still guards open file descriptors.
* `serveFiles /static/* /data`: serves `/data/static/*` directly from the mounted volume using Caph's native static file handler, ready packed `.zst`/`.br`/`.gz` sidecars, and a bounded per worker file cache that revalidates `(dev, ino, len, mtime, ctime)` on demand after one second (with a bounded two second stale window during background revalidation).

## Build

* Pinned upstream commit (`CAPH_REF`) built on `rust:1.98-trixie` and packaged into `debian:trixie-slim` containing only the stripped `caph` binary and `Caphfile`.
* Compiled with `RUSTFLAGS="-C target-cpu=native"` and `CFLAGS="-O3 -march=native"` for the benchmark host CPU, so the image must be built on a CPU compatible with the execution host.
* Two stage Rust PGO (`-C profile-generate` and `-C profile-use` with explicit `--target`, matching fat LTO, and `llvm-tools` `llvm-profdata`): `pgo-train.sh` pins the instrumented training server to at most two CPUs via `taskset` during the build stage and exercises HTTP/1.1 TLS, HTTP/2, and HTTP/3 (QUIC) against temporary self signed certificates and synthetic static assets under `/tmp` before compiling the final binary. No training assets, certificates, or build tools are copied into the runtime image.

## Profiles

* `static-tls` (port 8081, HTTP/1.1 over TLS 1.3)
* `static-h2` (port 8443, HTTP/2 over TLS 1.3)
* `static-h3` (port 8443/udp, HTTP/3 over QUIC)
* `resilience` (adversarial slow, parser, TLS, and descriptor exhaustion attacks)

## Running locally

```bash
./scripts/validate.sh caph
./scripts/benchmark.sh caph static-tls,static-h2,static-h3
./scripts/resilience.sh caph
```
