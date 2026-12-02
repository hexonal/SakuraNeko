ARG PHP_IMAGE=php:8.4.28-fpm-trixie
ARG CADDY_IMAGE=caddy:2.11.9
ARG COMPOSER_IMAGE=composer:2.11.3
ARG PECL_IGBINARY_VERSION=3.2.16
ARG PECL_REDIS_VERSION=6.3.0

FROM ${CADDY_IMAGE} AS caddy-bin
FROM ${COMPOSER_IMAGE} AS composer-bin

FROM ${PHP_IMAGE} AS ext-builder
ARG PECL_IGBINARY_VERSION
ARG PECL_REDIS_VERSION

RUN apt-get update && apt-get install -y --no-install-recommends \
    libfreetype6-dev libgmp-dev libicu-dev libjpeg62-turbo-dev libpng-dev libzip-dev libzstd-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j"$(nproc)" \
        bcmath gd gettext gmp intl mysqli pcntl pdo_mysql sockets sysvsem zip opcache \
    && pecl install "igbinary-${PECL_IGBINARY_VERSION}" \
    && pecl install -D 'enable-redis-igbinary="yes" enable-redis-zstd="yes"' "redis-${PECL_REDIS_VERSION}" </dev/null \
    && docker-php-ext-enable igbinary redis \
    && rm -rf /var/lib/apt/lists/* /tmp/pear

FROM ${PHP_IMAGE} AS runtime-base

RUN apt-get update && apt-get install -y --no-install-recommends \
    bash ca-certificates cron curl libfcgi-bin procps redis-tools supervisor \
    libfreetype6 libgmp10 libicu76 libjpeg62-turbo libpng16-16t64 libzip5 libzstd1 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=ext-builder /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=ext-builder /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=caddy-bin /usr/bin/caddy /usr/bin/caddy

COPY php-fpm.conf /usr/local/etc/php-fpm.conf
COPY php.ini /usr/local/etc/php/conf.d/zz-lotusboard.ini
COPY supervisord.conf /etc/supervisor/lotusboard.conf
COPY entrypoint.sh /usr/local/bin/lotusboard-entrypoint
RUN chmod +x /usr/local/bin/lotusboard-entrypoint \
    && mkdir -p /www /wwwlogs /run/caddy /run/php /run/supervisor /etc/crontabs

ENV RUN_WORKERS=true RUN_SCHEDULER=true TZ=Asia/Shanghai
WORKDIR /www
EXPOSE 80
STOPSIGNAL SIGTERM
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD SCRIPT_NAME=/fpm-ping SCRIPT_FILENAME=/fpm-ping REQUEST_METHOD=GET cgi-fcgi -bind -connect /run/php/php-cgi.sock | grep -q pong
ENTRYPOINT ["/usr/local/bin/lotusboard-entrypoint"]
CMD ["supervisord", "-c", "/etc/supervisor/lotusboard.conf"]

# Optional build-only target (`docker build --target build`) for hermetic
# `composer install --no-dev --no-scripts` without shipping git/composer/unzip
# inside the default production runtime image.
FROM runtime-base AS build
RUN apt-get update && apt-get install -y --no-install-recommends git unzip \
    && rm -rf /var/lib/apt/lists/*
COPY --from=composer-bin /usr/bin/composer /usr/local/bin/composer

FROM runtime-base AS runtime
