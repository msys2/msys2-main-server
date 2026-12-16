FROM ubuntu:26.04

RUN apt-get update && \
  DEBIAN_FRONTEND=noninteractive apt-get install -yq --no-install-recommends rsync util-linux && \
  apt-get clean autoclean && \
  apt-get autoremove -y && \
  rm -rf /var/lib/apt/lists/*

RUN useradd -ms /bin/bash rsyncuser
USER rsyncuser

EXPOSE 873

CMD ["/usr/bin/ionice", "-c", "3", "/usr/bin/rsync", "--verbose", "--no-detach", "--daemon", "--bwlimit=19531", "--config", "/etc/rsyncd.conf"]
