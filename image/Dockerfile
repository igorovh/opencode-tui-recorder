# What a tidy demo extra needs besides OpenCode and the plugin, so its setup downloads less.
# Built from the repository root: docker build -f image/Dockerfile .
FROM node:26-bookworm-slim
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/ms-playwright
RUN apt-get update -qq \
  && apt-get install -y -qq --no-install-recommends ca-certificates curl ffmpeg git jq procps > /dev/null \
  && curl -fsSL -o /usr/local/bin/ttyd https://github.com/tsl0922/ttyd/releases/download/1.7.7/ttyd.x86_64 \
  && echo "8a217c968aba172e0dbf3f34447218dc015bc4d5e59bf51db2f2cd12b7be4f55  /usr/local/bin/ttyd" | sha256sum --check --quiet \
  && chmod +x /usr/local/bin/ttyd \
  && npm install --global --loglevel=error bun > /dev/null \
  && rm -rf /var/lib/apt/lists/* /root/.npm
COPY image/install-opencode /usr/local/bin/install-opencode
COPY package.json bun.lock /tmp/recorder/
# The lockfile's Playwright picks the Chromium build. Plugins on another version download theirs in setup.
RUN chmod +x /usr/local/bin/install-opencode \
  && cd /tmp/recorder && bun install --frozen-lockfile --production --ignore-scripts > /dev/null \
  && bunx playwright install --with-deps --only-shell chromium > /dev/null \
  && rm -rf /tmp/recorder /root/.bun /var/lib/apt/lists/*
