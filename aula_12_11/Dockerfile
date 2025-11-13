FROM php:8.2-fpm

# Instalar dependências do sistema e extensões do PHP
RUN apt-get update -o Acquire::CompressionTypes::Order::=gz && apt-get install -y \
    git curl zip unzip libpng-dev libonig-dev libxml2-dev libzip-dev \
    && docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd


# Instalar Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www

# Copia o projeto Laravel
COPY ./src /var/www

# Instalar dependências do Laravel
RUN composer install

# Permissões
RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache

EXPOSE 9000
CMD ["php-fpm"]
