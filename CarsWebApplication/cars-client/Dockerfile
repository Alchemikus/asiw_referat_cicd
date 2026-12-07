FROM node:25-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
ARG VITE_API_URL=/api
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

FROM nginx:alpine AS final
# Install latest openssl security patch from Alpine repository
# DL3018 means that alpine (apk) packet doesn't have a fixed version, but it is managed by the security repository
# hadolint ignore=DL3018
RUN apk add --no-cache openssl

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY 10-selfsigned-cert.sh /docker-entrypoint.d/10-selfsigned-cert.sh
RUN sed -i 's/\r$//' /docker-entrypoint.d/10-selfsigned-cert.sh \
    && chmod +x /docker-entrypoint.d/10-selfsigned-cert.sh

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 443
CMD ["nginx", "-g", "daemon off;"]
