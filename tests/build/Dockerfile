FROM busybox:1.38@sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5 AS base
ARG GREETING
RUN echo "$GREETING" > /greeting

FROM base AS unused
RUN false
