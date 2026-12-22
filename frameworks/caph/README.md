# Caph

[Caph](https://caphserver.com) ([Nexaaly/Caph](https://github.com/Nexaaly/Caph)) is a reverse proxy, load balancer, and static file server for Linux written in Rust on three pinned runtime crates (`tokio`, `rustls`, and `aws-lc-rs`). Every protocol (HTTP/1.1, HTTP/2, HPACK, QUIC, HTTP/3, QPACK, ACME, DNS, caching, and compression) is implemented directly in the workspace.

## Configuration

This entry runs stock Caph from `Caphfile` with no custom benchmark handler module:

* `accessLog off`: disables per request JSON access logs during benchmarks.
* `httpPort 8080` and `httpsPort 8443`: binds only the arena ports (`:8080` plaintext HTTP/1.1 for readiness and resilience probes, `:8081` HTTP/1.1 over TLS, and `:8443` HTTP/2 over TCP and HTTP/3 over QUIC) without opening port 80.
* `maxConnectionsPerClient off`: disables the default 512 per IP connection cap so all load generator connections from `localhost` are admitted while `maxConnections auto` still guards open file descriptors.
* `serveFiles /static/* /data`: serves `/data/static/*` directly from the mounted volume using Caph's native static file handler, ready packed `.zst`/`.br`/`.gz` sidecars, and bounded per worker file cache that revalidates `(dev, ino, len, mtime, ctime)` against disk every second.
* Build flags: compiled from a pinned commit/tag with `RUSTFLAGS="-C target-cpu=native"` for the benchmark host CPU.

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
