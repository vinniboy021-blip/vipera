# INTENTIONAL MISCONFIGURATION: This container simulates D-Bus policy without user restriction
# and writable systemd user unit dirs. DO NOT deploy outside an isolated lab environment.
FROM debian:12-slim
RUN apt-get update -qq && apt-get install -y --no-install-recommends \
    dbus systemd procps 2>/dev/null && rm -rf /var/lib/apt/lists/*
RUN useradd -m ctf
# D-Bus policy sem restricao de usuario (misconfiguracao intencional)
RUN mkdir -p /etc/dbus-1/system.d && \
    printf '<busconfig>\n  <policy context="default">\n    <allow send_destination="*"/>\n    <allow receive_sender="*"/>\n  </policy>\n</busconfig>\n' \
    > /etc/dbus-1/system.d/insecure.conf
# Systemd user unit dir gravavel por todos (misconfiguracao intencional)
RUN mkdir -p /etc/systemd/user && chmod 777 /etc/systemd/user
USER ctf
CMD ["/bin/bash"]
