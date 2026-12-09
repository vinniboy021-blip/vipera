FROM debian:12-slim
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    bash procps findutils 2>/dev/null && rm -rf /var/lib/apt/lists/*
RUN useradd -m ctf
# docker.sock montado via compose
CMD ["/bin/bash"]
