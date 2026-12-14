FROM busybox:1.37.0-musl@sha256:f6a95d611e0a8780fabdb2aec43e31275b2720dfefa3e41b16835bfc42454478
COPY index.html /srv/index.html
USER 65532:65532
ENTRYPOINT ["httpd", "-f", "-p", "8080", "-h", "/srv"]
