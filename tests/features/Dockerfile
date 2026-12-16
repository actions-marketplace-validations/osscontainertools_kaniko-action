FROM busybox:1.38@sha256:850f8d5ddea5167d5818f023fbbf809d9dcffc9d3c844e597e26b27b401ab7d5
USER 1000
COPY owned /owned
USER 0
RUN --mount=type=secret,id=github_token test -s /run/secrets/github_token
RUN --mount=type=secret,id=netrc grep -q '^machine github.com login x-access-token password .' /run/secrets/netrc
