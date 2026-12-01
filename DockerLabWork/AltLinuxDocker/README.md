## Alt Linux в Docker

- > ## Для выполнения этого задания используйте WSL или любой другой Linux!

Выполните все этапы работы с проектом по примеру с [Nginx](/DockerLabWork/first_lab/README.md)

- > Никогда в разработке не используйте русские имена файлов и каталогов!
- > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!
- > Перед созданием проекта убедитесь, что порт, который собираетесь использовать не занят другим приложением!
- > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

### 1. Подготовка

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Остановить все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
![Kartinka](./img/DockerStop.png)

Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```
![Kartinka](./img/Prune.png)

> **Prune** — удаляйте ненужные контейнеры, чтобы не засорять ваш Docker!

Или так удалить все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очистить все ненужные (учебные) тома:
```shell
docker volume prune -a
```
Опционально: можно удалить образы и кеш сборок в Docker

Удаление всех образов
```shell
docker image prune -a
```
Очистить кэш всех сборок:
```shell
docker builder prune -a
```
![Kartinka](./img/cahc.png)

- [Подробней про управление Docker в шпаргалке](/docker.md)

***

Загрузить готовый образ Alt
```shell
docker pull alt:sisyphus
```
![Kartinka](./img/Alt.png)


Запустить и использовать
```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```

![kartinka](./img/DockerRun.png)

Установить приложение Fastfetch в контейнере
```shell
apt-get update && apt-get install fastfetch
```

![kartinka](./img/AptGet.png)

Запустить Fastfetch
```shell
fastfetch
```
![kartinka](./img/FastFetch.png)

Выйти из контейнера с Alt
```shell
exit
```

![kartinka](./img/Exit.png)

### Полезные ссылки

- [alt Docker Official Image](https://hub.docker.com/_/alt/)
- [Dockerfile](https://github.com/alt-cloud/docker-brew-alt/blob/p10/x86_64/Dockerfile)
- [Docker Alt Linux Image](https://github.com/sibsau/docker-alt/blob/master/README.md)

> Если вы обнаружили ошибку в этом тексте - сообщите пожалуйста автору!