Altough this procedure is not fully recommended (as the image is statically build and you won't get automatic updates as described in the other installation methods), it is technically possible to create and instantiate a Docker Container with Cloudlog.

These steps are written for a Linux machine but can be easily ported to any system.

Setup using Portainer is also possible and highly recommended (easier maintenance)

# Prerequirements
## Docker engine
Please refer to the official [Docker documentation](https://docs.docker.com/engine/install/)
## Docker compose
This plugin is usually included in Docker installations, if you need to set it up manually please refer to the [Docker documentation](https://docs.docker.com/compose/install/)
## MySQL
- A MySQL server must be reachable by the Cloudlog container instance, this can be a container too, based on the [Linux setup requirements](https://github.com/magicbug/Cloudlog/wiki/Installation) a quick and easy solution is using the `mysql:5.7` image from [Docker hub](https://hub.docker.com/layers/library/mysql/5.7/images/sha256-c4c526804552f6b4e8e124e182f5df4b09bf4bc88cba8a94adbd0a2ccb81dce6?context=explore)
- If you already have a MySQL server in your local network please skip the following chapter
### MySQL and PhpMyAdmin stack
If you don't have any MySQL server available on the network, a custom stack can be built containing both MySQL and PhpMyAdmin
1. Create a `mysql` folder with `mkdir mysql`
2. Move to that folder with `cd mysql` and create a `docker-compose.yml` file using your preferred editor such as `nano docker-compose.yml`
3. Paste the following code
```yaml
version: '3'
 
services:
  db:
    image: mysql:5.7
    container_name: cloudlog-mysql
    environment:
      MYSQL_ROOT_PASSWORD: my_secret_password
      MYSQL_USER: db_user
      MYSQL_PASSWORD: db_user_pass
      MYSQL_DATABASE: app_db
    ports:
      - "3306:3306"
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: cloudlog-phpmyadmin
    links:
      - db
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
      PMA_ARBITRARY: 1
      PMA_USER: db_user
      PMA_PASSWORD: db_user_pass
    restart: unless-stopped
    ports:
      - 8083:80
volumes:
  dbdata:
```
4. Configure:
    - `MYSQL_USER` and `PMA_USER` with a custom username
    - `MYSQL_PASSWORD` and `PMA_PASSWORD` with a strong password
    - `MYSQL_DATABASE` with any name
5. Please make a note of the parameters you just configured, you will need this value when configuring Cloudlog installation
6. Save the file (if you used _nano_ as editor please type `CTRL+O` followed by `CTRL+X`)
7. Execute the stack with `sudo docker-compose up --build -d cloudlog-tools`
8. Wait for a confirmation message, if everything was fine you should be able to access `http://address:8083` and access the PhpMyAdmin interface

# Execute Cloudlog
## Build the Cloudlog image
1. Create a new `cloudlog` folder with `mkdir cloudlog` and move to that folder with `cd cloudlog`
2. Create a `Dockerfile` with `nano Dockerfile`
3. Paste the following code:
```Dockerfile
FROM php:7.4-apache
RUN touch /usr/local/etc/php/conf.d/uploads.ini \
&& echo “file_uploads = On” >> /usr/local/etc/php/conf.d/uploads.ini \
&& echo “memory_limit = 64M” >> /usr/local/etc/php/conf.d/uploads.ini \
&& echo “upload_max_filesize = 64M” >> /usr/local/etc/php/conf.d/uploads.ini \
&& echo “post_max_size = 64M” >> /usr/local/etc/php/conf.d/uploads.ini \
&& echo “max_execution_time = 60” >> /usr/local/etc/php/conf.d/uploads.ini
RUN apt-get update \
&& apt-get install -y git curl libxml2-dev libonig-dev
RUN docker-php-ext-install mysqli
#RUN docker-php-ext-install curl
RUN docker-php-ext-install mbstring
RUN docker-php-ext-install xml
#RUN docker-php-ext-install openssl
WORKDIR /var/www/html
RUN git clone https://github.com/magicbug/Cloudlog.git
RUN mv ./Cloudlog/* ./ \
&& rm -rf ./Cloudlog
RUN chown -R root:www-data ./application/config/ \
&& chown -R root:www-data ./application/logs/ \
&& chown -R root:www-data ./assets/qslcard/ \
&& chown -R root:www-data ./backup/ \
&& chown -R root:www-data ./updates/ \
&& chown -R root:www-data ./uploads/ \
&& chown -R root:www-data ./images/eqsl_card_images/ \
&& chown -R root:www-data ./assets/json/ \
&& chmod -R g+rw ./application/config/ \
&& chmod -R g+rw ./application/logs/ \
&& chmod -R g+rw ./assets/qslcard/ \
&& chmod -R g+rw ./backup/ \
&& chmod -R g+rw ./updates/ \
&& chmod -R g+rw ./uploads/ \
&& chmod -R g+rw ./images/eqsl_card_images/ \
&& chmod -R g+rw ./assets/json/
```
4. Save the file with `CTRL+O` and `CTRL+X`
5. Build the image with `sudo docker build -t cloudlog:latest .`
6. Wait for a confirmation message

## Launch the Cloudlog container
1. Create a `docker-compose.yml` with `nano docker-compose.yml`
2. Paste the following code:
```yaml
version: ‘3.4’

services:
  cloudlog:
    image: cloudlog
    container_name: cloudlog
    volumes:
      - cloudlog-config:/var/www/html/application/config
      - cloudlog-backup:/var/www/html/application/backup
      - cloudlog-uploads:/var/www/html/application/uploads
    ports:
      - 8086:80
    restart: unless-stopped

volumes:
  cloudlog-config:
  cloudlog-backup:
  cloudlog-uploads:
```
3. Save changes with `CTRL+O` and `CTRL+X`
4. Execute the stack with `sudo docker-compose up --build -d cloudlog`
5. Wait for confirmation and then access the interface at `http://address:8086` to complete the setup

## Download script files
- The scripts described in this page can be downloaded at [iu2frl/CloudlogDocker](https://github.com/iu2frl/CloudlogDocker)
- Full procedure using Portainer (highly recommended) is also described here [IU2FRL/CloudlogDocker](https://www.iu2frl.it/cloudlog-su-docker-container/)

## Prebuilt image
A prebuilt image has been published on Docker Hub at [iu2frl/cloudlog](https://hub.docker.com/repository/docker/iu2frl/cloudlog/general) to be pulled and executed on both `arm64` and `amd64` platforms

# Updating the image
To pull new changes you will need to stop the existing instance, rebuild the Cloudlog image and then execute it again.