ARG PLAYWRIGHT_VERSION=1.62.1
FROM mcr.microsoft.com/playwright:v${PLAYWRIGHT_VERSION}-noble

ARG PLAYWRIGHT_VERSION

ENV PW_HOST=0.0.0.0 \
    PW_PORT=3000 \
    PW_PATH=/ \
    PW_HEADLESS=true \
    PW_BROWSER_TYPE=firefox \
    PW_BROWSER_NAME=Firefox \
    DISPLAY=:99 \
    DISPLAY_NUM=99
USER root
COPY shared/install-vnc-deps.sh /tmp/install-vnc-deps.sh
RUN bash /tmp/install-vnc-deps.sh \
        dumb-init \
        fluxbox \
        wmctrl \
        x11-utils \
        x11vnc \
        xvfb \
    && npm install --prefix /opt/playwright --no-audit --no-fund --omit=dev "playwright-core@${PLAYWRIGHT_VERSION}" \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /opt/playwright /tmp/.X11-unix \
    && chmod 1777 /tmp/.X11-unix

COPY shared/common.sh shared/entrypoint.sh shared/server.cjs shared/screen-resolution.cjs shared/headed-window.cjs shared/fluxbox.apps shared/launch-headed-browser.js /opt/playwright/
RUN chmod +x /opt/playwright/entrypoint.sh

USER pwuser
WORKDIR /home/pwuser

EXPOSE 3000
# VNC 5900 is published by Selenoid via browsers.json, not EXPOSE (docker:S6473).

HEALTHCHECK --interval=5s --timeout=3s --start-period=30s --retries=6 \
    CMD node -e "require('http').get('http://127.0.0.1:3000/',r=>process.exit(r.statusCode===200?0:1)).on('error',()=>process.exit(1))"

LABEL org.opencontainers.image.title="qaguru/playwright-firefox" \
      org.opencontainers.image.source="https://github.com/qa-guru/browser-image" \
      io.qaguru.browser="firefox" \
      io.qaguru.protocol="playwright" \
      io.qaguru.port="3000"

ENTRYPOINT ["dumb-init", "--", "/opt/playwright/entrypoint.sh"]
