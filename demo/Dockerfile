# syntax=docker/dockerfile:1
# Try it live demo image. The same file in every package: copy it into your repo's demo/ folder unchanged.
# Build from your repo's root (see AUTHORING.md in the Try it live repo):
#   docker build -f demo/Dockerfile -t <your-registry>/<package>-demo:<version> .
# TRYITLIVE points at where the Try it live builder and runtime images live (override it to use local ones).
ARG TRYITLIVE=ghcr.io/warrenbuckley
FROM ${TRYITLIVE}/tryitlive-builder:17 AS build
COPY demo/ /package/
RUN /tryitlive/build.sh

FROM ${TRYITLIVE}/tryitlive-runtime:17
COPY --from=build --chown=1654:1654 /app ./
