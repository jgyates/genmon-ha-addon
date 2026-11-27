FROM ghcr.io/home-assistant/base-debian:bookworm

ARG GENMON_REPO="https://github.com/jgyates/genmon.git"
ARG GENMON_REF="master"

# cmake must be present or genloader tries to apt-get it on every start
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        python3 \
        python3-pip \
        python3-dev \
        build-essential \
        cmake \
        swig \
        libssl-dev \
        libffi-dev \
        git \
        procps \
        nginx \
    && rm -f /usr/lib/python3*/EXTERNALLY-MANAGED \
    && rm -rf /var/lib/apt/lists/*

# Docker reuses cached layers, which would keep an old genmon. The ref list changes whenever the
# genmon repo moves, so "Rebuild" fetches new commits; BUILD_VERSION (set by Supervisor) makes every
# app version download genmon again. Placed after apt so that layer stays cached.
ADD ${GENMON_REPO}/info/refs?service=git-upload-pack /tmp/genmon-refs
ARG BUILD_VERSION

# No .git: a git pull would change a copy that is lost on restart. The web UI "Update" rebuilds
# the app instead (genmon-update); genmon-source and genmon-commit tell it whether genmon changed.
# genmon-version (version, commit, date) is logged at startup. .git/HEAD alone (the commit) lets
# genmon show its Code Hash on the About page; git does not treat it as a repository.
RUN echo "App ${BUILD_VERSION}: downloading genmon ${GENMON_REF}" \
    && git clone --depth 1 --branch "${GENMON_REF}" "${GENMON_REPO}" /genmon \
    && mkdir -p /usr/share/genmon-ha \
    && echo "$(sed -n -E 's/^[[:space:]]*GENMON_VERSION[[:space:]]*=[[:space:]]*"([^"]*)".*/\1/p' /genmon/genmonlib/program_defaults.py) ($(git -C /genmon log -1 --format='%h, %cs'))" \
        > /usr/share/genmon-ha/genmon-version \
    && git -C /genmon rev-parse HEAD > /usr/share/genmon-ha/genmon-commit \
    && printf '%s\n%s\n' "${GENMON_REPO}" "${GENMON_REF}" > /usr/share/genmon-ha/genmon-source \
    && rm -rf /genmon/.git /tmp/genmon-refs \
    && mkdir /genmon/.git \
    && cp /usr/share/genmon-ha/genmon-commit /genmon/.git/HEAD

# Installed one by one so a Pi-only package that fails to build on amd64 doesn't break the image
RUN grep -vE '^[[:space:]]*(#|$)' /genmon/requirements.txt | while read -r req; do \
        pip3 install --no-cache-dir --prefer-binary "${req}" \
            || echo "WARNING: could not install ${req}"; \
    done

COPY rootfs /
COPY run.sh /run.sh
# genmonmaint.sh wrapper: "-u" (web UI Update) runs genmon-update, everything else the original
RUN sed -i 's/\r$//' /run.sh /usr/local/sbin/* /usr/local/bin/genmon-* /etc/nginx/nginx.conf \
        /usr/share/genmon-ha/genmonmaint.sh \
    && mv /genmon/genmonmaint.sh /genmon/genmonmaint-orig.sh \
    && cp /usr/share/genmon-ha/genmonmaint.sh /genmon/genmonmaint.sh \
    && chmod a+x /run.sh /usr/local/sbin/* /usr/local/bin/genmon-* /genmon/genmonmaint.sh /genmon/genmonmaint-orig.sh

CMD ["/run.sh"]
