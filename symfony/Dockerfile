FROM dunglas/frankenphp:1.10-php8.5

RUN install-php-extensions intl opcache pdo_pgsql

RUN mkdir -p /etc/php/conf.d \
    && echo "max_execution_time = 300" > /etc/php/conf.d/99-max-time.ini

WORKDIR /app