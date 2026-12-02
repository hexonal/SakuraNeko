# Lotusboard PHP 8.4 runtime

The production panel uses PHP **8.4.28** on the official `php:8.4.28-fpm-trixie`
(Debian 13 Trixie) image with official **Caddy 2.11.9** binary, pinned PECL
extensions (`igbinary 3.2.16`, `redis 6.3.0` compiled with `--enable-redis-igbinary`
and `--enable-redis-zstd`), external database, and external Redis. Laravel remains
on 8.83.29; this runtime upgrade does not restore Laravel 8 security support or
replace the separate framework upgrade roadmap.

## Multi-stage builds

Build the lean production runtime image (excludes `*-dev` headers, `git`,
`unzip`, and `composer`):

```sh
docker build -t ix-lotusboard:php84-trixie-20261202 .
```

Build the companion dependency-builder image (`--target build`, includes
`composer:2.11.3`, `git`, and `unzip`) for hermetic `composer install --no-dev --no-scripts`:

```sh
docker build --target build -t ix-lotusboard:php84-trixie-build-20261202 .
```

Pinning by immutable digest is supported via build arguments:

```sh
docker build \
  --build-arg PHP_IMAGE=php:8.4.28-fpm-trixie@sha256:<digest> \
  --build-arg CADDY_IMAGE=caddy:2.11.9@sha256:<digest> \
  --build-arg COMPOSER_IMAGE=composer:2.11.3@sha256:<digest> \
  -t ix-lotusboard:php84-trixie-20261202 .
```

## Runtime behavior & key optimizations

- **Caddy 2.11.9 binary**: Copied from official `caddy:2.11.9` instead of Debian
  Bookworm's legacy `caddy 2.6.2`, resolving CVE-2026-27585/27587/27588/52845/52846/77281
  and enabling modern HTTP/3 / TLS 1.3 / h2c capabilities.
- **phpredis with `igbinary` + `zstd`**: `pecl install` builds `redis-6.3.0`
  with `enable-redis-igbinary="yes"` and `enable-redis-zstd="yes"` (linking
  runtime `libzstd1`), unlocking compact binary serialization and Zstandard
  compression when `REDIS_SERIALIZER=igbinary` and `REDIS_COMPRESSION=zstd` are
  enabled in `lotusboard`.
- **Standalone gateway image**: The production blue/green fixed gateway
  (`v2board-new`) should run official `caddy:2.11.9-alpine` (pinning digest via
  `LOTUSBOARD_GATEWAY_IMAGE`) rather than reusing this PHP application image.
- **`STOPSIGNAL SIGTERM`**: Overrides upstream PHP FPM's default `SIGQUIT` so
  scheduler and supervisor containers drain cleanly without relying solely on
  external overrides. All-in-one `supervisord.conf` stops Caddy (`priority=20`)
  before PHP-FPM (`priority=10`, `stopsignal=QUIT`).
- **OPcache, Tracing JIT, realpath cache & FPM pool**:
  - `date.timezone = Asia/Shanghai`, `realpath_cache_size = 8192K`,
    `realpath_cache_ttl = 600`.
  - `opcache.interned_strings_buffer = 16`, `opcache.max_accelerated_files = 20000`,
    `opcache.jit = tracing`, `opcache.jit_buffer_size = 64M`.
  - PHP-FPM listens on `/run/php/php-cgi.sock` (`listen.backlog = 2048`,
    `rlimit_files = 65535`, `pm.max_children = ${FPM_MAX_CHILDREN:-32}`,
    `pm.max_requests = 1000`, `slowlog = /proc/self/fd/2`).
- **Configurable FPM identity**: `php-fpm.conf` defaults `FPM_USER`/`FPM_GROUP`
  to `root` for backward compatibility with existing host mounts, and supports
  switching to `www-data` after host directories are `chown`ed.
- **CI publishing**: `.github/workflows/ghcr.yml` builds `./php84` (`target: runtime`)
  with modern GitHub Actions (`@v4`/`@v6`) and publishes immutable SHA/date tags
  to `ghcr.io/hexonal/sakuraneko`.

For blue/green deployment, verification, and rollback procedures, see the parent
repository's [`docs/smooth-deployment.md`](https://github.com/hexonal/lotusboard-docker/blob/main/docs/smooth-deployment.md).

## Legacy all-in-one & PHP 7.4 rollback

The legacy all-in-one entrypoint and `rollback-php74.sh` remain preserved for
historical recovery only. `rollback-php74.sh` refuses to operate directly on the
blue/green gateway; use the parent repository's `bluegreen/manage.py promote <slot>`
for ordinary application rollbacks.
