# ---------- BUILD STAGE ----------
FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---------- PRODUCTION STAGE ----------
FROM nginx:alpine

RUN apk add --no-cache curl

# Copy build output from build stage
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx-simple.conf /etc/nginx/conf.d/default.conf

# Fix permissions
RUN chown -R nginx:nginx /var/cache/nginx \
    /var/log/nginx \
    /etc/nginx/conf.d \
    /usr/share/nginx/html \
    /run

# Use root for proper nginx startup (fix /run/nginx.pid)
USER root

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD curl -f http://localhost || exit 1

CMD ["nginx", "-g", "daemon off;"]

