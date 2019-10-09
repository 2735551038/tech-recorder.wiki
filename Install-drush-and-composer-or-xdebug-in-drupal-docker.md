```
ARG DRUPAL_TAG
FROM drupal:${DRUPAL_TAG}
RUN apt-get update && apt-get install git vim unzip -y \
    && docker-php-ext-install sockets && docker-php-ext-enable sockets

# RUN pecl install xdebug \
#     && docker-php-ext-enable xdebug
# RUN echo 'xdebug.remote_enable=1' >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
#     echo 'xdebug.remote_autostart=1' >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
#     echo 'xdebug.remote_host=127.0.0.1' >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
#     echo 'xdebug.remote_port=9000' >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini; \
#     echo 'xdebug.remote_connect_back = 0' >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini;

RUN curl -O https://getcomposer.org/composer.phar \
    && mv composer.phar /usr/local/bin/composer \
    && chmod +x /usr/local/bin/composer \
    && composer config -g repo.packagist composer https://mirrors.aliyun.com/composer/ \
    && curl https://drupalconsole.com/installer -L -o drupal.phar \
    && mv drupal.phar /usr/local/bin/drupal \
    && chmod +x /usr/local/bin/drupal \
    && curl -OL https://github.com/drush-ops/drush-launcher/releases/download/0.6.0/drush.phar \
    && chmod +x drush.phar \
    && mv drush.phar /usr/local/bin/drush 
WORKDIR /var/www/html
RUN composer require drush/drush
```