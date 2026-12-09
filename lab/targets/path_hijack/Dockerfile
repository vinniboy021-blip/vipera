FROM debian:12-slim
RUN apt-get update -qq && apt-get install -y --no-install-recommends bash procps 2>/dev/null && rm -rf /var/lib/apt/lists/*
RUN useradd -m ctf && \
    mkdir -p /opt/tools && \
    chmod 777 /opt/tools
# Script SUID que chama ps sem caminho absoluto
COPY vuln_script.sh /usr/local/bin/status_check
RUN chmod 4755 /usr/local/bin/status_check
USER ctf
ENV PATH=/opt/tools:/usr/local/bin:/usr/bin:/bin
CMD ["/bin/bash"]
