# Commands

## Docker ps - просмотр контейнеров

`docker ps` - выводит список запущенных контейнеров

`docker ps -a` - выводит список всех существующих контейнеров

## Docker stats - статистика

`docker stats` - отображает в live-режиме статистику по работающим контейнерам

## Docker images - образы

`docker images` - выводит список локальных образов

## Docker network ls -  просмотр сетей

`docker network ls` - выводит список существующих docker-сетей в том числе используемый драйвер

## Docker volume ls - список томов

`docker volume ls` - показать существующие docker-тома

## Docker inspect - подробная информация

* `docker inspect <container_name/id>` - подробная информация о контейнере
* `docker inspect <network_name/id>` - подробная информация о сети
* `docker inspect <image_name/id>` - подробная информация об образе
* `docker inspect <volume_name/id>` - подробная информация о томе


