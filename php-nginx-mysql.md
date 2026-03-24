### 1. Создаем файл 

> ```touch docker-compose.yml```

```
version: '3'
services: 
  php:
    image: php:7.4-fpm
    volumes: 
      - './src:/var/www/html'

  nginx:
    image: nginx:latest
    ports:
      - 80:80
    volumes: 
      - './src:/var/www/html'
      - './docker/nginx/conf.d:/etc/nginx/conf.d'

  mysql:
    image: mysql:8
    environment: 
      - MYSQL_ROOT_PASSWORD=root
```

команды 

```
docker-compose -f docker-compose.yml up -d  # запустить
docker-compose down                         # завершить
docker-compose exec php bash                # зайти в конт. php
docker-compose ps                           # проверить
docker-compose logs mysql                   # просмотр ошибок mysql
docker-compose restart nginx                # перезапуск контейнера nginx
```

### 2. Заходим в контейнер nginx и копируем дефолтные настройки в наши настройки. 

```
docker-compose exec nginx bash
```

<details>
<summary> config nginx by default </summary>

Заходим в ```docker-compose exec nginx bash```

> ```/etc/nginx/conf.d/default.conf```

```
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # proxy the PHP scripts to Apache listening on 127.0.0.1:80
    #
    #location ~ \.php$ {
    #    proxy_pass   http://127.0.0.1;
    #}

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    #
    #location ~ \.php$ {
    #    root           html;
    #    fastcgi_pass   127.0.0.1:9000;
    #    fastcgi_index  index.php;
    #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
    #    include        fastcgi_params;
    #}

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    #location ~ /\.ht {
    #    deny  all;
    #}
}
```

</details>

### 3. Создаем php файлы

> ```src/index.php```

```php
<?php
echo 'Hello, world!!!'; 
```

### 4. Правим настройки nginx 

> На хосте создаем папку ```docker/nginx/conf.d/default.conf```

правим настройки 
```
    location / {
        root   /var/www/html;
        index  index.php index.html index.htm;
    }
```
и 
```
    location ~ \.php$ {
        root           /var/www/html;
        fastcgi_pass   php:9000; # обращаемся по aliase контейнера php
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }
```

<details> 
<summary> docker/nginx/conf.d/default.conf </summary> 

```
server {
	# custom config
	
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /var/www/html;
        index  index.php index.html index.htm;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # proxy the PHP scripts to Apache listening on 127.0.0.1:80
    #
    #location ~ \.php$ {
    #    proxy_pass   http://127.0.0.1;
    #}

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    #
 

    location ~ \.php$ {
        root           /var/www/html;
        fastcgi_pass   php:9000; # обращаемся по aliase контейнера php
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
        include        fastcgi_params;
    }

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    #location ~ /\.ht {
    #    deny  all;
    #}
}
```

</details> 

Перезагружаем контейнер nginx

```
docker-compose restart nginx
```