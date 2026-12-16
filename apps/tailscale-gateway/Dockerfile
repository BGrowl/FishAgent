FROM ghcr.io/tailscale/tailscale:latest AS tailscale-bin

FROM node:24-alpine
WORKDIR /app
ENV NODE_ENV=production
ENV TZ=Asia/Shanghai
ENV TAILSCALE_GATEWAY_HOST=0.0.0.0
ENV TAILSCALE_GATEWAY_PORT=18090
ENV TAILSCALE_GATEWAY_SOCKS_PORT=18091
ENV TAILSCALE_STATE_ROOT=/var/lib/tailscale-gateway

RUN apk add --no-cache ca-certificates tzdata
COPY --from=tailscale-bin /usr/local/bin/tailscale /usr/local/bin/tailscale
COPY --from=tailscale-bin /usr/local/bin/tailscaled /usr/local/bin/tailscaled
COPY apps/tailscale-gateway/src ./src

VOLUME ["/var/lib/tailscale-gateway"]
EXPOSE 18090 18091

HEALTHCHECK --interval=10s --timeout=3s --retries=10 \
  CMD node -e "fetch('http://127.0.0.1:' + (process.env.TAILSCALE_GATEWAY_PORT || 18090) + '/healthz').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "src/server.mjs"]
