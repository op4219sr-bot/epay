FROM php:8.1-fpm-bullseye

RUN apt-get update && apt-get install -y --no-install-recommends \
        libpng-dev \
        libjpeg-dev \
        libfreetype6-dev \
        libzip-dev \
        libonig-dev \
        libcurl4-openssl-dev \
        libxml2-dev \
        libicu-dev \
        libssl-dev \
        zlib1g-dev \
        unzip \
        git \
        curl \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j"$(nproc)" \
        pdo \
        pdo_mysql \
        mysqli \
        gd \
        zip \
        mbstring \
        bcmath \
        intl \
        opcache \
    && rm -rf /var/lib/apt/lists/*

# PHP 配置：放宽上传 / 调大执行时间，方便后台插件上传
RUN { \
        echo 'memory_limit = 256M'; \
        echo 'upload_max_filesize = 32M'; \
        echo 'post_max_size = 32M'; \
        echo 'max_execution_time = 120'; \
        echo 'date.timezone = Asia/Shanghai'; \
    } > /usr/local/etc/php/conf.d/epay.ini

WORKDIR /var/www/html

EXPOSE 9000
CMD ["php-fpm"]
