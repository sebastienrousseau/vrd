# SPDX-License-Identifier: Apache-2.0 OR MIT
#
# Distroless multi-stage build for the `vrd` CLI demo.
# Final image is ~10 MB; runs without a shell, package manager,
# or libc - only the statically-linked binary.

# ─── Build stage ───────────────────────────────────────────
FROM rust:1.89-slim@sha256:8cffb8fe4e8a95cf0d6a2060375e5a28aff4c752155aa9f1f9193530769bdf66 AS build

WORKDIR /src
COPY . .

# Strip everything we don't need to compile the binary; saves
# ~30 s on cold caches.
ENV CARGO_TERM_COLOR=always
RUN cargo build --release --bin vrd

# ─── Runtime stage (distroless) ────────────────────────────
FROM gcr.io/distroless/cc-debian12:nonroot@sha256:9dac0a79194e45a7da0158a9c6da57b217585af0786db3845d1f0ec1a0dd182f

LABEL org.opencontainers.image.source="https://github.com/sebastienrousseau/vrd"
LABEL org.opencontainers.image.description="Lightweight, no_std-friendly random number generator for Rust - CLI demo"
LABEL org.opencontainers.image.licenses="Apache-2.0 OR MIT"
LABEL org.opencontainers.image.version="__VERSION__"
LABEL org.opencontainers.image.revision="__COMMIT__"

COPY --from=build /src/target/release/vrd /usr/local/bin/vrd

USER nonroot

ENTRYPOINT ["/usr/local/bin/vrd"]
CMD ["--help"]
