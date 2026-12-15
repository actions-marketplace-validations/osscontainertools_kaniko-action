FROM busybox:1.38@sha256:2d0d9169fc0a3269ef05f24de738404f8dea709fa115a63d6c24190d6a452082 AS base
ARG GREETING
RUN echo "$GREETING" > /greeting

FROM base AS unused
RUN false
