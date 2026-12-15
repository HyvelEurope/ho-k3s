ARG ALPINE_VERSION="3.25"

FROM alpine:${ALPINE_VERSION} AS build

RUN apk add --no-cache sops upx git && \
    upx --best --lzma /usr/bin/sops && \
    apk del upx apk-tools && \
    adduser -D app -u 40105 && \
    rm -rf /lib/apk /etc/apk /var/cache/apk

FROM scratch
COPY --from=build / /

WORKDIR /home/app
USER app

ENTRYPOINT ["/bin/sh"]
