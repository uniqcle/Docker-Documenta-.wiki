### Volumes 

```-v``` Опция монтирования директории хоста

```
docker volume ls
docker volume create infos   # создаем volume
docker volume rm <volume>
```

> ```host volumes```

```
docker run -v /opt/mysql_data:/var/lib/mysql mysql 
docker run -v /opt/app_conf:/etc/app/configs app
# Монтируем в данном случае всю директорию, в кот. работаем. 
#До :  директория, которую монтируем, после : точка монтирования внутри контейнера
docker run -it --rm -v $(pwd):/home   ubuntu
# Первый аргумент – откуда происходит монтирование, второй – куда.  
docker run -it --rm -v /home:/home ubuntu:14.04 
```

> ```anonymous volumes```

```
docker run -v /var/lib/mysql mysql # на хосте /var/lib/docker/volumes/HASH/_data
docker run -v /etc/app/configs app # на хосте /var/lib/docker/volumes/HASH/_data
```

> ```named volumes```

``` 
docker run -v mysql_data:/var/lib/mysql mysql # на хосте /var/lib/docker/volumes/mysql_data/_data
docker run -v app_conf:/etc/app/configs app # на хосте /var/lib/docker/volumes/app_conf/_data

#nginx 
docker run --name web -p 80:80 -d -v c:\docker\:/usr/share/nginx/html nginx
```

<details>
<summary> пример с неск.volumes </summary> 

```
# ставим nextcloud 
docker run -d \
-v nextcloud:/var/www/html \
-v apps:/var/www/html/custom_apps \
-v config:/var/www/html/config \
-v data:/var/www/html/data \
nextcloud

# смотрим nextcloud  apps  config data
/var/lib/docker/volumes/
```

</details> 
 
 
<details>
<summary> подключение из др. контейнеров </summary>

```
# Сначала создаем Data Volume Container, с данными которыми мы работаем, в отличие от run он не стартует
docker create -v /srv --name store ubuntu 
# Запускаем новый контейнер и получаем доступ к томам, хранящимся в контейнере store, используя ключ --volumes-from
docker run -it --rm --volumes-from store ubuntu  
# Работаем с этим томом. 
echo 'testing' > /srv/message
# Запускать новый контейнер и заходить на этот том, там данные сохраняются
```
Docker никогда не удаляет data volumes, даже если контейнеры, которые их создали, удалены.
```php
docker volume ls -qf dangling=true                     # Для того чтобы посмотреть список осиротевших томов 
docker volume rm $(docker volume ls -qf dangling=true) # Для удаления таких томов 
```

</details>