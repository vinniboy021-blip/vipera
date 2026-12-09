FROM debian:12-slim
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    bash procps python3 tcpdump strace 2>/dev/null && rm -rf /var/lib/apt/lists/*
RUN useradd -m ctf
USER ctf
CMD ["/bin/bash"]
