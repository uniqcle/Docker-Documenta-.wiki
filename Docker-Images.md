
## How to use Docker Image
```php
docker images                       # Просматривает все images 
docker image ls                     # аналогично предыдущему
docker run hello-world              # Скачивает и запускает image
docker search tomcat                # Поиск дистрибутива tomcat
docker pull tomcat                  # Скачивает дистр. tomcat (просто скачивает)
docker rmi [image name]             # Удаление image
docker tag uniqcle:v1 uniqcle:v2    # Создание копии image
docker container inspect 9065d883c2ee # Информаця по контейнера
docker container inspect 9065d883c2ee | grep IPAddress # Только IP
```



## Creating Images via Commits ##
```php
apt-get update
apt-get -y install vim                     # Устанавливаем необходимые пакеты
docker commit [container name] uniqcle:v3  # Создание image из поправленного контейнера
docker commit -m="new message" --author="uniqcle" [container name] uniqcle:v3 # [container name] или id который поправили
```
еще пример
```php
# Создаем контейнер 
docker run -it --name myapp --hostname myapp ubuntu bash  # Создаем контейнер с hostname
apt-get update # Заходим в контейнер и обновляем пакеты
apt-get install cowsay # Ставим приложение
ln -s /usr/games/cowsay /usr/bin/cowsay # Устанавливаем симв. ссылку, чтобы не писать полный путь к приложению
cowsay "test"          # Запускаем приложение

# Создаем образ из контейнера (не важно работает контейнер или остановлен)
docker commit myapp uniqcle/myapp # Создаем образ с именем контейнера, кот. указывали при создании, а далее [имя пользователя]/[назв.прилож.на dockerhub] 
docker images # Просмотре всех образов
docker uniqcle/myapp cowsay "hi"  # Запускаем наш образ

#Запушим в DockerHub
docker login              # Заходим в докер
docker push uniqcle/myapp # пушим в репозиторий 
```

## Creating Images via Dockerfile ##
Создаем в любой папке ```touch Dockerfile```-> ```nano Dockerfile```

```php
#---------------------------------------------------------------------------
# Dockefile to build Docker Image of Apache WebServer running on Ubuntu
#---------------------------------------------------------------------------
// Скачиваем image
FROM ubuntu:16.04
MAINTAINER Andrey "uniqcle@yandex.ru"
// Устанавливаем apache
RUN apt-get -y update
RUN apt-get -y install apache2
// Делаем приложение
RUN echo 'Hello World from Docker!' > /var/www/html/index.html

// Запускам в фоновом режиме apache
CMD ["/usr/sbin/apache2ctl", "-D","FOREGROUND"]
// Открываем 80 порт
EXPOSE 80
```
``` docker build -t="uniqcle:v1" . ```

``` docker run -d -p 7777:80 uniqcle:v1 ```

еще пример
```php
FROM ubuntu

RUN apt-get update && apt-get install -y cowsay && ln -s /usr/games/cowsay /usr/bin/cowsay

ENTRYPOINT ["cowsay"]
```

Создаем образ
```docker build -t uniqcle/myapp .```

После запускаем без указания команды 
```docker run uniqcle/myapp "test"```