### Установка через скрипт 

> ```https://docs.docker.com/engine/install/debian/```

```
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Добавляем пользователя uniqcle в гр. docker
useradd -m -s /bin/bash uniqcle  
usermod -aG docker uniqcle
id uniqcle              # просмотр групп
su - uniqcle            # смена пользователя
```

```php
docker version         # Проверяет работоспособность dockr
systemctl status docker
docker help            # Показывает все команды
docker run --help      # Конкретная справка по команде
```

<details>
<summary> install Docker on Ubuntu 18.04 </summary> 

```
sudo apt-get update
sudo apt-get install apt-transport-https
# Скачиваем и устанавливаем ключ
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -  
# Говорит, что хотим скачивать только стабильные версии
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update              # Обновление list repository
sudo apt-get install docker-ce   # Устанавливаем docker
sudo systemctl status docker     # Проверка, что docker engine "бежит"
docker -v
# Чтоб каждый раз не писать sudo перед docker. Затем нужно перегрузить сервер или перезойти
sudo usermod -aG docker $USER    // вместо $USER добавляется текущий пользователь
sudo service docker restart      // Перезапускаем сервис докер
```

[Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

</details>