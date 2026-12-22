FROM debian:bookworm-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates \
        ldap-utils \
        openssl \
        slapd && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /usr/local/bin/openldap-entrypoint.sh
RUN chmod +x /usr/local/bin/openldap-entrypoint.sh

EXPOSE 389 636

ENTRYPOINT ["/usr/local/bin/openldap-entrypoint.sh"]
