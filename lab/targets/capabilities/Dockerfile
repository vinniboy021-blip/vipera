# INTENTIONAL MISCONFIGURATION: This container assigns dangerous capabilities to
# tcpdump (cap_net_raw) and strace (cap_sys_ptrace) for training purposes.
# DO NOT deploy outside an isolated lab environment.
FROM debian:12-slim
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    bash procps python3 tcpdump strace libcap2-bin 2>/dev/null && rm -rf /var/lib/apt/lists/*
# Aplicar capabilities perigosas (misconfigurações intencionais)
RUN setcap cap_net_raw+eip /usr/bin/tcpdump && \
    setcap cap_sys_ptrace+eip /usr/bin/strace
RUN useradd -m ctf
USER ctf
CMD ["/bin/bash"]
