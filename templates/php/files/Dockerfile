FROM dunglas/frankenphp:1.14.1-php8.3-alpine@sha256:b5ef57c2de9f02adc6ab1eab10fe1ac7a4c159d0ee6716d434e2f502d2a0f73e AS base
WORKDIR /app
COPY . .

FROM base AS test
RUN php -l public/index.php

# FrankenPHP is a production web server; `php -S` is a development tool.
FROM base AS runtime
ENV SERVER_NAME=:8080 \
    SERVER_ROOT=/app/public \
    CADDY_GLOBAL_OPTIONS="admin off"
# Port 8080 needs no capability. Without the file capability the server also
# starts when the platform drops every capability under no-new-privileges.
RUN setcap -r /usr/local/bin/frankenphp \
 && printf 'expose_php = Off\ndisplay_errors = Off\nlog_errors = On\n' \
      > "$PHP_INI_DIR/conf.d/zz-production.ini" \
 && chown -R www-data:www-data /data/caddy /config/caddy
USER www-data
EXPOSE 8080
# The base image probes the Caddy admin API, which is switched off here.
HEALTHCHECK CMD curl -fsS http://127.0.0.1:8080/health >/dev/null || exit 1
