ARG PHP_VERSION=8.3
FROM php:${PHP_VERSION}-fpm
ARG PHP_VERSION

# ---- System deps ----
RUN apt-get update && apt-get install -y --no-install-recommends \
    git unzip zip curl vim cron default-mysql-client \
    libfreetype6-dev libjpeg62-turbo-dev libpng-dev libwebp-dev \
    libicu-dev libxml2-dev libxslt1-dev libzip-dev libonig-dev \
    libssl-dev \
    && rm -rf /var/lib/apt/lists/*

# ---- PHP extensions cần cho Magento 2 ----
RUN docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install -j$(nproc) \
        bcmath ftp gd intl mysqli pdo_mysql soap sockets xsl zip opcache

# ---- Xdebug (7.4 cần bản 3.1.6, PHP 8.x dùng bản mới nhất) ----
RUN if [ "${PHP_VERSION}" = "7.4" ]; then \
        pecl install xdebug-3.1.6; \
    else \
        pecl install xdebug; \
    fi \
    && docker-php-ext-enable xdebug

# ---- Composer 2 ----
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# ---- n98-magerun2 (tiện debug) ----
RUN curl -sSL https://files.magerun.net/n98-magerun2.phar -o /usr/local/bin/magerun2 \
    && chmod +x /usr/local/bin/magerun2 || true

WORKDIR /var/www/html

# Cho phép www-data dùng git trong mounted volume
RUN git config --global --add safe.directory '*' \
    && su www-data -s /bin/sh -c "git config --global --add safe.directory '*'" || true

# Composer cache dir cho www-data (mặc định /var/www thuộc root, không ghi được)
RUN mkdir -p /var/www/.cache /var/www/.composer \
    && chown -R www-data:www-data /var/www/.cache /var/www/.composer

USER www-data
