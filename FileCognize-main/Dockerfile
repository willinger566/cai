FROM node:18-slim

WORKDIR /app

# LibreOffice and Xvfb are required for Excel/PDF export in the server.
RUN apt-get update && apt-get install -y \
    libreoffice \
    xvfb \
    fonts-liberation \
    fonts-dejavu-core \
    fonts-noto-cjk \
    fonts-wqy-zenhei \
    imagemagick \
    curl \
    wget \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ENV LIBREOFFICE_HEADLESS=true
ENV SAL_USE_VCLPLUGIN=gen
ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8
ENV DISPLAY=:99

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

RUN mkdir -p server/uploads server/exports server/templates
RUN libreoffice --headless --invisible --nodefault --nolockcheck --nologo --norestore --version
RUN chmod +x server/server.js

EXPOSE 3001

RUN printf '%s\n' \
    '#!/bin/bash' \
    'Xvfb :99 -screen 0 1024x768x24 -ac +extension GLX +render -noreset &' \
    'sleep 2' \
    'exec node server/server.js' \
    > /app/start.sh && chmod +x /app/start.sh

CMD ["/app/start.sh"]
