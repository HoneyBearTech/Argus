# Argus blackbox_exporter: probe modules baked in.
# Build context: repository root.
FROM prom/blackbox-exporter:v0.30.0@sha256:a4b19cef2800d1ab47dd77f7feb9cd9295d45419b0354339f45c912358b5286e

COPY blackbox/blackbox.yml /etc/blackbox/blackbox.yml

# The upstream image runs as root. Argus' HTTP and DNS probes don't need it
# (ICMP probes would).
USER 65534:65534

CMD ["--config.file=/etc/blackbox/blackbox.yml"]
