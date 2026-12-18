# Images php for run test

Dockerfiles for create images on php for run test. Images based on php:cli-alpine and contains **xdebug**, **composer**.

# Build base image

## php 7.2.34
This is the [final PHP 7.2 release](https://www.php.net/eol.php). Use it only to test legacy compatibility.

1. Build from root directory
```shell
docker build -f php7234/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-7.2.34-cli-alpine3.12 ./php7234
```
2. So you can run, check
```shell
docker run --rm -it i3bepb/php-for-test:1.2.6-php-7.2.34-cli-alpine3.12 sh
```

## php 7.3.33
This is the [final PHP 7.3 release](https://www.php.net/eol.php). Use it only to test legacy compatibility.

1. Build from root directory
```shell
docker build -f php7333/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-7.3.33-cli-alpine3.15 ./php7333
```
2. So you can run, check
```shell
docker run --rm -it i3bepb/php-for-test:1.2.6-php-7.3.33-cli-alpine3.15 sh
```

## php 7.4.33
This is the [final PHP 7.4 release](https://www.php.net/eol.php). Use it only to test legacy compatibility.

1. Build from root directory
```shell
docker build -f php7433/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-7.4.33-cli-alpine3.16 ./php7433
```
2. So you can run, check
```shell
docker run --rm -it i3bepb/php-for-test:1.2.6-php-7.4.33-cli-alpine3.16 sh
```

## php 8.0.30
This is the [final PHP 8.0 release](https://www.php.net/eol.php). Use it only to test legacy compatibility.

1. Build from root directory
```shell
docker build -f php8030/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.0.30-cli-alpine3.16 ./php8030
```
2. So you can run, check
```shell
docker run --rm -it i3bepb/php-for-test:1.2.6-php-8.0.30-cli-alpine3.16 sh
```

## php 8.1.34
This is the [final PHP 8.1 release](https://www.php.net/eol.php). Use it only to test legacy compatibility.

1. Build from the repository root
```shell
docker build -f php8134/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.1.34-cli-alpine3.21 ./php8134
```
2. Check PHP, Xdebug, and Composer
```shell
docker run --rm i3bepb/php-for-test:1.2.6-php-8.1.34-cli-alpine3.21 sh -ec 'php -v; php --ri xdebug; composer --version'
```

## php 8.2.37
1. Build from the repository root
```shell
docker build -f php8237/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.2.37-cli-alpine3.24 ./php8237
```
2. Check PHP, Xdebug, Composer, and loaded PHP modules
```shell
docker run --rm i3bepb/php-for-test:1.2.6-php-8.2.37-cli-alpine3.24 sh -ec 'php -v; php --ri xdebug; composer --version; php -m'
```

## php 8.3.38
1. Build from the repository root
```shell
docker build -f php8338/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.3.38-cli-alpine3.24 ./php8338
```
2. Check PHP, Xdebug, Composer, and loaded PHP modules
```shell
docker run --rm i3bepb/php-for-test:1.2.6-php-8.3.38-cli-alpine3.24 sh -ec 'php -v; php --ri xdebug; composer --version; php -m'
```

## php 8.4.29
1. Build from the repository root
```shell
docker build -f php8429/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.4.29-cli-alpine3.24 ./php8429
```
2. Check PHP, Xdebug, Composer, and loaded PHP modules
```shell
docker run --rm i3bepb/php-for-test:1.2.6-php-8.4.29-cli-alpine3.24 sh -ec 'php -v; php --ri xdebug; composer --version; php -m'
```

## php 8.5.14
1. Build from root directory
```shell
docker build -f php8514/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.5.14-cli-alpine3.24 ./php8514
```
2. Check the versions and loaded PHP modules
```shell
docker run --rm i3bepb/php-for-test:1.2.6-php-8.5.14-cli-alpine3.24 sh -c 'php -v && php --ri xdebug && composer --version && php -m'
```

## php 8.6.1 test image (experimental)

This image uses PHP 8.6.1 CLI on Alpine 3.24 with Composer and [Xdebug 3.6.0alpha1](https://xdebug.org/announcements/2026-09-08). Xdebug support for PHP 8.6 is prerelease; do not treat this as the stable Xdebug image.

The official PHP 8.6 base does not ship PECL. This Dockerfile builds Xdebug from a checksum-pinned source archive and installs `mbstring` from the bundled PHP source.

From the repository root:

```sh
docker build -f php8601/Dockerfile.base -t i3bepb/php-for-test:1.2.6-php-8.6.1-cli-alpine3.24 ./php8601
docker run --rm i3bepb/php-for-test:1.2.6-php-8.6.1-cli-alpine3.24 sh -ec 'php -v; php --ri xdebug; php --ri mbstring; composer --version; php -m'
```

# How use on local
The file **Dockerfile.dev** can be used to run tests. Build a local image to map local user to user inside the container. For example user (1000:1000). Run from root directory.
```shell
docker build -f Dockerfile.dev -t php74-for-test:1.0.0 --build-arg MYAPP_IMAGE=i3bepb/php-for-test:1.2.6-php-7.4.33-cli-alpine3.16 --build-arg LOCAL_USER_ID_ARG=1000 --build-arg LOCAL_GROUP_ID_ARG=1000 ./php7433
```
Run container in interactive mode for tests
```shell
docker run -it --rm -v $(pwd):/home/www-data/application php74-for-test:1.0.0 sh
```
Inside container run
```shell
php vendor/bin/phpunit
```
or
```shell
php vendor/bin/testbench package:test
```
or
```shell
php vendor/bin/testbench package:test --coverage
```
etc.