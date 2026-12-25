---
title: "Личный GitLab через Docker"
lang: ru-RU
translation_key: gitlab-docker-compose
---

## Что лежит в docker-compose.yml

Вот мой файл после обновления до GitLab Community Edition 19.7.0. В нём один сервис и три именованных тома.

```yaml
services:
  web:
    image: 'gitlab/gitlab-ce:19.7.0-ce.0'
    container_name: gitlab
    restart: always
    ports:
      - '80:80'
      - '443:443'
      - '22:22'
    volumes:
      - 'gitlab_config:/etc/gitlab'
      - 'gitlab_logs:/var/log/gitlab'
      - 'gitlab_data:/var/opt/gitlab'
    shm_size: '2gb'

volumes:
  gitlab_config: {}
  gitlab_logs: {}
  gitlab_data: {}
```

| Строка | Что она делает |
| --- | --- |
| `services` → `web` | Объявляет сервис с именем `web`. Именно это имя принимают команды вроде `docker compose logs web`. |
| `image: 'gitlab/gitlab-ce:19.7.0-ce.0'` | Выбирает официальный образ Community Edition и фиксирует точный тег. При следующем запуске понятно, какую версию запросит Compose. |
| `container_name: gitlab` | Даёт контейнеру имя `gitlab`. К нему можно обратиться как `docker logs gitlab`. |
| `restart: always` | Docker снова запускает этот контейнер после сбоя или перезапуска Docker. При ручной остановке контейнер остаётся выключенным до явного запуска или перезапуска Docker. |
| `ports` | В каждой паре слева указан порт компьютера, справа — порт контейнера. `80:80` публикует HTTP, `443:443` — порт для HTTPS, `22:22` — SSH для Git. Для HTTPS ещё нужно настроить TLS в GitLab. Без IP-адреса порты по умолчанию публикуются на всех интерфейсах хоста. |
| `shm_size: '2gb'` | Задаёт лимит в 2 ГБ для общей памяти контейнера в `/dev/shm`. Общий объём оперативной памяти контейнера задаётся отдельно. |

Два блока `volumes` выполняют разные задачи. Внутри `web` каждая строка подключает том к каталогу контейнера. Верхнеуровневый блок в конце файла объявляет эти тома, а `{}` оставляет настройки по умолчанию. [Справочник Docker Compose](https://docs.docker.com/reference/compose-file/volumes/)

| Том | Куда подключён | Что хранит GitLab |
| --- | --- | --- |
| `gitlab_config` | `/etc/gitlab` | Настройки и секреты экземпляра. Они нужны и при восстановлении из резервной копии. |
| `gitlab_logs` | `/var/log/gitlab` | Журналы служб GitLab. |
| `gitlab_data` | `/var/opt/gitlab` | Данные приложения, включая базу PostgreSQL и Git-репозитории в моей установке. |

## Как запустить и проверить GitLab

Я выполняю команды в каталоге с `docker-compose.yml`.

| Команда | Зачем я её запускаю |
| --- | --- |
| `docker compose ps` | Показывает состояние контейнера и опубликованные порты. Стоит проверить, что у вас нету контейнера с таким же именем, которое вы указали в docker-compose.yml |
| `docker compose up -d` | Создаёт и запускает сервис в фоне, автоматически подгружая соотв. image и создавая контейнер. |

### Первый вход и смена пароля

После `docker compose up -d` откройте `http://localhost/users/sign_in` на компьютере, где запущен Docker. В моём файле порт `80:80`, поэтому номер порта в адресе можно опустить. При первом запуске GitLab может понадобиться несколько минут, прежде чем появится форма входа.

Для первого входа используйте логин `root`. Начальный пароль GitLab записывает в файл `/etc/gitlab/initial_root_password` внутри контейнера. Выполните в каталоге с `docker-compose.yml` команду ниже и скопируйте значение после `Password:`.

```powershell
docker compose exec -T web grep 'Password:' /etc/gitlab/initial_root_password
```

Сразу после входа смените пароль в настройках.
