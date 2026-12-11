# INTENTIONAL MISCONFIGURATION: This container simulates NFS no_root_squash misconfiguration.
# /etc/exports exposes / with no_root_squash. DO NOT deploy outside an isolated lab environment.
FROM debian:12-slim
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    nfs-kernel-server procps 2>/dev/null && rm -rf /var/lib/apt/lists/*
# Configurar NFS com no_root_squash (misconfiguracao intencional)
RUN echo '/ *(rw,no_root_squash,no_all_squash,sync,no_subtree_check)' > /etc/exports && \
    echo '/home *(rw,no_root_squash,sync)' >> /etc/exports
CMD ["/bin/bash"]
