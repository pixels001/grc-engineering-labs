FROM node:22.24-alpine3.25

RUN apk upgrade --no-cache \
    && npm install --global npm@11.21.3 \
    && npm ls --global cross-spawn --all || true

USER node

CMD ["node", "-e", "console.log('hello from a scanned image')"]