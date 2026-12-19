FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

ARG VITE_API_URL=/api
ENV VITE_API_URL=${VITE_API_URL}

RUN npm run build

FROM nginx/nginx-unprivileged:1.30.9-alpine3.24-slim

# Temporarily become root to install Alpine security updates
USER root

RUN apk update && apk upgrade --no-cache

# Copy application files with non-root ownership
COPY --from=build --chown=101:101 /app/dist/ /usr/share/nginx/html/
COPY --chown=101:101 default.conf.template /etc/nginx/templates/default.conf.template

# Run Nginx without root privileges
USER 101

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 CMD wget -q -O /dev/null http://127.0.0.1:8080/ || exit 1
