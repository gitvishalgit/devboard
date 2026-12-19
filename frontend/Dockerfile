ARG NODE_BUILD_IMAGE=dhi.io/node:26-alpine3.24-dev
ARG NODE_RUNTIME_IMAGE=dhi.io/node:26-alpine3.24

FROM ${NODE_BUILD_IMAGE} AS build

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps

COPY . .

ARG VITE_OTEL_ENABLED=false
ARG VITE_OTEL_ENVIRONMENT=dev
ARG VITE_APP_VERSION=dev

ENV VITE_OTEL_ENABLED=${VITE_OTEL_ENABLED} \
    VITE_OTEL_ENVIRONMENT=${VITE_OTEL_ENVIRONMENT} \
    VITE_APP_VERSION=${VITE_APP_VERSION}

RUN npm run build

FROM ${NODE_RUNTIME_IMAGE} AS runtime

WORKDIR /app

COPY --from=build --chown=65532:65532 /app/dist ./dist
COPY --from=build --chown=65532:65532 /app/node_modules ./node_modules
COPY --chown=65532:65532 vite.preview.config.js ./vite.config.js

USER 65532:65532
EXPOSE 4173

ENTRYPOINT ["node", "--no-warnings"]
CMD ["./node_modules/.bin/vite", "preview", "--host", "0.0.0.0", "--port", "4173"]
