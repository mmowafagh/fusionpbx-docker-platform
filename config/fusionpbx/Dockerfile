FROM debian:12-slim

ARG FUSIONPBX_REPOSITORY=https://github.com/fusionpbx/fusionpbx.git
ARG FUSIONPBX_COMMIT

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=Asia/Tehran

LABEL org.opencontainers.image.title="FusionPBX"
LABEL org.opencontainers.image.source="${FUSIONPBX_REPOSITORY}"
LABEL org.opencontainers.image.revision="${FUSIONPBX_COMMIT}"

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        rsync \
        sqlite3 \
        unzip \
        zip \
        php8.2-fpm \
        php8.2-cli \
        php8.2-common \
        php8.2-pgsql \
        php8.2-sqlite3 \
        php8.2-curl \
        php8.2-xml \
        php8.2-gd \
        php8.2-mbstring \
        php8.2-ldap \
        php8.2-imap \
        php8.2-zip \
        php8.2-intl \
        php8.2-soap \
        php8.2-bcmath \
        php8.2-opcache \
    && rm -rf /var/lib/apt/lists/*

RUN test -n "${FUSIONPBX_COMMIT}" \
    && mkdir -p /var/www/fusionpbx \
    && cd /var/www/fusionpbx \
    && git init \
    && git remote add origin "${FUSIONPBX_REPOSITORY}" \
    && git fetch --depth 1 origin "${FUSIONPBX_COMMIT}" \
    && git checkout --detach FETCH_HEAD \
    && test "$(git rev-parse HEAD)" = "${FUSIONPBX_COMMIT}" \
    && git rev-parse HEAD > /var/www/fusionpbx/FUSIONPBX_COMMIT

RUN install -d -m 0770 -o www-data -g www-data \
        /etc/fusionpbx \
        /run/php \
        /var/log/fusionpbx \
    && chown -R www-data:www-data /var/www/fusionpbx

RUN sed -ri \
        's!^listen = .*!listen = 0.0.0.0:9000!' \
        /etc/php/8.2/fpm/pool.d/www.conf \
    && sed -ri \
        's!^;?clear_env = .*!clear_env = no!' \
        /etc/php/8.2/fpm/pool.d/www.conf \
    && sed -ri \
        's!^;?catch_workers_output = .*!catch_workers_output = yes!' \
        /etc/php/8.2/fpm/pool.d/www.conf

RUN printf '%s\n' \
        'date.timezone = Asia/Tehran' \
        'memory_limit = 256M' \
        'upload_max_filesize = 64M' \
        'post_max_size = 64M' \
        'max_execution_time = 300' \
        'max_input_vars = 5000' \
        'session.cookie_httponly = 1' \
        'session.use_strict_mode = 1' \
        'expose_php = Off' \
        'opcache.enable = 1' \
        'opcache.validate_timestamps = 0' \
        > /etc/php/8.2/fpm/conf.d/99-fusionpbx.ini

RUN sed -ri \
        's!^[[:space:]]*error_log[[:space:]]*=.*!error_log = /proc/self/fd/2!' \
        /etc/php/8.2/fpm/php-fpm.conf

WORKDIR /var/www/fusionpbx

EXPOSE 9000

USER www-data

CMD ["php-fpm8.2", "-F"]
