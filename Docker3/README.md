# Домашнее задание к занятию 5. «Практическое применение Docker»

---

## Задача 0. Проверка наличия docker-compose и docker compose

1. Убедился, что старый бинарный `docker-compose` в системе **не установлен**

2. Убедился, что плагин **docker compose** установлен и его версия не ниже v2.24.X

![Скриншот вывода команд](screenshots/1.PNG)

---

## Задача 1. Fork репозитория и Dockerfile.python

1. Создан fork репозитория shvirtd-example-python в свой GitHub-аккаунт:
https://github.com/andoralis-byte/shvirtd-example-python

2. В fork добавлены следующие файлы с соответствующим наполнением: Dockerfile.python, .dockerignore и .gitignore

3. Проверка сборки:

```bash
docker build -t shvirtd-python:latest -f Dockerfile.python .
docker images | grep shvirtd-python
```

![Скриншот: успешная сборка образа](screenshots/11.PNG)

---

## Задача 3. compose.yaml и запуск проекта

1. В корне fork-репозитория создан файл `compose.yaml`, который через директиву `include` подключает штатный `proxy.yaml` и описывает сервисы `web` и `db`

2. Запуск и проверка:

```bash
docker compose up -d
curl -L http://127.0.0.1:8090
```

Ответ приложения:

```text
"TIME: 2026-12-20 07:14:34, IP: 127.0.0.1"
```

3. Проверка записи в БД:

```bash
docker exec -ti mysql-db mysql -uroot -p
```

![Скриншот: SQL-запрос SELECT * from requests](screenshots/2.PNG)

## Задача 4. Деплой на ВМ в Yandex Cloud

1. Для задания использовалась ранее-созданная ВМ по типовой конфигурации "Эконом" к который было проведено подключение по SSH

2. Успешно установлен Docker

3. Создан bash-скрипт `/opt/deploy.sh`, который клонирует fork-репозиторий в `/opt`, создаёт `.env` и запускает проект

4. Проверка сервиса через https://check-host.net/check-http по адресу
`http://153.51.175.106:8090/` — трафик проходит по цепочке
Пользователь → Internet → Nginx → HAProxy → FastAPI (запись в БД) → HAProxy → Nginx → Internet → Пользователь.

![Скриншот: результаты check-host](screenshots/3.PNG)

5. Повторный SQL-запрос на ВМ — в таблице `requests` появились записи с внешними IP-адресами

![Скриншот: записи в таблице requests на ВМ](screenshots/4.PNG)

## Задача 6. Извлечение бинарника terraform из Docker-образа

1. Скачивание образа

![Скриншот: скачивание образа](screenshots/5.PNG)

2. Установка dive

![Скриншот: скачивание образа](screenshots/6.PNG)

3. Изучение слоёв образа через dive

![Изучение слоёв образа через dive](screenshots/7.PNG)

4. Сохранение образа и извлечение бинарника - **на этом этапе в большей степени использовался ИИ**

```bash
docker save hashicorp/terraform:latest -o /tmp/terraform-image.tar
mkdir /tmp/tf-extract && cd /tmp/tf-extract
tar -xf ../terraform-image.tar
```

Архив сохранён в OCI-формате (слои лежат в `blobs/sha256/`). Поиск слоя с бинарником:

```bash
for f in blobs/sha256/*; do
  if tar -tf "$f" 2>/dev/null | grep -q "bin/terraform"; then
    echo "Слой с бинарником: $f"
  fi
done
```

Извлечение файла из слоя в stdout:

```bash
tar -xf blobs/sha256/801d7887f4bfbcf7626ec0e99b9630ed53863ebf77ebfb40cbddeb3ebd54bbf \
    bin/terraform -O > /tmp/terraform
chmod +x /tmp/terraform
/tmp/terraform version
```

5. Копирование на локальную машину

```bash
scp -i ~/.ssh/id_ed25519 admin1@<внешний_IP>:/tmp/terraform ~/terraform
chmod +x ~/terraform
terraform version
```

6. Вывод результатов:

![Скриншот: результат на ВМ](screenshots/8.PNG)
![Скриншот: результат на локальной машине](screenshots/9.PNG)



