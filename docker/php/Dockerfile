# Use the official PHP 5.6 FPM image as the base image
FROM php:8.2-fpm

#ENV LC_ALL ru_RU.UTF-8  

# Update package sources to use Debian archive repositories
##RUN sed -i 's|deb.debian.org/debian|archive.debian.org/debian|g' /etc/apt/sources.list && \
 #   sed -i 's|security.debian.org|archive.debian.org|g' /etc/apt/sources.list && \
 #   sed -i '/stretch-updates/d' /etc/apt/sources.list

# Установка системных зависимостей и утилит
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libpng-dev \
    libjpeg-dev \
    libwebp-dev \
    libfreetype6-dev \
    libonig-dev \
    libxml2-dev \
    libzip-dev \
    libicu-dev \
    zlib1g-dev \
    libcurl4-openssl-dev \
    libssl-dev \
    libxslt1-dev \
    libreadline-dev \
    && docker-php-ext-configure gd \
        --with-freetype \
        --with-jpeg \
        --with-webp \
    && docker-php-ext-install -j$(nproc) \
        bcmath \
        curl \
        dom \
        exif \
        fileinfo \
        gd \
        intl \
        mbstring \
        mysqli \
        opcache \
        pdo \
        pdo_mysql \
        simplexml \
        soap \
        sockets \
        xsl \
        zip \
        ftp

RUN pecl install xdebug \
&& docker-php-ext-enable xdebug

# Установка php-redis
RUN pecl install redis \
    && docker-php-ext-enable redis

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Install PHP AMQP extension
RUN apt-get update && apt-get install -y \
    librabbitmq-dev \
    && pecl install amqp \
    && docker-php-ext-enable amqp
# Copy Xdebug configuration file
COPY docker/php/xdebug.ini /usr/local/etc/php/conf.d/xdebug.ini

RUN echo "extension=redis.so" >> /usr/local/etc/php/conf.d/redis.ini

# Set the working directory
WORKDIR /var/www/html

# Expose the default PHP-FPM port
EXPOSE 9000

# Start PHP-FPM
CMD ["php-fpm"]