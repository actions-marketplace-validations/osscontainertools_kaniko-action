FROM busybox:1.38@sha256:2d0d9169fc0a3269ef05f24de738404f8dea709fa115a63d6c24190d6a452082
USER 1000
COPY owned /owned
USER 0
RUN --mount=type=secret,id=github_token test -s /run/secrets/github_token
RUN --mount=type=secret,id=netrc grep -q '^machine github.com login x-access-token password .' /run/secrets/netrc
