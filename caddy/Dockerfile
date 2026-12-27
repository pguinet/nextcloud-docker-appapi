# Caddy avec le WAF Coraza (OWASP CRS embarque dans le module)
ARG CADDY_VERSION=2.11.9

FROM caddy:${CADDY_VERSION}-builder AS builder
ARG CORAZA_CADDY_VERSION=v2.7.1
# Dependances forcees au-dela de celles de Caddy pour des correctifs de securite
# x/net : CVE-2026-78661 ; klauspost/compress : CVE-2026-116591 (zstd)
# coraza : v3.9.0 est une version de securite (18 avis dont GHSA-3v33-7v5w-rmcf, High),
# alors que coraza-caddy v2.7.1 embarque encore la v3.8.2. CORAZA_VERSION fixe aussi
# coraza.conf-recommended. A retirer des que coraza-caddy publie une version a jour.
ARG CORAZA_VERSION=v3.9.0
ARG X_NET_VERSION=v0.65.0
ARG COMPRESS_VERSION=v1.20.5
RUN xcaddy build --with github.com/corazawaf/coraza-caddy/v2@${CORAZA_CADDY_VERSION} \
    --replace github.com/corazawaf/coraza/v3=github.com/corazawaf/coraza/v3@${CORAZA_VERSION} \
    --replace github.com/corazawaf/coraza-coreruleset/coraza/v3=github.com/corazawaf/coraza-coreruleset/coraza/v3@${CORAZA_VERSION} \
    --replace golang.org/x/net=golang.org/x/net@${X_NET_VERSION} \
    --replace github.com/klauspost/compress=github.com/klauspost/compress@${COMPRESS_VERSION}

# Plugin CRS d'exclusions Nextcloud : evite les faux positifs WebDAV, CalDAV, editeur...
# https://github.com/coreruleset/nextcloud-rule-exclusions-plugin
# Telecharge ici : l'image finale n'a pas de shell pour un RUN.
ARG NC_PLUGIN_URL=https://raw.githubusercontent.com/coreruleset/nextcloud-rule-exclusions-plugin/v1.8.1/plugins
ADD --chmod=644 --checksum=sha256:b29bff5dc90f9d7769c14806fcebb8de571dbe372bdf4b371c43bb564320f2f8 \
    ${NC_PLUGIN_URL}/nextcloud-rule-exclusions-config.conf /crs-plugins/
ADD --chmod=644 --checksum=sha256:5961ff529dcd59fdd0faa3c34720e3ec735d0f8a74437e9d0fdc9361d8671049 \
    ${NC_PLUGIN_URL}/nextcloud-rule-exclusions-before.conf /crs-plugins/
RUN mkdir -p /data/logs

# Docker Hardened Image : nonroot (uid 65532), sans shell ni gestionnaire de paquets
FROM dhi.io/caddy:${CADDY_VERSION}
COPY --from=builder /usr/bin/caddy /usr/local/bin/caddy
COPY --from=builder /crs-plugins/ /etc/caddy/crs-plugins/
# /data appartient a root dans l'image : sans ce repertoire, un volume caddy_data neuf
# n'aurait pas de logs/ inscriptible pour le log d'acces (Caddyfile : /data/logs)
COPY --from=builder --chown=65532:65532 /data/logs /data/logs
