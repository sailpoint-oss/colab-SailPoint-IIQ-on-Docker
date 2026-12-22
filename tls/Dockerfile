FROM debian:bookworm-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c
RUN apt-get update && apt-get install -y --no-install-recommends openssl && rm -rf /var/lib/apt/lists/*
COPY entrypoint.sh /usr/local/bin/prepare-sql-tls
RUN chmod 0555 /usr/local/bin/prepare-sql-tls
ENTRYPOINT ["/usr/local/bin/prepare-sql-tls"]
